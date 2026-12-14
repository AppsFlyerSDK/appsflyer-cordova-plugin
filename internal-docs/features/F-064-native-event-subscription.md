---
id: F-064
name: Native Event Subscription and Listener Fan-out
type: bridgeInfra
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Delivers native SDK events (session ready, conversion data, deep links) to JS. Both native plugins latch one `subscribeRpcEvents` callback (Cordova keepCallback) for the app's life; `CordovaTransport` fans each event out to all JS listeners and js-core-plugin routes it by event name.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
First listener registration (`ensureEventsSubscribed()` in js-core-plugin → `CordovaTransport.subscribe`).

---

## Call Chain
```
AppsFlyerSDK.register*Listener → ensureEventsSubscribed → transport.subscribe(registry.dispatch)   [js-core-plugin]
  → CordovaTransport.subscribe: listeners.push; first time → cordova.exec(..., 'AppsFlyerPlugin', 'subscribeRpcEvents', [])   [src/cordova-transport.ts]
    → Android: AppsFlyerPlugin.subscribeRpcEvents → rpcEventCallbackContext = callbackContext   [AppsFlyerPlugin.kt]
         AppsFlyerRpcHandler(pluginNotifier) → PluginResult(OK, rawEventJson).keepCallback = true → sendPluginResult
    → iOS: AppsFlyerPlugin.subscribeRpcEvents → rpcEventCallbackId; AppsFlyerRPCBridge.shared.setEventHandler   [AppsFlyerPlugin.swift]
         → deliverRpcEvent: CDVPluginResult(OK, jsonEvent), setKeepCallbackAs(true), main queue send
  ← parseJsonSafe → isRpcEvent → for each listener (errors isolated) → ListenerRegistry.dispatch(event) → callback(event.data)
```

---

## Files
| File | Role |
|------|------|

---

## Input / Output
| | |
|--|--|
| **Input** | Raw event JSON string `{event, data, timestamp?, origin?}`. |
| **Output** | `ListenerHandle { remove() }` (JS-only removal; there is no native unsubscribe). |

---

## Tests
`src/__tests__/cordova-transport.test.ts` (envelope parsing, malformed drops, single native subscription, remove semantics, fan-out, throwing listener isolation); `ios-tests/.../AppsFlyerPluginTests.swift::testDeliverRpcEventSendsResultWithKeepCallback` and nil-result safety.

---

## Known Limitations
- A second native `subscribeRpcEvents` is rejected by both shims; if the first native subscribe errors, JS resets `nativeSubscribed` so a later subscribe can retry.
- Android drops events (with a warning) when no subscriber is registered yet — there is no native buffering in the Cordova shim.
- `onReset` (page reload) clears the native slot on both platforms; iOS also removes the RPC event handler.
- Malformed events are dropped with a console warning; payloads are never logged (PII).

---

## Dependencies
```mermaid
flowchart LR
    F064["F-064 · Native Event Subscription and Listener Fan-out"]:::bridgeInfra
    classDef bridgeInfra fill:#495057,color:#fff
```
