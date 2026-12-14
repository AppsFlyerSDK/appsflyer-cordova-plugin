---
id: F-063
name: Cordova RPC Transport and Response Envelope
type: bridgeInfra
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
The single seam every public method uses: `CordovaTransport` serializes `{method, params}` into `requestJson`, calls `cordova.exec('AppsFlyerPlugin', 'executeRpc')`, and both native shims normalize their RPC library's response into one `{success, data}` / `{success:false, error:{code, message}}` envelope. Removing or breaking it breaks every feature.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Every `AppsFlyerSDK` method call.

---

## Call Chain
```
AppsFlyerSDK.call(method, params)                                        [@appsflyer-sdk/js-core-plugin dist/appsflyer-sdk.js]
  → resolveRpc(method, params, transport.platform)  (null entry → AppsFlyerError UNSUPPORTED_ON_PLATFORM)   [dist/rpc-resolver.js]
  → CordovaTransport.call(wireMethod, wireParams)                         [src/cordova-transport.ts]
    → cordova.exec(success, fail, 'AppsFlyerPlugin', 'executeRpc', [{requestJson}])
      → Android: AppsFlyerPlugin.execute('executeRpc') → executeRpc → isAwaitResponseCall ? awaitResponseExecutor : rpcExecutor
                 → dispatch → safeDispatchToNative → AppsFlyerRpcHandler.execute → normalize(RpcResponse) / normalizeError   [AppsFlyerPlugin.kt]
      → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson → normalize(iosResponseJson:) → main queue send   [AppsFlyerPlugin.swift]
    ← parseJsonSafe → isRpcResponse → resolve(data) | reject(AppsFlyerRpcError(code, message)) | reject(Error('Malformed RPC response'))
```

---

## Files
| File | Role |
|------|------|
| `plugin.xml` | Registers the `AppsFlyerPlugin` feature on both platforms |

---

## Input / Output
| | |
|--|--|
| **Input** | Any public method call; `requestJson` string inside `[{requestJson}]` exec args. |
| **Output** | Resolved `data`, or rejection with `AppsFlyerRpcError` (numeric `code`, transport/native failure), `AppsFlyerError` (string `code`, js-core-plugin, e.g. unsupported platform), or a plain `Error` for malformed responses / bridge failures. |

---

## Tests
`src/__tests__/cordova-transport.test.ts` (serialization, success/failure, malformed JSON, missing `success`, bridge failure, string error wrapping); `android-tests/.../AppsFlyerPluginTest.kt` (normalize variants, await-lane routing, lane isolation, bounded shutdown); `ios-tests/.../AppsFlyerPluginTests.swift` (normalize fail-closed cases, SDK-level code forwarding, Android envelope parity).

---

## Known Limitations
- `platform` falls back to `'ios'` when the `cordova` global is missing; for any other `cordova.platformId` (e.g. `browser`) `resolveRpc` finds no map entry and forwards the public method name unmapped (the `as` cast in `CordovaTransport.platform` is a documented type-lie).
- Android: an exception thrown inside an executor task is caught and returned as an error; `RejectedExecutionException` after `onDestroy` returns "Plugin is shutting down".
- iOS: if `CDVPluginResult` cannot be built the callback is never sent and the JS promise stays pending (logged only).

---

## Dependencies
```mermaid
flowchart LR
    F063["F-063 · Cordova RPC Transport and Response Envelope"]:::bridgeInfra
    classDef bridgeInfra fill:#495057,color:#fff
```
