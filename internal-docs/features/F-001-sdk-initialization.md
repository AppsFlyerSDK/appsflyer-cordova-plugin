---
id: F-001
name: SDK Initialization
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
`init()` configures the native AppsFlyer SDK 7 instance with the app's dev key (and, on iOS, the Apple App ID). Every other attribution capability assumes the SDK is initialized; without it no session, conversion data or deep-link resolution can happen. On iOS a successful `initialize` also opens the gate that releases deep links buffered by the AppDelegate swizzle (F-037).

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Once per process, inside `deviceready`, after any pre-init configuration and after registering the UDL listener (repo convention: `test-app/www/js/index.js`, README). JS does not enforce a single call. `init()` itself never sends a session — `start()` (F-003) is explicit in SDK 7.

---

## Call Chain
Public API: `init()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
window.plugins.appsFlyer.init(params)                         [www/appsflyer.js ← src/index.ts: AppsFlyer]
  → AppsFlyerSDK.init() → AppsFlyerSDK.call('init', params)     [@appsflyer-sdk/js-core-plugin 7.1.0: dist/appsflyer-sdk.js]
    → resolveRpc('init', params, transport.platform)           [dist/rpc-resolver.js, dist/generated/rpc-map.js]
      → CordovaTransport.call(wireMethod, wireParams)           [src/cordova-transport.ts]
        → cordova.exec(ok, fail, 'AppsFlyerPlugin', 'executeRpc', [{requestJson}])
          → Android: AppsFlyerPlugin.execute → executeRpc → dispatch(rpcExecutor) → safeDispatchToNative
                     → AppsFlyerRpcHandler.execute(requestJson) → normalize   [AppsFlyerPlugin.kt; af-android-plugin-bridge]
          → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson → normalize(iosResponseJson:)   [AppsFlyerPlugin.swift; AppsFlyerRPC]
        ← CordovaTransport: resolve(data) | reject(AppsFlyerRpcError(code, message))
```

Before the `init` RPC, `AppsFlyerSDK.init` fires a best-effort, non-awaited `setPluginInfo` call (F-009). On iOS, `AppsFlyerPlugin.executeRpc` checks `canonicalMethod(ofRequestJson:) == "initialize"` and, on success, sets `AppsFlyerAttribution.shared.bridgeReady = true` on the main queue, draining buffered deep-link actions.

Wire mapping (from `RPC_MAP` in js-core-plugin `dist/generated/rpc-map.js`):

| Public method | Android wire `{params}` | iOS wire `{params}` |
|---|---|---|
| `init` | `init` {devKey} | `initialize` {devKey, appId} |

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
| **Input** | `InitParams { devKey: string; appId?: string | null }`. Android wire drops `appId` (mapping only has `/devKey`); iOS wire `initialize` sends both. No JS-side validation. |
| **Output** | `Promise<void>` resolving when the native RPC reports success. `setPluginInfo` failure is swallowed. Native validation errors reject with `AppsFlyerRpcError(code, message)`. |

---

## Tests
`src/__tests__/index.test.ts` verifies the singleton is built with a `CordovaTransport` and `{plugin: 'cordova', pluginVersion}`. `ios-tests/.../AppsFlyerPluginTests.swift::testCanonicalMethodExtractsMethodName` covers the `initialize` detection used for `bridgeReady`. E2E `.af-e2e/test-plan.json` phase_1 (`sdk_started`, `is_first_launch_true`) exercises init on device. Native validation of `devKey`/`appId` lives in the RPC libraries and is not tested here.

---

## Known Limitations
- `appId` is silently dropped on Android and required by the iOS RPC layer — a missing iOS `appId` only fails at the native layer.
- iOS `bridgeReady` is only set when the `initialize` RPC succeeds; if init fails, AppDelegate deep links stay buffered for the life of the process.
- Plugin identity reporting (F-009) is fire-and-forget, so a resolved `init()` does not prove the identity was recorded.

---

## Dependencies
```mermaid
flowchart LR
    F001["F-001 · SDK Initialization"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
