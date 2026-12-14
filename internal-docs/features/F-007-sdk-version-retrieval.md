---
id: F-007
name: SDK Version Retrieval
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Returns the native AppsFlyer SDK version string for support/diagnostics.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Any time after the bridge loads.

---

## Call Chain
Public API: `getSdkVersion()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
window.plugins.appsFlyer.getSdkVersion(params)                         [www/appsflyer.js ← src/index.ts: AppsFlyer]
  → AppsFlyerSDK.getSdkVersion() → AppsFlyerSDK.call('getSdkVersion', params)     [@appsflyer-sdk/js-core-plugin 7.1.0: dist/appsflyer-sdk.js]
    → resolveRpc('getSdkVersion', params, transport.platform)           [dist/rpc-resolver.js, dist/generated/rpc-map.js]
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
| `getSdkVersion` | `getSdkVersion` (no params) | `getSdkVersion` (no params) |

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
| **Input** | None. |
| **Output** | `Promise<string>` — the native SDK version (not the Cordova plugin version; that is reported via F-009). |

---

## Tests
E2E phase_1 `get_sdk_version` check.

---

## Known Limitations
- The Cordova plugin version itself is not exposed through a public getter.

---

## Dependencies
```mermaid
flowchart LR
    F007["F-007 · SDK Version Retrieval"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
