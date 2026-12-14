---
id: F-046
name: Custom URL Scheme handleOpenURL Guard
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
`cordova-plugin-customurlscheme` calls a global `window.handleOpenURL(url)`; if no app defines it, a `ReferenceError` is thrown. The plugin installs a no-op so deep links (forwarded natively by F-037/F-038) don't crash the WebView.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
When `www/appsflyer.js` is loaded (module evaluation), if `window` exists.

---

## Call Chain
```
www/appsflyer.js module load                                     [src/index.ts]
  → if (typeof window !== 'undefined') window.handleOpenURL ??= () => {}
```

---

## Files
| File | Role |
|------|------|

---

## Input / Output
| | |
|--|--|
| **Input** | None. |
| **Output** | A no-op global function, only if none exists (an app-defined handler is preserved). |

---

## Tests
`src/__tests__/index.test.ts`: preserves a pre-existing handler; installs a no-op when none exists.

---

## Known Limitations
- Does not resolve anything itself; it only prevents the error.

---

## Dependencies
```mermaid
flowchart LR
    F046["F-046 · Custom URL Scheme handleOpenURL Guard"]:::deepLinking
    classDef deepLinking fill:#E64980,color:#fff
```
