# AppsFlyer Cordova Plugin

## Overview
Apache Cordova plugin (`cordova-plugin-appsflyer-sdk`) providing AppsFlyer attribution, deep
linking and analytics for iOS and Android. Since 7.0.2 the plugin is a thin transport over the
shared AppsFlyer RPC core: the public JS API is `AppsFlyerSDK` from
`@appsflyer-sdk/js-core-plugin` (pinned in `package.json`), every call is serialized as
`{method, params}` JSON and sent over `cordova.exec` to one Kotlin shim (Android,
`af-android-plugin-bridge`) and one Swift shim (iOS, `AppsFlyerRPC` pod). Version pins
(`package.json`): plugin `version`, `iosSdkVersion` (AppsFlyerRPC), `iosFrameworkVersion`,
`androidSdkVersion` (af-android-sdk-bom), `androidPluginBridgeVersion`. Requires cordova >= 12,
cordova-android >= 13, cordova-ios >= 7.1.1 (`plugin.xml`).

## Starting a feature

To start the full feature delivery workflow, use the slash command:

```
/af-ship <short description>
```

This invokes Alice, who writes a PRD, coordinates Bob and Erin if needed, and
manages Dave through tech design, implementation, and feature documentation.
Nothing else triggers the full workflow — all other requests go directly to the
relevant skill. See `.claude/WORKFLOW.md` for the skill communication map.

## Direct invocation

For everything outside of feature delivery, invoke skills directly:

| Task | Invoke |
|------|--------|
| Code question, architecture, implementation | `dave-cordova-engineer` |
| Maintenance task (see list below) | `dave-cordova-engineer` |
| Platform API research, version behavior | `bob-cordova-researcher` |
| Payload analysis, field mapping, schema review | `erin-cordova-analyst` |
| RC / release workflow edits (`rc-release.yml`, `rc-smoke.yml`, `promote-release.yml`, `lint-test-build.yml`) | `cordova-rc-release` |
| E2E / smoke CI workflows, `ENV_FILE`, sibling copy | `cordova-smoke-ci-alignment` |
| Run or triage E2E / smoke reports locally | `cordova-scenario-runner` |
| `test-app/` changes against the tooling test-app contract | `cordova-test-app-contract` |

## Architecture
- `src/index.ts` — builds the singleton `new AppsFlyerSDK(new CordovaTransport(), {plugin: 'cordova', pluginVersion})`, re-exports js-core-plugin + local constants, installs a no-op `window.handleOpenURL`
- `src/cordova-transport.ts` — `CordovaTransport` (`RpcTransport` seam): `call()` → `cordova.exec('AppsFlyerPlugin', 'executeRpc')`, `subscribe()` → one native `subscribeRpcEvents` slot fanned out to JS listeners; `AppsFlyerRpcError`
- `src/constants.ts` — `MediationNetwork`, `AFPurchaseType` (must match js-core-plugin rpc-map valueMaps)
- `www/appsflyer.js` — **generated** esbuild bundle (`npm run build`), clobbers `window.plugins.appsFlyer`
- `src/android/com/appsflyer/cordova/plugin/AppsFlyerPlugin.kt` — Android shim: `executeRpc` / `subscribeRpcEvents`, two executors (await-response pool vs serial), `onNewIntent` deep-link forwarding, `{success,data|error}` normalization
- `src/android/cordovaAF.gradle` — af-android-sdk-bom, `af-android-plugin-bridge`, install referrer
- `src/ios/AppsFlyerPlugin.swift` — iOS shim: `executeRpc` → `AppsFlyerRPCBridge.shared.executeJson`, `subscribeRpcEvents`, envelope normalization, marks `bridgeReady` after `initialize`
- `src/ios/AppsFlyerAttribution.swift` + `src/ios/AppsFlyerX+AppController.m` — AppDelegate swizzling (open URL, universal links, launch options) buffered until the bridge is ready; disable with `AFSDK_DISABLE_APP_DELEGATE`
- `hooks/af_strict_mode.js`, `hooks/af_set_swift_version.js` — `after_prepare` hooks (app-kids strict mode, Swift version)
- `plugin.xml` — Cordova packaging (read its comments before changing anything)
- `docs/` — public user docs (`API.md`, `Guides.md`, `Installation.md`, `Hooks.md`); `internal-docs/features/` — feature catalog
- `test-app/`, `.af-e2e/`, `.af-smoke/`, `scripts/` — scenario-runner E2E / RC smoke automation; `examples/` — demo apps

## Commands
```bash
npm install
npm test                 # gen:version + typecheck (tsc) + vitest
npm run build            # regenerate www/appsflyer.js (+ dist-types) and verify bundle shape
(cd android-tests && ./gradlew testDebugUnitTest)
(cd ios-tests && xcodebuild -scheme AppsFlyerCordovaShim -destination "platform=iOS Simulator,id=<udid>" test)
make e2e-android | make e2e-ios   # device E2E via scripts/af-scenario-runner.sh
```

## Key Patterns
- No per-method native code: new SDK capabilities belong in the RPC schema / js-core-plugin and the
  native RPC libraries. Do not reshape params per platform in this repo's JS.
- Both native shims must produce byte-compatible envelopes (`ios-tests` has Android-parity tests).
- `www/appsflyer.js` and `src/version.ts` are generated — never hand-edit; commit the bundle with
  the `src/*.ts` change.
- Never log request or event JSON natively — deep-link URLs can carry PII.

## Documentation review

After every code change, review the related documentation and update it when behavior, public
API, parameters, configuration, or compatibility changed. If nothing needs updating, say which
docs were reviewed and why they remain accurate.

| Changed | Review |
|---------|--------|
| Public JS API / js-core-plugin bump | `docs/API.md`, `README.md`, `RELEASENOTES.md` |
| Behavior of a catalogued feature | matching `internal-docs/features/F-NNN-*.md` and `internal-docs/features/INDEX.md` |
| Native pins / packaging / hooks | `README.md` "built for", `docs/Installation.md`, `docs/Hooks.md` |
| Deep-link plumbing | `docs/Guides.md`, `docs/API.md` deep-linking section |
| Anything the demos or test app exercise | `examples/`, `test-app/` |

## Maintenance bypass

The following do not require a PRD or Alice review — invoke Dave directly:

- Version bumps of the plugin or native pins (`package.json`, `plugin.xml`, `src/android/cordovaAF.gradle`, README "built for" block) with no public API change — keep `scripts/check-native-version-pairs.sh` green
- Bumping `@appsflyer-sdk/js-core-plugin` when the RPC schema/public API is unchanged (re-run `npm run build`, commit `www/appsflyer.js`)
- `RELEASENOTES.md` updates
- devDependency bumps (`esbuild`, `typescript`, `vitest`, `@types/*`)
- CI workflow / scenario-runner / `scripts/` fixes that do not change plugin runtime behavior
- `test-app/`, `examples/`, `.af-e2e/`, `.af-smoke/` changes that keep the test-app contract
- Lint/formatting fixes, comment cleanup, dead-code removal with no public API change
- Doc-only edits in `docs/`, `README.md`, or `internal-docs/`

## Output contract

Every `/af-ship` deliverable must include:

- Alice PRD (`internal-docs/prds/`)
- Bob findings (if invoked) (`internal-docs/researches/`)
- Erin payload impact (if invoked)
- Dave tech design (`internal-docs/tech-designs/`)
- Dave implementation + unit tests
- Dave feature doc (`internal-docs/features/`)
- Alice sign-off at each phase
