---
id: F-065
name: JS Bundle and window.plugins.appsFlyer Export
type: bridgeInfra
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-063"]
---

## Business Purpose
Packages the TypeScript layer and js-core-plugin into one CommonJS bundle that Cordova clobbers onto `window.plugins.appsFlyer`, exposing the `AppsFlyerSDK` instance methods directly (so `window.plugins.appsFlyer.init(...)` works) plus constants (`AFPurchaseType`, `MediationNetwork`), error classes and types.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Build time (`npm run build`, also `prepublishOnly`); runtime on `deviceready` via Cordova's js-module loader.

---

## Call Chain
```
npm run build → gen:version → typecheck → build:types (dist-types/) → esbuild src/index.ts --bundle --format=cjs   [package.json]
  --footer: module.exports = Object.assign(module.exports.default, module.exports)
  → www/appsflyer.js → node scripts/verify-bundle-shape.mjs (callable instance, no export/method collisions)
plugin.xml <js-module src="www/appsflyer.js"><clobbers target="window.plugins.appsFlyer"/>
```

---

## Files
| File | Role |
|------|------|
| `www/appsflyer.js` | Generated bundle (committed) |
| `package.json` | `build`, `types: dist-types/index.d.ts` |
| `scripts/verify-bundle-shape.mjs` | Post-build assertions on the bundle shape |
| `src/__tests__/public-types.smoke.ts` | Typecheck smoke for public types |

---

## Input / Output
| | |
|--|--|
| **Input** | `src/*.ts` + `@appsflyer-sdk/js-core-plugin`. |
| **Output** | `www/appsflyer.js` and `dist-types/` declarations. |

---

## Tests
`scripts/verify-bundle-shape.mjs` (run by `npm run build`); `src/__tests__/index.test.ts` (named and default export are the same instance).

---

## Known Limitations
- The footer merge is untyped; a named export colliding with an `AppsFlyerSDK` method would shadow it — the verify script is the only guard.
- Forgetting `npm run build` leaves a stale committed bundle that does not match `src/`.

---

## Dependencies
```mermaid
flowchart LR
    F065["F-065 · JS Bundle and window.plugins.appsFlyer Export"]:::bridgeInfra -->|"depends on"| F063["F-063 · Cordova RPC Transport and Response Envelope"]:::bridgeInfra
    classDef bridgeInfra fill:#495057,color:#fff
```
