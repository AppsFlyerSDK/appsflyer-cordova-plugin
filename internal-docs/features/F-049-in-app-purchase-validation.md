---
id: F-049
name: In-App Purchase Validation
type: measurement
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Validates a store purchase with AppsFlyer and logs `af_purchase` on success, preventing fraudulent revenue. Successor of pre-7.0 `validateAndLogInAppPurchaseV2`.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
After a completed store purchase.

---

## Call Chain
Public API: `validateAndLogInAppPurchase()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
window.plugins.appsFlyer.validateAndLogInAppPurchase(params)                         [www/appsflyer.js ← src/index.ts: AppsFlyer]
  → AppsFlyerSDK.validateAndLogInAppPurchase() → AppsFlyerSDK.call('validateAndLogInAppPurchase', params)     [@appsflyer-sdk/js-core-plugin 7.1.0: dist/appsflyer-sdk.js]
    → resolveRpc('validateAndLogInAppPurchase', params, transport.platform)           [dist/rpc-resolver.js, dist/generated/rpc-map.js]
      → CordovaTransport.call(wireMethod, wireParams)           [src/cordova-transport.ts]
        → cordova.exec(ok, fail, 'AppsFlyerPlugin', 'executeRpc', [{requestJson}])
          → Android: AppsFlyerPlugin.execute → executeRpc → dispatch(awaitResponseExecutor) → safeDispatchToNative
                     → AppsFlyerRpcHandler.execute(requestJson) → normalize   [AppsFlyerPlugin.kt; af-android-plugin-bridge]
          → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson → normalize(iosResponseJson:)   [AppsFlyerPlugin.swift; AppsFlyerRPC]
        ← CordovaTransport: resolve(data) | reject(AppsFlyerRpcError(code, message))
```

`validateAndLogInAppPurchase` is in Android `AWAIT_RESPONSE_METHODS` → pooled `awaitResponseExecutor`.

Wire mapping (from `RPC_MAP` in js-core-plugin `dist/generated/rpc-map.js`):

| Public method | Android wire `{params}` | iOS wire `{params}` |
|---|---|---|
| `validateAndLogInAppPurchase` | `validateAndLogInAppPurchase` {purchaseType←purchase.purchaseType (androidPurchaseType), purchaseToken←purchase.purchaseToken, productId←purchase.productId, additionalParameters} | `validateAndLogInAppPurchase` {product.productId←purchase.productId, transaction.transactionId←purchase.transactionId, transaction.purchaseType←purchase.purchaseType, additionalParameters} |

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
| `src/constants.ts` | `AFPurchaseType` enum (`one_time_purchase`, `subscription`) |

---

## Input / Output
| | |
|--|--|
| **Input** | `{ purchase: {purchaseType, productId, purchaseToken} (Android) | {purchaseType, productId, transactionId} (iOS); additionalParameters? }`. Android wire is flat (`purchaseType` via `androidPurchaseType` transform, `purchaseToken`, `productId`); iOS wire nests `product.productId`, `transaction.transactionId`, `transaction.purchaseType`. |
| **Output** | `Promise<Record<string, unknown>>` — the native validation result. |

---

## Tests
No feature-specific tests in this repo. The shared path is covered by `src/__tests__/cordova-transport.test.ts` (request serialization, success/failure envelopes), `android-tests/src/test/kotlin/com/appsflyer/cordova/plugin/AppsFlyerPluginTest.kt` (normalize, executor lanes) and `ios-tests/Tests/AppsFlyerCordovaShimTests/AppsFlyerPluginTests.swift` (normalize, Android parity). Param shapes and the wire mapping are tested in js-core-plugin, and native behavior in the RPC libraries — neither is proven here.

---

## Known Limitations
- `AFPurchaseType.oneTimePurchase` is `'one_time_purchase'`, while js-core-plugin's transforms treat the public value as `'oneTimePurchase'` and pass iOS values through unchanged — so iOS receives `'one_time_purchase'`. Whether AppsFlyerRPC accepts that spelling is unverified in this repo; worth an explicit check.
- `purchase` is typed `unknown` by the generator; shape errors only surface natively.
- Do not also log `af_purchase` manually — it double counts (per `docs/API.md`).

---

## Dependencies
```mermaid
flowchart LR
    F049["F-049 · In-App Purchase Validation"]:::measurement
    classDef measurement fill:#F59F00,color:#fff
```
