---
id: F-021
name: Manual GDPR/DMA Consent
type: privacyConsent
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Passes the user's GDPR/DMA consent state to the SDK so data usage complies with EU regulation. Without it apps relying on manual consent cannot signal consent.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Before `start()` (and again whenever consent changes).

---

## Call Chain
Public API: `setConsentData()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
window.plugins.appsFlyer.setConsentData(params)                         [www/appsflyer.js ← src/index.ts: AppsFlyer]
  → AppsFlyerSDK.setConsentData() → AppsFlyerSDK.call('setConsentData', params)     [@appsflyer-sdk/js-core-plugin 7.1.0: dist/appsflyer-sdk.js]
    → resolveRpc('setConsentData', params, transport.platform)           [dist/rpc-resolver.js, dist/generated/rpc-map.js]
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
| `setConsentData` | `setConsentData` {isUserSubjectToGDPR, hasConsentForDataUsage, hasConsentForAdsPersonalization, hasConsentForAdStorage} | `setConsentData` {isUserSubjectToGDPR, hasConsentForDataUsage, hasConsentForAdsPersonalization, hasConsentForAdStorage} |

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
| **Input** | `SetConsentDataParams { isUserSubjectToGDPR: boolean; hasConsentForDataUsage?; hasConsentForAdsPersonalization?; hasConsentForAdStorage? }` — replaces the removed `AppsFlyerConsent` class with a plain object. |
| **Output** | `Promise<void>`. |

---

## Tests
No feature-specific tests in this repo. The shared path is covered by `src/__tests__/cordova-transport.test.ts` (request serialization, success/failure envelopes), `android-tests/src/test/kotlin/com/appsflyer/cordova/plugin/AppsFlyerPluginTest.kt` (normalize, executor lanes) and `ios-tests/Tests/AppsFlyerCordovaShimTests/AppsFlyerPluginTests.swift` (normalize, Android parity). Param shapes and the wire mapping are tested in js-core-plugin, and native behavior in the RPC libraries — neither is proven here.

---

## Known Limitations
- No JS validation that the optional flags are present when `isUserSubjectToGDPR` is true.

---

## Dependencies
```mermaid
flowchart LR
    F021["F-021 · Manual GDPR/DMA Consent"]:::privacyConsent
    classDef privacyConsent fill:#12B886,color:#fff
```
