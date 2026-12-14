---
id: F-035
name: Unified Deep Linking (UDL) Listener
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-064", "F-037", "F-038"]
---

## Business Purpose
Single callback for deferred and direct deep links (OneLink), replacing pre-7.0 `onDeepLinkListener` and `registerOnAppOpenAttribution`. Apps use it to route users to in-app content.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Register before `init()` (repo convention: README, `test-app/www/js/index.js`). Fires when the native SDK resolves a link on launch or on a warm open.

---

## Call Chain
Public API: `registerDeepLinkListener()`, `unregisterDeepLinkListener()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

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

Registration subscribes to both `onDeepLinkReceived` and the legacy `onDeepLinking` event names. Before invoking the app callback, js-core-plugin `normalizeDeepLinkData` maps status to `FOUND|NOT_FOUND|ERROR` and parses Android's JSON-string `deepLink` into an object.

Wire mapping (from `RPC_MAP` in js-core-plugin `dist/generated/rpc-map.js`):

| Public method | Android wire `{params}` | iOS wire `{params}` |
|---|---|---|
| `registerDeepLinkListener` | `subscribeForDeepLink` (no params) | `registerDeeplinkListener` (no params) |
| `unregisterDeepLinkListener` | `unsubscribeForDeepLink` (no params) | — unsupported (`UNSUPPORTED_ON_PLATFORM`) |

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
| **Input** | `DeepLinkCallbacks { onDeepLinking?(data: DeepLinkData) }`. |
| **Output** | Registration resolves `Promise<void>`. Callback receives `DeepLinkData { status, error?, deepLink?: Record<string, unknown>, ... }`. |

---

## Tests
E2E phases 1–3 (`on_deep_linking_callback`, `deeplink_found`, `deeplink_value_bg`, `deeplink_found_fg`). Normalization is tested in js-core-plugin, not here.

---

## Known Limitations
- Ordering guidance conflicts: README/test app register before `init()`, while a js-core-plugin source comment says the listener can only dispatch once `init()` resolves.
- `unregisterDeepLinkListener()` is Android-only (`unsubscribeForDeepLink`); on iOS it rejects with `AppsFlyerError('UNSUPPORTED_ON_PLATFORM')` from `resolveRpc()` before `cordova.exec` is called.
- Unknown native status strings normalize to `NOT_FOUND`, which can mask native errors.

---

## Dependencies
```mermaid
flowchart LR
    F035["F-035 · Unified Deep Linking (UDL) Listener"]:::deepLinking -->|"depends on"| F064["F-064 · Native Event Subscription and Listener Fan-out"]:::bridgeInfra
    F035["F-035 · Unified Deep Linking (UDL) Listener"]:::deepLinking -->|"depends on"| F037["F-037 · iOS AppDelegate Deep-Link Entry Points"]:::deepLinking
    F035["F-035 · Unified Deep Linking (UDL) Listener"]:::deepLinking -->|"depends on"| F038["F-038 · Android New-Intent Deep-Link Forwarding"]:::deepLinking
    classDef bridgeInfra fill:#495057,color:#fff
    classDef deepLinking fill:#E64980,color:#fff
```
