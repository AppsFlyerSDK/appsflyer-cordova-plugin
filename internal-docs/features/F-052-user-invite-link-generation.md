---
id: F-052
name: User Invite Link Generation (OneLink)
type: growthAndPartners
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-053"]
---

## Business Purpose
Generates a OneLink invite URL so users can refer others and the referral is attributed.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
When the user shares an invite.

---

## Call Chain
Public API: `generateInviteLink()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
window.plugins.appsFlyer.generateInviteLink(params)                         [www/appsflyer.js ← src/index.ts: AppsFlyer]
  → AppsFlyerSDK.generateInviteLink() → AppsFlyerSDK.call('generateInviteLink', params)     [@appsflyer-sdk/js-core-plugin 7.1.0: dist/appsflyer-sdk.js]
    → resolveRpc('generateInviteLink', params, transport.platform)           [dist/rpc-resolver.js, dist/generated/rpc-map.js]
      → CordovaTransport.call(wireMethod, wireParams)           [src/cordova-transport.ts]
        → cordova.exec(ok, fail, 'AppsFlyerPlugin', 'executeRpc', [{requestJson}])
          → Android: AppsFlyerPlugin.execute → executeRpc → dispatch(awaitResponseExecutor) → safeDispatchToNative
                     → AppsFlyerRpcHandler.execute(requestJson) → normalize   [AppsFlyerPlugin.kt; af-android-plugin-bridge]
          → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson → normalize(iosResponseJson:)   [AppsFlyerPlugin.swift; AppsFlyerRPC]
        ← CordovaTransport: resolve(data) | reject(AppsFlyerRpcError(code, message))
```

`generateInviteLink` is in Android `AWAIT_RESPONSE_METHODS` → pooled `awaitResponseExecutor`.

Wire mapping (from `RPC_MAP` in js-core-plugin `dist/generated/rpc-map.js`):

| Public method | Android wire `{params}` | iOS wire `{params}` |
|---|---|---|
| `generateInviteLink` | `generateInviteLink` {channel←parameters.channel, campaign←parameters.campaign, referrerName←parameters.referrerName, referrerImageUrl←parameters.referrerImageUrl, customerId←parameters.referrerCustomerId, baseDeepLink←parameters.baseDeepLink, brandDomain←parameters.brandDomain, userParams←parameters.userParams, awaitResponse} | `generateInviteLink` {channel←parameters.channel, campaign←parameters.campaign, referrerName←parameters.referrerName, referrerImageUrl←parameters.referrerImageUrl, referrerCustomerId←parameters.referrerCustomerId, baseDeepLink←parameters.baseDeepLink, brandDomain←parameters.brandDomain, userParams←parameters.userParams} |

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
| **Input** | `{ parameters?: {channel, campaign, referrerName, referrerImageUrl, referrerCustomerId, baseDeepLink, brandDomain, userParams}; awaitResponse? }`. Mappings flatten `parameters`; Android renames `referrerCustomerId` → `customerId`; `awaitResponse` is only mapped on Android. |
| **Output** | `Promise<string>` — the generated link. |

---

## Tests
No feature-specific tests in this repo. The shared path is covered by `src/__tests__/cordova-transport.test.ts` (request serialization, success/failure envelopes), `android-tests/src/test/kotlin/com/appsflyer/cordova/plugin/AppsFlyerPluginTest.kt` (normalize, executor lanes) and `ios-tests/Tests/AppsFlyerCordovaShimTests/AppsFlyerPluginTests.swift` (normalize, Android parity). Param shapes and the wire mapping are tested in js-core-plugin, and native behavior in the RPC libraries — neither is proven here.

---

## Known Limitations
- Requires the OneLink template ID (F-053) to be set first.
- `awaitResponse` is dropped on iOS.

---

## Dependencies
```mermaid
flowchart LR
    F052["F-052 · User Invite Link Generation (OneLink)"]:::growthAndPartners -->|"depends on"| F053["F-053 · App Invite OneLink ID Configuration"]:::growthAndPartners
    classDef growthAndPartners fill:#7048E8,color:#fff
```
