---
id: F-003
name: SDK Start (session launch)
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001", "F-002"]
---

## Business Purpose
`start()` sends the Launch (session) request that produces install/open attribution, conversion data and in-SDK deep-link resolution. Without it the SDK is configured but measures nothing.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
From inside the session-ready callback (F-002) — no longer implicit after `init()` since 7.0.2.

---

## Call Chain
Public API: `start()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
window.plugins.appsFlyer.start(params)                         [www/appsflyer.js ← src/index.ts: AppsFlyer]
  → AppsFlyerSDK.start() → AppsFlyerSDK.call('start', params)     [@appsflyer-sdk/js-core-plugin 7.1.0: dist/appsflyer-sdk.js]
    → resolveRpc('start', params, transport.platform)           [dist/rpc-resolver.js, dist/generated/rpc-map.js]
      → CordovaTransport.call(wireMethod, wireParams)           [src/cordova-transport.ts]
        → cordova.exec(ok, fail, 'AppsFlyerPlugin', 'executeRpc', [{requestJson}])
          → Android: AppsFlyerPlugin.execute → executeRpc → dispatch(awaitResponseExecutor) → safeDispatchToNative
                     → AppsFlyerRpcHandler.execute(requestJson) → normalize   [AppsFlyerPlugin.kt; af-android-plugin-bridge]
          → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson → normalize(iosResponseJson:)   [AppsFlyerPlugin.swift; AppsFlyerRPC]
        ← CordovaTransport: resolve(data) | reject(AppsFlyerRpcError(code, message))
```

`start` is in Android `AWAIT_RESPONSE_METHODS`, so it runs on the pooled `awaitResponseExecutor` and cannot head-of-line-block setters queued on the serial `rpcExecutor`.

Wire mapping (from `RPC_MAP` in js-core-plugin `dist/generated/rpc-map.js`):

| Public method | Android wire `{params}` | iOS wire `{params}` |
|---|---|---|
| `start` | `start` {awaitResponse} | `start` {awaitResponse} |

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
| **Input** | `StartParams { awaitResponse?: boolean }` — when true, the native RPC waits for the Launch response before resolving. |
| **Output** | `Promise<void>`; rejects with `AppsFlyerRpcError` on native failure. |

---

## Tests
`android-tests/.../AppsFlyerPluginTest.kt` covers the await-response lane (`isAwaitResponseCall is true for every await-response method`, slow-call isolation tests). E2E phase_1 checks `[AF_QA][startSDK] result: SUCCESS` and HTTP 200s.

---

## Known Limitations
- Calling `start()` before session-ready is not rejected; it is forwarded immediately and the native SDK decides the outcome.
- iOS has no executor split in the shim — concurrency is whatever `AppsFlyerRPCBridge.executeJson` provides.

---

## Dependencies
```mermaid
flowchart LR
    F003["F-003 · SDK Start (session launch)"]:::sdkCore -->|"depends on"| F001["F-001 · SDK Initialization"]:::sdkCore
    F003["F-003 · SDK Start (session launch)"]:::sdkCore -->|"depends on"| F002["F-002 · Session-Ready Listener"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
