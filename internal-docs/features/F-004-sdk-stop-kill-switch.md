---
id: F-004
name: SDK Stop (kill switch) and Status
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Lets an app fully halt SDK measurement (e.g. user opts out entirely) and resume later, and query the current state. Removing it leaves no runtime-wide kill switch.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Any time after the bridge is loaded; typically in response to a user privacy choice.

---

## Call Chain
Public API: `stop()`, `isStopped()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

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

Wire mapping (from `RPC_MAP` in js-core-plugin `dist/generated/rpc-map.js`):

| Public method | Android wire `{params}` | iOS wire `{params}` |
|---|---|---|
| `stop` | `stop` {shouldStop} | `stop` {shouldStop} |
| `isStopped` | `isStopped` (no params) | `isStopped` (no params) |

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
| **Input** | `StopParams { shouldStop: boolean }`; `isStopped()` takes no params. |
| **Output** | `stop` resolves `Promise<void>`; `isStopped` resolves `Promise<boolean>`. |

---

## Tests
E2E phase_6 (`stop_true_logged`) and the test app's stop/resume sequence exercise it on device; no unit test in this repo.

---

## Known Limitations
- State is native and per-process; the plugin does not persist it.

---

## Dependencies
```mermaid
flowchart LR
    F004["F-004 · SDK Stop (kill switch) and Status"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
