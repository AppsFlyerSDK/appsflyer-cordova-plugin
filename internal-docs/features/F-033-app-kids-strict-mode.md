---
id: F-033
name: App-Kids Strict Mode
type: privacyConsent
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Build-time switch that removes advertising-ID collection entirely (COPPA / Google Play Families): iOS swaps the pod to `AppsFlyerRPC/Strict`, Android strips the `AD_ID` permission. Without it, kids apps would ship ad-ID collection code/permissions.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
`cordova prepare` (`after_prepare` hook) when `<preference name="AppsFlyerStrictMode" value="true"/>` is in the app's `config.xml`.

---

## Call Chain
```
cordova prepare (after_prepare)                          [plugin.xml: <hook type="after_prepare" src="hooks/af_strict_mode.js"/> on android + ios]
  → af_strict_mode.js: isStrictModeEnabled(config.xml)     [hooks/af_strict_mode.js]
    → iOS: handleIos → updatePodfile (AppsFlyerRPC ↔ AppsFlyerRPC/Strict) → runPodInstall (pod install)
    → Android: updateAndroidManifest → remove com.google.android.gms.permission.AD_ID
```

---

## Files
| File | Role |
|------|------|
| `hooks/af_strict_mode.js` | Hook implementation |
| `plugin.xml` | Registers the hook for both platforms; declares the `AD_ID` permission |
| `docs/Hooks.md` | User documentation |

---

## Input / Output
| | |
|--|--|
| **Input** | `config.xml` preference `AppsFlyerStrictMode` (`true`/`false`, case-insensitive). |
| **Output** | Rewritten `platforms/ios/Podfile` (+ `pod install`) and/or prepared `AndroidManifest.xml`. |

---

## Tests
`src/__tests__/af-strict-mode.test.ts` covers preference parsing, Podfile switching both ways, and manifest stripping.

---

## Known Limitations
- If `pod install` fails, the hook only warns; the build may keep the non-strict pod until the user runs it.
- Disabling strict mode restores the Podfile, but the hook never re-adds the `AD_ID` permission it removed (`updateAndroidManifest` is a no-op when disabled); whether Cordova re-applies the `plugin.xml` config-file munge on the next prepare is not verified — re-adding the platform is the safe path.

---

## Dependencies
```mermaid
flowchart LR
    F033["F-033 · App-Kids Strict Mode"]:::privacyConsent
    classDef privacyConsent fill:#12B886,color:#fff
```
