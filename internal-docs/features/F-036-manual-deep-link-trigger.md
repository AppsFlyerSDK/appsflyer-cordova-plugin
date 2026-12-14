---
id: F-036
name: Manual Deep-Link Resolution (performDeepLinking)
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-035"]
---

## Business Purpose
Asks the native SDK to resolve a URL the app received through its own routing, with the result delivered to the UDL callback.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Whenever the app has a URL to resolve manually.

---

## Call Chain
Public API: `performDeepLinking()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
window.plugins.appsFlyer.performDeepLinking(params)                         [www/appsflyer.js ← src/index.ts: AppsFlyer]
  → AppsFlyerSDK.performDeepLinking() → AppsFlyerSDK.call('performDeepLinking', params)     [@appsflyer-sdk/js-core-plugin 7.1.0: dist/appsflyer-sdk.js]
    → resolveRpc('performDeepLinking', params, transport.platform)           [dist/rpc-resolver.js, dist/generated/rpc-map.js]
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
| `performDeepLinking` | `performDeepLinking` {url, shouldTriggerSession} | `performDeepLinking` {url} |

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
| **Input** | `PerformDeepLinkingParams { url: string; shouldTriggerSession?: boolean }` — `shouldTriggerSession` is only mapped on Android; iOS wire sends `{url}`. |
| **Output** | `Promise<void>`; the resolution arrives via F-035. |

---

## Tests
No feature-specific tests in this repo. The shared path is covered by `src/__tests__/cordova-transport.test.ts` (request serialization, success/failure envelopes), `android-tests/src/test/kotlin/com/appsflyer/cordova/plugin/AppsFlyerPluginTest.kt` (normalize, executor lanes) and `ios-tests/Tests/AppsFlyerCordovaShimTests/AppsFlyerPluginTests.swift` (normalize, Android parity). Param shapes and the wire mapping are tested in js-core-plugin, and native behavior in the RPC libraries — neither is proven here.

---

## Known Limitations
- `shouldTriggerSession` is silently dropped on iOS.
- Not documented in `docs/API.md`.

---

## Dependencies
```mermaid
flowchart LR
    F036["F-036 · Manual Deep-Link Resolution (performDeepLinking)"]:::deepLinking -->|"depends on"| F035["F-035 · Unified Deep Linking (UDL) Listener"]:::deepLinking
    classDef deepLinking fill:#E64980,color:#fff
```
