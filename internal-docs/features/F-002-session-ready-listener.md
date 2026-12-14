---
id: F-002
name: Session-Ready Listener
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001", "F-064"]
---

## Business Purpose
SDK 7 uses a manual startup model: the native SDK signals when it is ready for a session, and the app calls `start()` from that signal. `registerSessionReadyListener(onReady)` is the only way a Cordova app learns that moment; without it `start()` timing would be guesswork and sessions could be lost or duplicated.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
After `init()`, before the first `start()`. The native SDK emits `onSessionReady` (per foreground cycle); the JS callback should call `start()`.

---

## Call Chain
Public API: `registerSessionReadyListener()`, `unregisterSessionReadyListener()`, `isSessionReady()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
window.plugins.appsFlyer.<method>(params)                         [www/appsflyer.js ← src/index.ts: AppsFlyer]
  → AppsFlyerSDK.<method>() → AppsFlyerSDK.call('<method>', params)     [@appsflyer-sdk/js-core-plugin 7.1.0: dist/appsflyer-sdk.js]
    → resolveRpc('<method>', params, transport.platform)           [dist/rpc-resolver.js, dist/generated/rpc-map.js]
      → CordovaTransport.call(wireMethod, wireParams)           [src/cordova-transport.ts]
        → cordova.exec(ok, fail, 'AppsFlyerPlugin', 'executeRpc', [{requestJson}])
          → Android: AppsFlyerPlugin.execute → executeRpc → dispatch(rpcExecutor) → safeDispatchToNative
                     → AppsFlyerRpcHandler.execute(requestJson) → normalize   [AppsFlyerPlugin.kt; af-android-plugin-bridge]
          → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson → normalize(iosResponseJson:)   [AppsFlyerPlugin.swift; AppsFlyerRPC]
        ← CordovaTransport: resolve(data) | reject(AppsFlyerRpcError(code, message))
```

Registration first calls `ensureEventsSubscribed()` (opens the single native event slot, F-064) and stores the callback with `ListenerRegistry.on('onSessionReady', ...)`, then sends the `registerSessionReadyListener` RPC. Events return through `subscribeRpcEvents` → `CordovaTransport` fan-out → `ListenerRegistry.dispatch` → `onReady()`.

Wire mapping (from `RPC_MAP` in js-core-plugin `dist/generated/rpc-map.js`):

| Public method | Android wire `{params}` | iOS wire `{params}` |
|---|---|---|
| `registerSessionReadyListener` | `registerSessionReadyListener` (no params) | `registerSessionReadyListener` (no params) |
| `unregisterSessionReadyListener` | `unregisterSessionReadyListener` (no params) | `unregisterSessionReadyListener` (no params) |
| `isSessionReady` | `isSessionReady` (no params) | `isSessionReady` (no params) |

Leaf implementations live in pinned native libraries, not in this repo: Android `com.appsflyer:af-android-plugin-bridge:7.0.13` (`AppsFlyerRpcHandler`, `src/android/cordovaAF.gradle`) and iOS pod `AppsFlyerRPC 7.0.13` (`AppsFlyerRPCBridge`, `plugin.xml`).

---

## Files
| File | Role |
|------|------|
| `www/appsflyer.js` (bundled from `src/index.ts`) | `AppsFlyer` singleton (`AppsFlyerSDK` + `CordovaTransport`) clobbered onto `window.plugins.appsFlyer` |
| `node_modules/@appsflyer-sdk/js-core-plugin/dist/appsflyer-sdk.js` | Public method on `AppsFlyerSDK` (external, pinned `7.1.0` in `package.json`) |
| `node_modules/@appsflyer-sdk/js-core-plugin/dist/rpc-resolver.js`, `dist/generated/rpc-map.js` | Per-platform wire method name / param mapping (`resolveRpc`, `RPC_MAP`) |
| `src/cordova-transport.ts` | `CordovaTransport.call` — `cordova.exec('AppsFlyerPlugin', 'executeRpc')`, response parsing, `AppsFlyerRpcError` |
| `src/android/com/appsflyer/cordova/plugin/AppsFlyerPlugin.kt` | `AppsFlyerPlugin.executeRpc` → executor → `AppsFlyerRpcHandler.execute` → `normalize` |
| `src/ios/AppsFlyerPlugin.swift` | `AppsFlyerPlugin.executeRpc` → `AppsFlyerRPCBridge.shared.executeJson` → `normalize(iosResponseJson:)` |

---

## Input / Output
| | |
|--|--|
| **Input** | `onReady: () => void` (no payload). `unregisterSessionReadyListener()` and `isSessionReady()` take no params. |
| **Output** | `registerSessionReadyListener` / `unregister...` resolve `Promise<void>` when the native RPC succeeds; `isSessionReady()` resolves the native boolean. The callback fires for each native `onSessionReady` event. |

---

## Tests
No Cordova-side test exercises the session-ready event end to end. E2E phase_1 (`sdk_started`) depends on it because the test app calls `start()` from this callback (`test-app/www/js/index.js::awaitSessionReadyAndStart`).

---

## Known Limitations
- `ListenerRegistry` keeps one callback per event name — calling `registerSessionReadyListener` again replaces the previous callback.
- `unregisterSessionReadyListener()` only sends the native RPC; the JS callback stays in the registry (harmless once native stops emitting).
- Ordering `init → register → start` is a convention; js-core-plugin does not enforce it.

---

## Dependencies
```mermaid
flowchart LR
    F002["F-002 · Session-Ready Listener"]:::sdkCore -->|"depends on"| F001["F-001 · SDK Initialization"]:::sdkCore
    F002["F-002 · Session-Ready Listener"]:::sdkCore -->|"depends on"| F064["F-064 · Native Event Subscription and Listener Fan-out"]:::bridgeInfra
    classDef bridgeInfra fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
