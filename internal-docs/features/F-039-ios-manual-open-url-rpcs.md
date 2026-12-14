---
id: F-039
name: iOS Manual Open-URL / User-Activity / Launch-Options RPCs
type: deepLinking
platform: ios
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
JS-callable equivalents of the AppDelegate hooks for apps that disable swizzling or receive URLs through another plugin.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Manually, when the app receives a URL / activity it wants the SDK to see.

---

## Call Chain
Public API: `handleOpenURL()`, `handleOpenUrl()`, `continueUserActivity()`, `handleLaunchOptions()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
window.plugins.appsFlyer.<method>(params)                         [www/appsflyer.js ← src/index.ts: AppsFlyer]
  → AppsFlyerSDK.<method>() → AppsFlyerSDK.call('<method>', params)     [@appsflyer-sdk/js-core-plugin 7.1.0: dist/appsflyer-sdk.js]
    → resolveRpc('<method>', params, transport.platform)           [dist/rpc-resolver.js, dist/generated/rpc-map.js]
      → CordovaTransport.call(wireMethod, wireParams)           [src/cordova-transport.ts]
        → cordova.exec(ok, fail, 'AppsFlyerPlugin', 'executeRpc', [{requestJson}])
          → Android: no rpc-map entry → rejected in resolveRpc, never reaches native
          → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson → normalize(iosResponseJson:)   [AppsFlyerPlugin.swift; AppsFlyerRPC]
        ← CordovaTransport: resolve(data) | reject(AppsFlyerRpcError(code, message))
```

Wire mapping (from `RPC_MAP` in js-core-plugin `dist/generated/rpc-map.js`):

| Public method | Android wire `{params}` | iOS wire `{params}` |
|---|---|---|
| `handleOpenURL` | — unsupported (`UNSUPPORTED_ON_PLATFORM`) | `handleOpenURL` {url, options} |
| `handleOpenUrl` | — unsupported (`UNSUPPORTED_ON_PLATFORM`) | `handleOpenUrl` {url, options} |
| `continueUserActivity` | — unsupported (`UNSUPPORTED_ON_PLATFORM`) | `continueUserActivity` {url, activityType} |
| `handleLaunchOptions` | — unsupported (`UNSUPPORTED_ON_PLATFORM`) | `handleLaunchOptions` {launchOptions} |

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
| **Input** | `{url, options?}` (both URL spellings), `{url, activityType?}`, `{launchOptions?}`. |
| **Output** | `Promise<void>`. On Android every method rejects with `AppsFlyerError('UNSUPPORTED_ON_PLATFORM')` from `resolveRpc()` before `cordova.exec` is called. |

---

## Tests
No feature-specific tests in this repo. The shared path is covered by `src/__tests__/cordova-transport.test.ts` (request serialization, success/failure envelopes), `android-tests/src/test/kotlin/com/appsflyer/cordova/plugin/AppsFlyerPluginTest.kt` (normalize, executor lanes) and `ios-tests/Tests/AppsFlyerCordovaShimTests/AppsFlyerPluginTests.swift` (normalize, Android parity). Param shapes and the wire mapping are tested in js-core-plugin, and native behavior in the RPC libraries — neither is proven here.

---

## Known Limitations
- Two spellings (`handleOpenURL` / `handleOpenUrl`) map to two distinct iOS wire methods; behavior parity between them is owned by AppsFlyerRPC, not verified here.
- Not to be confused with the global `window.handleOpenURL` no-op (F-046).

---

## Dependencies
```mermaid
flowchart LR
    F039["F-039 · iOS Manual Open-URL / User-Activity / Launch-Options RPCs"]:::deepLinking
    classDef deepLinking fill:#E64980,color:#fff
```
