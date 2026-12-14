---
id: F-037
name: iOS AppDelegate Deep-Link Entry Points
type: deepLinking
platform: ios
status: active
last_verified: 2026-12-14
depends_on: ["F-001"]
---

## Business Purpose
Captures URL-scheme opens, Universal Links and launch options at the iOS AppDelegate level (before any JS runs) and hands them to the AppsFlyer SDK, so cold-start and warm deep links are not lost. Without it, iOS deep links would need manual AppDelegate code in every app.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Automatically at app launch (`+load` swizzle) unless the app defines `AFSDK_DISABLE_APP_DELEGATE`. Each open URL / user activity / launch is forwarded; URL and activity forwarding is buffered until `initialize` succeeds.

---

## Call Chain
```
AppDelegate (AppsFlyerX) +load → addSwizzledMethodWithOriginalSelector (×4)          [src/ios/AppsFlyerX+AppController.m]
  af_application:openURL:options:                → AppsFlyerAttribution.shared.handleOpen(_:options:)
  af_application:openURL:sourceApplication:...  → AppsFlyerAttribution.shared.handleOpen(_:sourceApplication:annotation:)
  af_application:continueUserActivity:...       → AppsFlyerAttribution.shared.continueUserActivity(_:restorationHandler:)
  af_application:didFinishLaunchingWithOptions: → AppsFlyerAttribution.shared.handleLaunchOptions(_:)   (not buffered)
    → dispatchOrBuffer: if !bridgeReady → pendingActions.append, else deliver now   [src/ios/AppsFlyerAttribution.swift]
      → AppsFlyerLib.shared().handleOpen / continue(_:restorationHandler:) / handleLaunchOptions   (native SDK, direct — not via RPC)
AppsFlyerPlugin.executeRpc ('initialize' succeeded) → AppsFlyerAttribution.shared.bridgeReady = true → drain pendingActions   [src/ios/AppsFlyerPlugin.swift]
```

---

## Files
| File | Role |
|------|------|
| `src/ios/AppsFlyerX+AppController.m` | ObjC category on `AppDelegate`: swizzles 4 selectors, forward-declares the `AppsFlyerAttribution` @objc surface |
| `src/ios/AppsFlyerAttribution.swift` | Thread-safe buffer (`NSLock`) + delivery closures to `AppsFlyerLib` |
| `src/ios/AppsFlyerPlugin.swift` | Sets `bridgeReady` after a successful `initialize` |
| `test-app/hooks/afqa-ios-simctl-deeplink-replay.js` | Reads the ObjC forward declaration from the .m file for simctl deep-link replay |
| `docs/Hooks.md` | Documents `AFSDK_DISABLE_APP_DELEGATE` |

---

## Input / Output
| | |
|--|--|
| **Input** | `NSURL` + options / source application, `NSUserActivity`, launch options dictionary. |
| **Output** | Calls into `AppsFlyerLib`; original AppDelegate implementations are still invoked when they exist. Returns `YES` when no original exists. |

---

## Tests
`ios-tests/.../AppsFlyerAttributionTests.swift` covers buffering until `bridgeReady`, draining both URL and user-activity actions, legacy open-URL draining, and immediate launch-options forwarding. Swizzling itself is only covered by device E2E (phases 2–3).

---

## Known Limitations
- When buffered, UIKit's `restorationHandler` is dropped (deliberately, to avoid retaining it).
- If `initialize` never succeeds, buffered links are never delivered.
- The ObjC forward declaration must be kept in sync with the Swift `@objc` surface by hand — the test-app hook parses it.
- Not available to apps that disable swizzling; they must call F-039 RPCs or `AppsFlyerLib` themselves.

---

## Dependencies
```mermaid
flowchart LR
    F037["F-037 · iOS AppDelegate Deep-Link Entry Points"]:::deepLinking -->|"depends on"| F001["F-001 · SDK Initialization"]:::sdkCore
    classDef deepLinking fill:#E64980,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
