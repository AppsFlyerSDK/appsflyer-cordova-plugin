# AppsFlyer Cordova Plugin — Feature Catalog Index

66 catalogued features across 6 categories, covering all 84 public `AppsFlyerSDK` methods exposed through `window.plugins.appsFlyer` plus the Cordova-specific native integration (AppDelegate swizzle, `onNewIntent`, strict-mode hook, event fan-out, bundle export, build wiring). See `DIAGRAM.md` for runtime/init dependency diagrams and the verified dependency table, and `TEMPLATE.md` for the per-feature file format.

> **Verification status:** Every entry was checked on **2026-12-14** against the Cordova plugin sources on `development` (`src/index.ts`, `src/cordova-transport.ts`, `src/android/.../AppsFlyerPlugin.kt`, `src/ios/*.swift`, `src/ios/*.m`, `plugin.xml`, `hooks/`), the pinned public API in `@appsflyer-sdk/js-core-plugin` 7.1.0 (`dist/appsflyer-sdk.js`, `dist/rpc-resolver.js`, `dist/generated/rpc-map.js`) and the three in-repo test suites. Native leaf behavior lives in the closed/binary RPC libraries (`af-android-plugin-bridge` 7.0.13, `AppsFlyerRPC` 7.0.13), so call chains end at `AppsFlyerRpcHandler.execute` / `AppsFlyerRPCBridge.executeJson`. `last_verified` records an implementation audit, not proof of end-to-end device behavior.

> **Product context:** Business Purpose sections were written from code and repo docs only. Notion enrichment (Phase 4 of `.claude/prompts/generate-feature-catalog.md`) was skipped because no Notion database is configured for this repo; each feature file carries a TODO line for it.

---

## sdkCore

SDK lifecycle, identity, session control and low-level SDK configuration.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-001](F-001-sdk-initialization.md) | SDK Initialization | active | both |
| [F-002](F-002-session-ready-listener.md) | Session-Ready Listener | active | both |
| [F-003](F-003-sdk-start.md) | SDK Start (session launch) | active | both |
| [F-004](F-004-sdk-stop-kill-switch.md) | SDK Stop (kill switch) and Status | active | both |
| [F-005](F-005-debug-logging.md) | Debug Logging Toggle | active | both |
| [F-006](F-006-android-log-level.md) | Android Log Level | active | android |
| [F-007](F-007-sdk-version-retrieval.md) | SDK Version Retrieval | active | both |
| [F-008](F-008-appsflyer-uid-retrieval.md) | AppsFlyer UID Retrieval | active | both |
| [F-009](F-009-plugin-identity-reporting.md) | Plugin Identity Reporting | active | both |
| [F-010](F-010-custom-host-configuration.md) | Custom Host Configuration | active | both |
| [F-011](F-011-min-time-between-sessions.md) | Minimum Time Between Sessions | active | both |
| [F-012](F-012-customer-user-id.md) | Customer User ID (CUID) | active | both |
| [F-013](F-013-custom-install-id.md) | Custom Install ID | active | both |
| [F-014](F-014-additional-custom-data.md) | Additional Custom Data | active | both |
| [F-015](F-015-currency-code.md) | Currency Code Setting | active | both |
| [F-016](F-016-update-vs-fresh-install-flag.md) | Update vs. Fresh-Install Flag | active | android |
| [F-017](F-017-android-app-id-override.md) | Android App ID Override | active | android |
| [F-018](F-018-android-manual-session-logging.md) | Android Manual Session Logging and onPause | active | android |
| [F-019](F-019-uninstall-measurement.md) | Uninstall Measurement | active | both |
| [F-020](F-020-current-device-language.md) | Current Device Language Override | active | ios |

## privacyConsent

Consent, opt-outs, device-identifier controls, hashed PII and app-kids strict mode.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-021](F-021-manual-gdpr-dma-consent.md) | Manual GDPR/DMA Consent | active | both |
| [F-022](F-022-tcf-automatic-consent.md) | TCF Automatic Consent Collection | active | both |
| [F-023](F-023-user-anonymization.md) | User Anonymization | active | both |
| [F-024](F-024-advertising-identifier-disable.md) | Advertising Identifier Collection Disable | active | both |
| [F-025](F-025-android-id-collection.md) | Android ID Collection Opt-in | active | android |
| [F-026](F-026-manual-device-id-override.md) | Manual IMEI / OAID / Android ID Override | active | android |
| [F-027](F-027-disable-network-data.md) | Disable Network Data Collection | active | android |
| [F-028](F-028-appset-id-opt-out.md) | AppSet ID Collection Opt-out | active | android |
| [F-029](F-029-ios-device-data-controls.md) | iOS Device Name and IDFV Collection Controls | active | ios |
| [F-030](F-030-apple-search-ads-opt-out.md) | Apple Search Ads / Apple Ads Attribution Opt-out | active | ios |
| [F-031](F-031-skadnetwork-opt-out.md) | SKAdNetwork Opt-out | active | ios |
| [F-032](F-032-hashed-user-pii.md) | User PII Collection and Clearing | active | both |
| [F-033](F-033-app-kids-strict-mode.md) | App-Kids Strict Mode | active | both |

## deepLinking

Conversion data, Unified Deep Linking, native deep-link entry points and deep-link configuration.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-034](F-034-conversion-data-listener.md) | Conversion Data Listener (GCD) | active | both |
| [F-035](F-035-unified-deep-linking-listener.md) | Unified Deep Linking (UDL) Listener | active | both |
| [F-036](F-036-manual-deep-link-trigger.md) | Manual Deep-Link Resolution (performDeepLinking) | active | both |
| [F-037](F-037-ios-appdelegate-deep-link-entry-points.md) | iOS AppDelegate Deep-Link Entry Points | active | ios |
| [F-038](F-038-android-new-intent-deep-link-forwarding.md) | Android New-Intent Deep-Link Forwarding | active | android |
| [F-039](F-039-ios-manual-open-url-rpcs.md) | iOS Manual Open-URL / User-Activity / Launch-Options RPCs | active | ios |
| [F-040](F-040-deep-link-url-resolution-allow-list.md) | Deep-Link URL Resolution Allow-list | active | both |
| [F-041](F-041-deep-link-timeout.md) | Deep-Link Resolution Timeout | active | both |
| [F-042](F-042-deep-link-url-parameter-appending.md) | Deep-Link URL Parameter Appending | active | both |
| [F-043](F-043-push-notification-deep-link-path.md) | Push Notification Deep-Link Path | active | both |
| [F-044](F-044-push-notification-attribution.md) | Push Notification Attribution | active | both |
| [F-045](F-045-facebook-deferred-app-links.md) | Facebook Deferred App Links | active | both |
| [F-046](F-046-custom-url-scheme-handleopenurl-guard.md) | Custom URL Scheme handleOpenURL Guard | active | both |

## measurement

In-app events, ad revenue, purchase validation and location logging.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-047](F-047-in-app-event-logging.md) | In-App Event Logging | active | both |
| [F-048](F-048-ad-revenue-logging.md) | Ad Revenue Logging | active | both |
| [F-049](F-049-in-app-purchase-validation.md) | In-App Purchase Validation | active | both |
| [F-050](F-050-ios-receipt-validation-sandbox.md) | iOS Receipt Validation Sandbox Toggle | active | ios |
| [F-051](F-051-manual-location-logging.md) | Manual Location Logging | active | both |

## growthAndPartners

OneLink invites, cross-promotion, partner data/sharing and Android install-source attribution.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-052](F-052-user-invite-link-generation.md) | User Invite Link Generation (OneLink) | active | both |
| [F-053](F-053-app-invite-onelink-id.md) | App Invite OneLink ID Configuration | active | both |
| [F-054](F-054-invite-logging.md) | Invite Logging | active | both |
| [F-055](F-055-cross-promotion.md) | Cross-Promotion Impression and Click | active | both |
| [F-056](F-056-custom-onelink-domains.md) | Custom / Branded OneLink Domains | active | both |
| [F-057](F-057-partner-sharing-filter.md) | Partner Postback Sharing Filter | active | both |
| [F-058](F-058-partner-specific-data.md) | Partner-Specific Data | active | both |
| [F-059](F-059-out-of-store-install-source.md) | Out-of-Store Install Source | active | android |
| [F-060](F-060-android-preinstall-attribution.md) | Android Preinstall Attribution and Detection | active | android |
| [F-061](F-061-android-facebook-attribution-id.md) | Android Facebook Attribution ID Retrieval | active | android |
| [F-062](F-062-android-launcher-activity-referrer.md) | Android Launcher-Activity Data Collection | active | android |

## bridgeInfra

The Cordova-specific plumbing every RPC feature rides on: transport, events, JS packaging, native build integration.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-063](F-063-cordova-rpc-transport.md) | Cordova RPC Transport and Response Envelope | active | both |
| [F-064](F-064-native-event-subscription.md) | Native Event Subscription and Listener Fan-out | active | both |
| [F-065](F-065-js-bundle-and-global-export.md) | JS Bundle and window.plugins.appsFlyer Export | active | both |
| [F-066](F-066-native-build-integration.md) | Native Build Integration (Kotlin, Swift, Pods, Gradle) | active | both |

---

## Public method → feature lookup

Every public method in js-core-plugin's `RPC_MAP` maps to exactly one feature. `—` means the method rejects with `AppsFlyerError('UNSUPPORTED_ON_PLATFORM')` on that platform before reaching native code.

| Method | Feature | Android | iOS |
|--------|---------|---------|-----|
| `addPushNotificationDeepLinkPath` | [F-043](F-043-push-notification-deep-link-path.md) | yes | yes |
| `anonymizeUser` | [F-023](F-023-user-anonymization.md) | yes | yes |
| `appendParametersToDeepLinkingURL` | [F-042](F-042-deep-link-url-parameter-appending.md) | yes | yes |
| `clearUserPii` | [F-032](F-032-hashed-user-pii.md) | yes | yes |
| `collectDataFromLauncherActivity` | [F-062](F-062-android-launcher-activity-referrer.md) | yes | — |
| `continueUserActivity` | [F-039](F-039-ios-manual-open-url-rpcs.md) | — | yes |
| `disableAppSetId` | [F-028](F-028-appset-id-opt-out.md) | yes | — |
| `enableDebug` | [F-005](F-005-debug-logging.md) | yes | yes |
| `enableFacebookDeferredApplinks` | [F-045](F-045-facebook-deferred-app-links.md) | yes | yes |
| `enableTCFDataCollection` | [F-022](F-022-tcf-automatic-consent.md) | yes | yes |
| `generateInviteLink` | [F-052](F-052-user-invite-link-generation.md) | yes | yes |
| `getAppsFlyerUID` | [F-008](F-008-appsflyer-uid-retrieval.md) | yes | yes |
| `getAttributionId` | [F-061](F-061-android-facebook-attribution-id.md) | yes | — |
| `getHostName` | [F-010](F-010-custom-host-configuration.md) | yes | yes |
| `getHostPrefix` | [F-010](F-010-custom-host-configuration.md) | yes | yes |
| `getOutOfStore` | [F-059](F-059-out-of-store-install-source.md) | yes | — |
| `getSdkVersion` | [F-007](F-007-sdk-version-retrieval.md) | yes | yes |
| `handleLaunchOptions` | [F-039](F-039-ios-manual-open-url-rpcs.md) | — | yes |
| `handleOpenUrl` | [F-039](F-039-ios-manual-open-url-rpcs.md) | — | yes |
| `handleOpenURL` | [F-039](F-039-ios-manual-open-url-rpcs.md) | — | yes |
| `handlePushNotification` | [F-044](F-044-push-notification-attribution.md) | — | yes |
| `init` | [F-001](F-001-sdk-initialization.md) | yes | yes |
| `isPreInstalledApp` | [F-060](F-060-android-preinstall-attribution.md) | yes | — |
| `isSessionReady` | [F-002](F-002-session-ready-listener.md) | yes | yes |
| `isStopped` | [F-004](F-004-sdk-stop-kill-switch.md) | yes | yes |
| `logAdRevenue` | [F-048](F-048-ad-revenue-logging.md) | yes | yes |
| `logAndOpenStore` | [F-055](F-055-cross-promotion.md) | yes | yes |
| `logCrossPromoteImpression` | [F-055](F-055-cross-promotion.md) | yes | yes |
| `logEvent` | [F-047](F-047-in-app-event-logging.md) | yes | yes |
| `logInvite` | [F-054](F-054-invite-logging.md) | yes | yes |
| `logLocation` | [F-051](F-051-manual-location-logging.md) | yes | yes |
| `logSession` | [F-018](F-018-android-manual-session-logging.md) | yes | — |
| `onPause` | [F-018](F-018-android-manual-session-logging.md) | yes | — |
| `performDeepLinking` | [F-036](F-036-manual-deep-link-trigger.md) | yes | yes |
| `registerConversionListener` | [F-034](F-034-conversion-data-listener.md) | yes | yes |
| `registerDeepLinkListener` | [F-035](F-035-unified-deep-linking-listener.md) | yes | yes |
| `registerSessionReadyListener` | [F-002](F-002-session-ready-listener.md) | yes | yes |
| `sendPushNotificationData` | [F-044](F-044-push-notification-attribution.md) | yes | — |
| `setAdditionalData` | [F-014](F-014-additional-custom-data.md) | yes | yes |
| `setAndroidIdData` | [F-026](F-026-manual-device-id-override.md) | yes | — |
| `setAppId` | [F-017](F-017-android-app-id-override.md) | yes | — |
| `setAppInviteOneLink` | [F-053](F-053-app-invite-onelink-id.md) | yes | yes |
| `setCollectAndroidID` | [F-025](F-025-android-id-collection.md) | yes | — |
| `setConsentData` | [F-021](F-021-manual-gdpr-dma-consent.md) | yes | yes |
| `setCurrencyCode` | [F-015](F-015-currency-code.md) | yes | yes |
| `setCurrentDeviceLanguage` | [F-020](F-020-current-device-language.md) | — | yes |
| `setCustomerUserId` | [F-012](F-012-customer-user-id.md) | yes | yes |
| `setDeepLinkTimeout` | [F-041](F-041-deep-link-timeout.md) | yes | yes |
| `setDisableAdvertisingIdentifiers` | [F-024](F-024-advertising-identifier-disable.md) | yes | yes |
| `setDisableAppleAdsAttribution` | [F-030](F-030-apple-search-ads-opt-out.md) | — | yes |
| `setDisableCollectASA` | [F-030](F-030-apple-search-ads-opt-out.md) | — | yes |
| `setDisableIDFVCollection` | [F-029](F-029-ios-device-data-controls.md) | — | yes |
| `setDisableNetworkData` | [F-027](F-027-disable-network-data.md) | yes | — |
| `setDisableSKAdNetwork` | [F-031](F-031-skadnetwork-opt-out.md) | — | yes |
| `setFacebookDeferredAppLink` | [F-045](F-045-facebook-deferred-app-links.md) | — | yes |
| `setHost` | [F-010](F-010-custom-host-configuration.md) | yes | yes |
| `setImeiData` | [F-026](F-026-manual-device-id-override.md) | yes | — |
| `setInstallId` | [F-013](F-013-custom-install-id.md) | yes | yes |
| `setIsUpdate` | [F-016](F-016-update-vs-fresh-install-flag.md) | yes | — |
| `setLogLevel` | [F-006](F-006-android-log-level.md) | yes | — |
| `setMinTimeBetweenSessions` | [F-011](F-011-min-time-between-sessions.md) | yes | yes |
| `setOaidData` | [F-026](F-026-manual-device-id-override.md) | yes | — |
| `setOneLinkCustomDomain` | [F-056](F-056-custom-onelink-domains.md) | yes | yes |
| `setOutOfStore` | [F-059](F-059-out-of-store-install-source.md) | yes | — |
| `setPartnerData` | [F-058](F-058-partner-specific-data.md) | yes | yes |
| `setPluginInfo` | [F-009](F-009-plugin-identity-reporting.md) | yes | yes |
| `setPreinstallAttribution` | [F-060](F-060-android-preinstall-attribution.md) | yes | — |
| `setResolveDeepLinkURLs` | [F-040](F-040-deep-link-url-resolution-allow-list.md) | yes | yes |
| `setSharingFilterForPartners` | [F-057](F-057-partner-sharing-filter.md) | yes | yes |
| `setShouldCollectDeviceName` | [F-029](F-029-ios-device-data-controls.md) | — | yes |
| `setUseReceiptValidationSandbox` | [F-050](F-050-ios-receipt-validation-sandbox.md) | — | yes |
| `setUserEmail` | [F-032](F-032-hashed-user-pii.md) | yes | yes |
| `setUserFbLoginId` | [F-032](F-032-hashed-user-pii.md) | yes | yes |
| `setUserFirstName` | [F-032](F-032-hashed-user-pii.md) | yes | yes |
| `setUserLastName` | [F-032](F-032-hashed-user-pii.md) | yes | yes |
| `setUserPhone` | [F-032](F-032-hashed-user-pii.md) | yes | yes |
| `setUseUninstallSandbox` | [F-019](F-019-uninstall-measurement.md) | — | yes |
| `start` | [F-003](F-003-sdk-start.md) | yes | yes |
| `stop` | [F-004](F-004-sdk-stop-kill-switch.md) | yes | yes |
| `unregisterConversionListener` | [F-034](F-034-conversion-data-listener.md) | yes | — |
| `unregisterDeepLinkListener` | [F-035](F-035-unified-deep-linking-listener.md) | yes | — |
| `unregisterSessionReadyListener` | [F-002](F-002-session-ready-listener.md) | yes | yes |
| `updateServerUninstallToken` | [F-019](F-019-uninstall-measurement.md) | yes | yes |
| `validateAndLogInAppPurchase` | [F-049](F-049-in-app-purchase-validation.md) | yes | yes |
