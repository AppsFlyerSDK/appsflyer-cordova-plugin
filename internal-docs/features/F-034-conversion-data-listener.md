---
id: F-034
name: Conversion Data Listener (GCD)
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001", "F-003", "F-064"]
---

## Business Purpose
Delivers install/re-engagement attribution data (campaign, media source, deferred deep-link values) to JS so the first session can be personalized. Replaces the pre-7.0 `onInstallConversionDataListener` init flag.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Register after `init()`; data arrives after the Launch sent by `start()`.

---

## Call Chain
Public API: `registerConversionListener()`, `unregisterConversionListener()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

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

Registration calls `ensureEventsSubscribed()` and stores callbacks under `onConversionDataSuccess` / `onConversionDataFail` in `ListenerRegistry`. Native events return via `subscribeRpcEvents` (F-064).

Wire mapping (from `RPC_MAP` in js-core-plugin `dist/generated/rpc-map.js`):

| Public method | Android wire `{params}` | iOS wire `{params}` |
|---|---|---|
| `registerConversionListener` | `registerConversionListener` (no params) | `registerConversionListener` (no params) |
| `unregisterConversionListener` | `unregisterConversionListener` (no params) | — unsupported (`UNSUPPORTED_ON_PLATFORM`) |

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
| **Input** | `ConversionCallbacks { onConversionDataSuccess?(data: ConversionData), onConversionDataFail?(error: unknown) }`. |
| **Output** | Registration resolves `Promise<void>`. Callbacks receive the raw native payload (`Record<string, unknown>`). |

---

## Tests
E2E phase_1 relies on the conversion callback logs (`[AF_QA][CALLBACK][onInstallConversionData]`). No unit test in this repo.

---

## Known Limitations
- `unregisterConversionListener()` is Android-only — on iOS it rejects with `AppsFlyerError('UNSUPPORTED_ON_PLATFORM')` from `resolveRpc()` before `cordova.exec` is called.
- Re-registering replaces callbacks (one slot per event name).
- Payload keys are not normalized across platforms.

---

## Dependencies
```mermaid
flowchart LR
    F034["F-034 · Conversion Data Listener (GCD)"]:::deepLinking -->|"depends on"| F001["F-001 · SDK Initialization"]:::sdkCore
    F034["F-034 · Conversion Data Listener (GCD)"]:::deepLinking -->|"depends on"| F003["F-003 · SDK Start (session launch)"]:::sdkCore
    F034["F-034 · Conversion Data Listener (GCD)"]:::deepLinking -->|"depends on"| F064["F-064 · Native Event Subscription and Listener Fan-out"]:::bridgeInfra
    classDef bridgeInfra fill:#495057,color:#fff
    classDef deepLinking fill:#E64980,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
