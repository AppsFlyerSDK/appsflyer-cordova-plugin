---
id: F-038
name: Android New-Intent Deep-Link Forwarding
type: deepLinking
platform: android
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
When a warm Android activity receives a new `ACTION_VIEW` intent (deep link while the app is running), the plugin updates the activity intent and asks the native SDK to resolve the URL, so warm-start deep links reach the UDL callback.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Cordova `CordovaPlugin.onNewIntent` with `Intent.ACTION_VIEW` and a non-empty data URL.

---

## Call Chain
```
CordovaPlugin.onNewIntent(intent)                                        [src/android/.../AppsFlyerPlugin.kt: AppsFlyerPlugin.onNewIntent]
  → cordova.activity.intent = intent
  → deepLinkRequestJsonForIntent(action, dataString) → {"method":"performDeepLinking","params":{"url":...}}
    → rpcExecutor.execute { safeDispatchToNative(requestJson) }
      → AppsFlyerRpcHandler.execute(requestJson)                           [af-android-plugin-bridge 7.0.13]
        → result delivered as UDL event via pluginNotifier → subscribeRpcEvents callback (F-064)
```

---

## Files
| File | Role |
|------|------|

---

## Input / Output
| | |
|--|--|
| **Input** | Android `Intent` (`ACTION_VIEW` + data URL). |
| **Output** | No JS-visible return; the RPC response is discarded. Resolution surfaces through F-035. |

---

## Tests
`android-tests/.../AppsFlyerPluginTest.kt`: `deepLinkRequestJsonForIntent builds a performDeepLinking request for a VIEW intent` and the null cases.

---

## Known Limitations
- Errors are dropped (response ignored); a shutting-down executor logs and drops the link.
- Cold-start links are handled by the native SDK reading the launch intent, not by this hook.

---

## Dependencies
```mermaid
flowchart LR
    F038["F-038 · Android New-Intent Deep-Link Forwarding"]:::deepLinking
    classDef deepLinking fill:#E64980,color:#fff
```
