---
id: F-009
name: Plugin Identity Reporting
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001"]
---

## Business Purpose
Reports `{plugin: 'cordova', pluginVersion}` to the native SDK so AppsFlyer can attribute traffic and support cases to the Cordova plugin and its version. Not a public method — it is sent automatically by `init()`.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Inside every `AppsFlyerSDK.init()` call, before the `init` RPC, fire-and-forget.

---

## Call Chain
Public API: `setPluginInfo()` on `window.plugins.appsFlyer` (also the default/named `AppsFlyer` export of the bundle).

```
AppsFlyer.init(params)                                   [src/index.ts: AppsFlyer singleton]
  → new AppsFlyerSDK(transport, {plugin: 'cordova', pluginVersion: version})   [src/index.ts; version from generated src/version.ts]
  → AppsFlyerSDK.init → this.call('setPluginInfo', {plugin, pluginVersion}).catch(() => {})   [@appsflyer-sdk/js-core-plugin dist/appsflyer-sdk.js]
    → resolveRpc('setPluginInfo') → CordovaTransport.call → cordova.exec('AppsFlyerPlugin','executeRpc')   [src/cordova-transport.ts]
      → Android: AppsFlyerPlugin.executeRpc → rpcExecutor → AppsFlyerRpcHandler.execute   [AppsFlyerPlugin.kt]
      → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson   [AppsFlyerPlugin.swift]
```

Wire mapping (from `RPC_MAP` in js-core-plugin `dist/generated/rpc-map.js`):

| Public method | Android wire `{params}` | iOS wire `{params}` |
|---|---|---|
| `setPluginInfo` | `setPluginInfo` {plugin, pluginVersion} | `setPluginInfo` {plugin, pluginVersion, additionalParams} |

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
| `scripts/gen-version.mjs` | Writes `src/version.ts` from `package.json` `version` (pretest / build) |

---

## Input / Output
| | |
|--|--|
| **Input** | `{plugin: 'cordova', pluginVersion: <package.json version>}`; iOS mapping also accepts `additionalParams` (never sent by Cordova). |
| **Output** | None visible to the app — errors are swallowed. |

---

## Tests
`src/__tests__/index.test.ts` asserts the identity passed to `AppsFlyerSDK`.

---

## Known Limitations
- Failure is silent by design; nothing surfaces a mis-reported identity.
- If `src/version.ts` is stale (gen:version not run before bundling), the reported version is wrong — `npm run build` always regenerates it.

---

## Dependencies
```mermaid
flowchart LR
    F009["F-009 · Plugin Identity Reporting"]:::sdkCore -->|"depends on"| F001["F-001 · SDK Initialization"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
