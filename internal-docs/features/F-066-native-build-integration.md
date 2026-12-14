---
id: F-066
name: Native Build Integration (Kotlin, Swift, Pods, Gradle)
type: bridgeInfra
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Makes the Kotlin and Swift shims and their native RPC dependencies actually compile into a Cordova app. Several Cordova defaults silently skip the shims, which would make every `cordova.exec` call hang forever.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
`cordova plugin add` / `cordova prepare` / platform build.

---

## Call Chain
```
plugin.xml (android)                                                             [plugin.xml]
  → <preference GradlePluginKotlinEnabled=true> (applies kotlin-android plugin)
  → <source-file AppsFlyerPlugin.kt target-dir="app/src/main/kotlin/..."> (lands in the real Kotlin source set)
  → <framework src="src/android/cordovaAF.gradle" custom="true" type="gradleReference"> → af-android-sdk-bom 7.0.1, af-android-plugin-bridge 7.0.13, installreferrer 2.1
plugin.xml (ios)
  → <source-file> AppsFlyerPlugin.swift, AppsFlyerAttribution.swift, AppsFlyerX+AppController.m
  → <podspec><pod name="AppsFlyerRPC" spec="7.0.13"/></podspec> (use-frameworks)
  → <hook after_prepare hooks/af_set_swift_version.js> → SWIFT_VERSION = 5.0 when the project defines none   [hooks/af_set_swift_version.js]
```

---

## Files
| File | Role |
|------|------|
| `src/android/cordovaAF.gradle` | Android dependencies |
| `hooks/af_set_swift_version.js` | Sets Swift version |
| `scripts/check-native-version-pairs.sh` | CI gate for known-good iOS/Android version pairs |
| `package.json` | Version pin fields |

---

## Input / Output
| | |
|--|--|
| **Input** | Host Cordova project (cordova-android >= 13, cordova-ios >= 7.1.1). |
| **Output** | Compiled native shims linked against AppsFlyerRPC / af-android-plugin-bridge. |

---

## Tests
`lint-test-build.yml` build jobs (Cordova Android/iOS builds of the E2E app) and `check-native-version-pairs.sh`; no unit test for the hook.

---

## Known Limitations
- Below the declared cordova-android/cordova-ios minimums, `cordova.exec` calls hang instead of failing loudly (per `plugin.xml` comments).
- README still mentions pre-7.0 Kotlin stdlib / RunPath requirements; the current pins live in `plugin.xml`, `cordovaAF.gradle` and `package.json`.

---

## Dependencies
```mermaid
flowchart LR
    F066["F-066 · Native Build Integration (Kotlin, Swift, Pods, Gradle)"]:::bridgeInfra
    classDef bridgeInfra fill:#495057,color:#fff
```
