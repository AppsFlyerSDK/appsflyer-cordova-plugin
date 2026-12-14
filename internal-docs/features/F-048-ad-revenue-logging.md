---
id: F-048
name: Ad Revenue Logging
type: measurement
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Reports impression-level ad revenue from mediation networks for ROAS measurement.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Per ad impression revenue callback.

---

## Call Chain
Public API: `logAdRevenue()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
window.plugins.appsFlyer.logAdRevenue(params)                         [www/appsflyer.js ← src/index.ts: AppsFlyer]
  → AppsFlyerSDK.logAdRevenue() → AppsFlyerSDK.call('logAdRevenue', params)     [@appsflyer-sdk/js-core-plugin 7.1.0: dist/appsflyer-sdk.js]
    → resolveRpc('logAdRevenue', params, transport.platform)           [dist/rpc-resolver.js, dist/generated/rpc-map.js]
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
| `logAdRevenue` | `logAdRevenue` {monetizationNetwork, mediationNetwork (valueMap), currencyIso4217Code, revenue, additionalParameters} | `logAdRevenue` {monetizationNetwork, mediationNetwork (iosMediationNetwork) (valueMap), currencyIso4217Code, revenue, additionalParameters} |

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
| `src/constants.ts` | `MediationNetwork` const object — values must be keys of the rpc-map `mediationNetwork` valueMap (`satisfies` check) |
| `src/__tests__/constants.test.ts` | Asserts every exposed network is mapped and has a native spelling |

---

## Input / Output
| | |
|--|--|
| **Input** | `LogAdRevenueParams { monetizationNetwork: string; mediationNetwork: <16-value union>; currencyIso4217Code: string; revenue: number; additionalParameters? }`. The valueMap converts camelCase to each platform's spelling (e.g. `customMediation` → `custom_mediation` on Android, `custom` on iOS). |
| **Output** | `Promise<void>`. |

---

## Tests
`src/__tests__/constants.test.ts` (MediationNetwork ↔ rpc-map alignment).

---

## Known Limitations
- `MediationNetwork` exposes 14 networks; the schema also accepts `googleAdManager` and `cloudX`, which have no constant (pass the string).
- A value that is not a valueMap key skips mapping and reaches native unmapped (documented in `src/constants.ts`).

---

## Dependencies
```mermaid
flowchart LR
    F048["F-048 · Ad Revenue Logging"]:::measurement
    classDef measurement fill:#F59F00,color:#fff
```
