---
id: F-NNN
name: Feature Name
type: [category]
platform: [platform]
status: active / planned / deprecated / removed
last_verified: YYYY-MM-DD
depends_on: []
---

Metadata rules:

- `type` is one of: `sdkCore`, `privacyConsent`, `deepLinking`, `measurement`, `growthAndPartners`, `bridgeInfra`.
- `active` means the current public API (js-core-plugin `AppsFlyerSDK`), the Cordova shim and the pinned native RPC layers support the feature. Use `removed` for a tombstone that documents a deleted API and its replacement. Use `planned` or `deprecated` only when implementation/release evidence supports that state.
- `platform` is exactly `android`, `ios`, or `both`. A method whose `RPC_MAP` entry is `null` on a platform is not supported there.
- `depends_on` lists only feature IDs required by the implemented capability or its complete documented workflow. Do not add thematic similarity, optional configuration, or inverse "is used by" relationships. The F-063 transport dependency is implicit for every RPC feature and is not listed. In dependency diagrams, `A --> B` means A depends on B.
- Update `last_verified` only after checking the current js-core-plugin API and `RPC_MAP`, `src/cordova-transport.ts`, the Kotlin/Swift shims, tests, and the pinned native RPC versions. A prose-only edit is not implementation verification.

## Business Purpose
Why this feature exists. What the user or product loses if it is removed.

---

## Trigger
When this feature runs. State verified ordering such as inside `deviceready`, before `init()`, after `init()`, before `start()`, once per foreground, or once per process. If ordering differs by platform, list each platform separately.

---

## Call Chain
```
window.plugins.appsFlyer.method()              [www/appsflyer.js ← src/index.ts]
  → AppsFlyerSDK.call() → resolveRpc()          [@appsflyer-sdk/js-core-plugin]
    → CordovaTransport.call() → cordova.exec    [src/cordova-transport.ts]
      → Android: AppsFlyerPlugin.executeRpc     [AppsFlyerPlugin.kt]
      → iOS: AppsFlyerPlugin.executeRpc         [AppsFlyerPlugin.swift]
```
Include the per-platform wire table (public method | Android wire `{params}` | iOS wire `{params}`) from `RPC_MAP`.

---

## Files
| File | Role |
|------|------|

---

## Input / Output
| | |
|--|--|
| **Input** | What comes in |
| **Output** | What goes out |

For a `Promise`, say whether resolution means native RPC success, event delivery, or a fire-and-forget call. Keep `AppsFlyerRpcError` (numeric native code), `AppsFlyerError` (string code such as `UNSUPPORTED_ON_PLATFORM`) and event failure payloads distinct.

---

## Tests
`path/to/test_file` — what the tests cover.

State missing native, lifecycle, packaging, or end-to-end coverage explicitly. A js-core-plugin mapping test does not prove native SDK behavior.

---

## Known Limitations
- Limitation — why it exists, what the risk is

---

## Dependencies
```mermaid
flowchart LR
    FXXX["F-XXX · This Feature"]:::typeA -->|"depends on"| FYYY["F-YYY · Other Feature"]:::typeB
    [classDef blocks — one per category used]
```

If `depends_on` is empty, use a standalone node.
