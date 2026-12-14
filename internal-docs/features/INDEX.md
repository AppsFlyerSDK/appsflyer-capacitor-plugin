# AppsFlyer Capacitor Plugin — Feature Catalog Index

69 catalogued features across 8 categories (47 both, 13 Android-only, 9 iOS-only). Together they cover all 84 public methods in `@appsflyer-sdk/js-core-plugin@7.1.0`'s `RPC_MAP` (see the coverage table below) plus the Capacitor bridge, native lifecycle hooks, and packaging owned by this repo. See `DIAGRAM.md` for the dependency and startup diagrams and the dependency table.

> **Verification status:** Entries were written on **2026-12-14** from the TypeScript entry point (`src/index.ts`, `src/capacitor-transport.ts`, `src/constants.ts`), the Android and iOS bridge sources, the published js-core-plugin 7.1.0 `dist/` files (public API, resolver, `RPC_MAP`), docs, examples, and tests. Native RPC handlers (`af-android-plugin-bridge`, `AppsFlyerRPC`) are binary dependencies and were not inspected; `last_verified` records this source audit, not end-to-end device behavior. Business Purpose sections are code-derived and still marked TODO for product-spec enrichment.

> **How the public API is layered:** apps call `AppsFlyer.<method>()`. The method set and the per-platform wire mapping come from js-core-plugin; this repo owns only the transport, native bridges, lifecycle hooks, and packaging (`bridgeInfrastructure`). A change to js-core-plugin's version can therefore change a feature without a diff in this repo.

---

## bridgeInfrastructure

Capacitor-specific transport, envelope, event channel, threading, availability gating, and native packaging — the only runtime code this repo owns.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-001](F-001-capacitor-rpc-bridge.md) | Capacitor RPC Bridge (AppsFlyer entry point and transport) | active | both |
| [F-002](F-002-response-envelope-normalization.md) | Native Response Envelope Normalization | active | both |
| [F-003](F-003-native-event-channel.md) | Native Event Channel (rpcEvent) | active | both |
| [F-004](F-004-android-rpc-executor-lanes.md) | Android RPC Executor Lanes and Shutdown | active | android |
| [F-005](F-005-platform-availability-gating.md) | Platform Availability Gating (UNSUPPORTED_ON_PLATFORM and web) | active | both |
| [F-006](F-006-native-dependency-packaging.md) | Native Dependency Packaging (Gradle, CocoaPods, SwiftPM) | active | both |
| [F-007](F-007-android-manifest-permissions.md) | Android Manifest Permissions (INTERNET, network state, AD_ID) | active | android |
| [F-067](F-067-plugin-exported-enums.md) | Plugin-Owned Enums (AFPurchaseType, MediationNetwork) | active | both |

---

## sdkCore

SDK lifecycle, identity, session configuration, and low-level SDK settings.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-008](F-008-sdk-initialization.md) | SDK Initialization | active | both |
| [F-009](F-009-session-ready-listener.md) | Session-Ready Listener and Query | active | both |
| [F-010](F-010-sdk-start.md) | SDK Start (session launch) | active | both |
| [F-011](F-011-sdk-stop-kill-switch.md) | SDK Stop (kill switch) and Stopped State | active | both |
| [F-012](F-012-plugin-metadata-reporting.md) | Plugin Metadata Reporting (setPluginInfo) | active | both |
| [F-013](F-013-debug-logging-toggle.md) | Debug Logging Toggle | active | both |
| [F-014](F-014-android-log-level.md) | Android Native Log Level | active | android |
| [F-015](F-015-sdk-version-retrieval.md) | Native SDK Version Retrieval | active | both |
| [F-016](F-016-appsflyer-uid-retrieval.md) | AppsFlyer UID Retrieval | active | both |
| [F-017](F-017-custom-host-configuration.md) | Custom Host Configuration | active | both |
| [F-018](F-018-customer-user-id.md) | Customer User ID (CUID) | active | both |
| [F-019](F-019-custom-install-id.md) | Custom Install ID | active | both |
| [F-020](F-020-min-time-between-sessions.md) | Minimum Time Between Sessions | active | both |
| [F-021](F-021-android-manual-session-lifecycle.md) | Android Manual Session Logging and Pause | active | android |
| [F-022](F-022-android-update-flag.md) | Update vs. Fresh-Install Flag | active | android |
| [F-023](F-023-android-app-id-override.md) | Android App ID Override | active | android |
| [F-024](F-024-android-launcher-activity-referrer.md) | Android Launcher-Activity Referrer Collection | active | android |
| [F-025](F-025-uninstall-measurement.md) | Uninstall Measurement (token + iOS sandbox) | active | both |
| [F-068](F-068-session-ordering-contract.md) | Startup Ordering Contract | active | both |

---

## privacyAndConsent

Consent, opt-outs, identifier collection controls, and hashed PII.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-026](F-026-manual-gdpr-dma-consent.md) | Manual GDPR/DMA Consent | active | both |
| [F-027](F-027-tcf-data-collection.md) | TCF Automatic Consent Collection | active | both |
| [F-028](F-028-user-anonymization.md) | User Anonymization | active | both |
| [F-029](F-029-partner-sharing-filter.md) | Partner Data Sharing Filter | active | both |
| [F-030](F-030-advertising-identifier-opt-out.md) | Advertising Identifier Collection Disable | active | both |
| [F-031](F-031-hashed-pii.md) | Hashed User PII and Clearing | active | both |
| [F-032](F-032-android-device-id-controls.md) | Android Device Identifier Controls (Android ID, IMEI, OAID) | active | android |
| [F-033](F-033-android-data-collection-opt-outs.md) | Android Network Data and AppSet ID Opt-outs | active | android |
| [F-064](F-064-ios-skadnetwork-opt-out.md) | iOS SKAdNetwork Opt-out | active | ios |
| [F-065](F-065-ios-apple-ads-opt-out.md) | iOS Apple Search Ads / Apple Ads Attribution Opt-out | active | ios |
| [F-066](F-066-ios-device-data-controls.md) | iOS Device Data Collection Controls (IDFV, device name) | active | ios |
| [F-069](F-069-ios-strict-mode.md) | iOS Strict Mode (CocoaPods opt-in) | active | ios |

---

## eventsAndRevenue

Reporting in-app events, ad revenue, location, and monetary context.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-047](F-047-in-app-event-logging.md) | In-App Event Logging | active | both |
| [F-048](F-048-ad-revenue-logging.md) | Ad Revenue Logging | active | both |
| [F-049](F-049-currency-code.md) | Currency Code Setting | active | both |
| [F-050](F-050-additional-custom-data.md) | Additional Custom Data | active | both |
| [F-051](F-051-location-logging.md) | Manual Location Logging | active | both |

---

## purchaseValidation

Server-side validation of in-app purchases.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-052](F-052-in-app-purchase-validation.md) | In-App Purchase Validation | active | both |
| [F-053](F-053-ios-receipt-validation-sandbox.md) | iOS Receipt Validation Sandbox Toggle | active | ios |

---

## deepLinking

Conversion data, Unified Deep Linking, and the platform entry points that feed them.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-034](F-034-unified-deep-linking-listener.md) | Unified Deep Linking (UDL) Listener | active | both |
| [F-035](F-035-conversion-data-listener.md) | Conversion Data Listener (GCD) | active | both |
| [F-036](F-036-manual-deep-link-resolution.md) | Manual Deep-Link Resolution (performDeepLinking) | active | both |
| [F-037](F-037-ios-automatic-url-forwarding.md) | iOS Automatic Open-URL and Universal-Link Forwarding | active | ios |
| [F-038](F-038-ios-launch-options-forwarding.md) | iOS Launch-Options Forwarding | active | ios |
| [F-039](F-039-ios-js-open-url-forwarding.md) | iOS JS-Side Open-URL and User-Activity Forwarding | active | ios |
| [F-040](F-040-android-new-intent-forwarding.md) | Android New-Intent Deep-Link Forwarding | active | android |
| [F-041](F-041-deep-link-timeout.md) | Deep-Link Resolution Timeout | active | both |
| [F-042](F-042-resolve-deep-link-urls.md) | ESP Deep-Link URL Resolution Allow-list | active | both |
| [F-043](F-043-deep-link-url-parameter-appending.md) | Deep-Link URL Parameter Appending | active | both |
| [F-044](F-044-push-notification-deep-link-path.md) | Push Notification Deep-Link Path | active | both |
| [F-045](F-045-push-notification-measurement.md) | Push Notification Re-engagement Measurement | active | both |
| [F-046](F-046-facebook-deferred-app-links.md) | Facebook Deferred App Links | active | both |

---

## oneLinkAndGrowth

OneLink invite links, branded domains, and cross-promotion.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-054](F-054-app-invite-onelink-id.md) | App Invite OneLink ID | active | both |
| [F-055](F-055-user-invite-link-generation.md) | User Invite Link Generation | active | both |
| [F-056](F-056-invite-event-logging.md) | User Invite Event Logging | active | both |
| [F-057](F-057-cross-promotion.md) | Cross-Promotion Impression and Click Tracking | active | both |
| [F-058](F-058-onelink-custom-domains.md) | Branded OneLink Domains | active | both |

---

## platformIntegration

Partner hooks and platform-specific attribution sources.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-059](F-059-partner-data.md) | Partner-Specific Data | active | both |
| [F-060](F-060-out-of-store-source.md) | Out-of-Store Install Source | active | android |
| [F-061](F-061-android-preinstall-attribution.md) | Android Preinstall Attribution and Detection | active | android |
| [F-062](F-062-android-attribution-id.md) | Android Attribution ID Retrieval | active | android |
| [F-063](F-063-ios-current-device-language.md) | iOS Current Device Language Override | active | ios |

---

## Public method coverage

Every `RPC_MAP` method and the feature that documents it. `setPluginInfo` is internal (dispatched by `init()`).

| Method | Android | iOS | Feature |
|---|---|---|---|
| `addPushNotificationDeepLinkPath` | ✓ | ✓ | [F-044](F-044-push-notification-deep-link-path.md) |
| `anonymizeUser` | ✓ | ✓ | [F-028](F-028-user-anonymization.md) |
| `appendParametersToDeepLinkingURL` | ✓ | ✓ | [F-043](F-043-deep-link-url-parameter-appending.md) |
| `clearUserPii` | ✓ | ✓ | [F-031](F-031-hashed-pii.md) |
| `collectDataFromLauncherActivity` | ✓ | — | [F-024](F-024-android-launcher-activity-referrer.md) |
| `continueUserActivity` | — | ✓ | [F-039](F-039-ios-js-open-url-forwarding.md) |
| `disableAppSetId` | ✓ | — | [F-033](F-033-android-data-collection-opt-outs.md) |
| `enableDebug` | ✓ | ✓ | [F-013](F-013-debug-logging-toggle.md) |
| `enableFacebookDeferredApplinks` | ✓ | ✓ | [F-046](F-046-facebook-deferred-app-links.md) |
| `enableTCFDataCollection` | ✓ | ✓ | [F-027](F-027-tcf-data-collection.md) |
| `generateInviteLink` | ✓ | ✓ | [F-055](F-055-user-invite-link-generation.md) |
| `getAppsFlyerUID` | ✓ | ✓ | [F-016](F-016-appsflyer-uid-retrieval.md) |
| `getAttributionId` | ✓ | — | [F-062](F-062-android-attribution-id.md) |
| `getHostName` | ✓ | ✓ | [F-017](F-017-custom-host-configuration.md) |
| `getHostPrefix` | ✓ | ✓ | [F-017](F-017-custom-host-configuration.md) |
| `getOutOfStore` | ✓ | — | [F-060](F-060-out-of-store-source.md) |
| `getSdkVersion` | ✓ | ✓ | [F-015](F-015-sdk-version-retrieval.md) |
| `handleLaunchOptions` | — | ✓ | [F-038](F-038-ios-launch-options-forwarding.md) |
| `handleOpenUrl` | — | ✓ | [F-039](F-039-ios-js-open-url-forwarding.md) |
| `handleOpenURL` | — | ✓ | [F-039](F-039-ios-js-open-url-forwarding.md) |
| `handlePushNotification` | — | ✓ | [F-045](F-045-push-notification-measurement.md) |
| `init` | ✓ | ✓ | [F-008](F-008-sdk-initialization.md) |
| `isPreInstalledApp` | ✓ | — | [F-061](F-061-android-preinstall-attribution.md) |
| `isSessionReady` | ✓ | ✓ | [F-009](F-009-session-ready-listener.md) |
| `isStopped` | ✓ | ✓ | [F-011](F-011-sdk-stop-kill-switch.md) |
| `logAdRevenue` | ✓ | ✓ | [F-048](F-048-ad-revenue-logging.md) |
| `logAndOpenStore` | ✓ | ✓ | [F-057](F-057-cross-promotion.md) |
| `logCrossPromoteImpression` | ✓ | ✓ | [F-057](F-057-cross-promotion.md) |
| `logEvent` | ✓ | ✓ | [F-047](F-047-in-app-event-logging.md) |
| `logInvite` | ✓ | ✓ | [F-056](F-056-invite-event-logging.md) |
| `logLocation` | ✓ | ✓ | [F-051](F-051-location-logging.md) |
| `logSession` | ✓ | — | [F-021](F-021-android-manual-session-lifecycle.md) |
| `onPause` | ✓ | — | [F-021](F-021-android-manual-session-lifecycle.md) |
| `performDeepLinking` | ✓ | ✓ | [F-036](F-036-manual-deep-link-resolution.md) |
| `registerConversionListener` | ✓ | ✓ | [F-035](F-035-conversion-data-listener.md) |
| `registerDeepLinkListener` | ✓ | ✓ | [F-034](F-034-unified-deep-linking-listener.md) |
| `registerSessionReadyListener` | ✓ | ✓ | [F-009](F-009-session-ready-listener.md) |
| `sendPushNotificationData` | ✓ | — | [F-045](F-045-push-notification-measurement.md) |
| `setAdditionalData` | ✓ | ✓ | [F-050](F-050-additional-custom-data.md) |
| `setAndroidIdData` | ✓ | — | [F-032](F-032-android-device-id-controls.md) |
| `setAppId` | ✓ | — | [F-023](F-023-android-app-id-override.md) |
| `setAppInviteOneLink` | ✓ | ✓ | [F-054](F-054-app-invite-onelink-id.md) |
| `setCollectAndroidID` | ✓ | — | [F-032](F-032-android-device-id-controls.md) |
| `setConsentData` | ✓ | ✓ | [F-026](F-026-manual-gdpr-dma-consent.md) |
| `setCurrencyCode` | ✓ | ✓ | [F-049](F-049-currency-code.md) |
| `setCurrentDeviceLanguage` | — | ✓ | [F-063](F-063-ios-current-device-language.md) |
| `setCustomerUserId` | ✓ | ✓ | [F-018](F-018-customer-user-id.md) |
| `setDeepLinkTimeout` | ✓ | ✓ | [F-041](F-041-deep-link-timeout.md) |
| `setDisableAdvertisingIdentifiers` | ✓ | ✓ | [F-030](F-030-advertising-identifier-opt-out.md) |
| `setDisableAppleAdsAttribution` | — | ✓ | [F-065](F-065-ios-apple-ads-opt-out.md) |
| `setDisableCollectASA` | — | ✓ | [F-065](F-065-ios-apple-ads-opt-out.md) |
| `setDisableIDFVCollection` | — | ✓ | [F-066](F-066-ios-device-data-controls.md) |
| `setDisableNetworkData` | ✓ | — | [F-033](F-033-android-data-collection-opt-outs.md) |
| `setDisableSKAdNetwork` | — | ✓ | [F-064](F-064-ios-skadnetwork-opt-out.md) |
| `setFacebookDeferredAppLink` | — | ✓ | [F-046](F-046-facebook-deferred-app-links.md) |
| `setHost` | ✓ | ✓ | [F-017](F-017-custom-host-configuration.md) |
| `setImeiData` | ✓ | — | [F-032](F-032-android-device-id-controls.md) |
| `setInstallId` | ✓ | ✓ | [F-019](F-019-custom-install-id.md) |
| `setIsUpdate` | ✓ | — | [F-022](F-022-android-update-flag.md) |
| `setLogLevel` | ✓ | — | [F-014](F-014-android-log-level.md) |
| `setMinTimeBetweenSessions` | ✓ | ✓ | [F-020](F-020-min-time-between-sessions.md) |
| `setOaidData` | ✓ | — | [F-032](F-032-android-device-id-controls.md) |
| `setOneLinkCustomDomain` | ✓ | ✓ | [F-058](F-058-onelink-custom-domains.md) |
| `setOutOfStore` | ✓ | — | [F-060](F-060-out-of-store-source.md) |
| `setPartnerData` | ✓ | ✓ | [F-059](F-059-partner-data.md) |
| `setPluginInfo` | ✓ | ✓ | [F-012](F-012-plugin-metadata-reporting.md) |
| `setPreinstallAttribution` | ✓ | — | [F-061](F-061-android-preinstall-attribution.md) |
| `setResolveDeepLinkURLs` | ✓ | ✓ | [F-042](F-042-resolve-deep-link-urls.md) |
| `setSharingFilterForPartners` | ✓ | ✓ | [F-029](F-029-partner-sharing-filter.md) |
| `setShouldCollectDeviceName` | — | ✓ | [F-066](F-066-ios-device-data-controls.md) |
| `setUseReceiptValidationSandbox` | — | ✓ | [F-053](F-053-ios-receipt-validation-sandbox.md) |
| `setUserEmail` | ✓ | ✓ | [F-031](F-031-hashed-pii.md) |
| `setUserFbLoginId` | ✓ | ✓ | [F-031](F-031-hashed-pii.md) |
| `setUserFirstName` | ✓ | ✓ | [F-031](F-031-hashed-pii.md) |
| `setUserLastName` | ✓ | ✓ | [F-031](F-031-hashed-pii.md) |
| `setUserPhone` | ✓ | ✓ | [F-031](F-031-hashed-pii.md) |
| `setUseUninstallSandbox` | — | ✓ | [F-025](F-025-uninstall-measurement.md) |
| `start` | ✓ | ✓ | [F-010](F-010-sdk-start.md) |
| `stop` | ✓ | ✓ | [F-011](F-011-sdk-stop-kill-switch.md) |
| `unregisterConversionListener` | ✓ | — | [F-035](F-035-conversion-data-listener.md) |
| `unregisterDeepLinkListener` | ✓ | — | [F-034](F-034-unified-deep-linking-listener.md) |
| `unregisterSessionReadyListener` | ✓ | ✓ | [F-009](F-009-session-ready-listener.md) |
| `updateServerUninstallToken` | ✓ | ✓ | [F-025](F-025-uninstall-measurement.md) |
| `validateAndLogInAppPurchase` | ✓ | ✓ | [F-052](F-052-in-app-purchase-validation.md) |
