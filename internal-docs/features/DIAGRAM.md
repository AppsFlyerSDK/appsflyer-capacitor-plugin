# AppsFlyer Capacitor Plugin — Feature Diagrams

> **Verification status:** Every edge below was generated from the `depends_on` frontmatter of the 69 feature files on **2026-12-14** and checked against `src/`, the Android/iOS bridge sources, and js-core-plugin 7.1.0's resolver and `RPC_MAP`.

## Section 1 — Runtime Flow (declared dependencies)

`A --> B` means **feature A declares B in `depends_on`**. Every RPC-backed feature depends on F-001 (the Capacitor RPC bridge); to keep the graph readable those edges are drawn once per category subgraph (`subgraph --> F001`) instead of once per feature. Features listed in a subgraph with no other edge depend only on F-001. Exceptions that do **not** route through F-001 (their edges are drawn explicitly): F-037, F-068, F-069.

```mermaid
flowchart TD
    subgraph bridgeInfrastructure ["bridgeInfrastructure"]
        F001["F-001<br/>Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
        F002["F-002<br/>Native Response Envelope Normalization"]:::bridgeInfrastructure
        F003["F-003<br/>Native Event Channel (rpcEvent)"]:::bridgeInfrastructure
        F004["F-004<br/>Android RPC Executor Lanes and Shutdown"]:::bridgeInfrastructure
        F005["F-005<br/>Platform Availability Gating (UNSUPPORTED_ON_PLATFORM and web)"]:::bridgeInfrastructure
        F006["F-006<br/>Native Dependency Packaging (Gradle, CocoaPods, SwiftPM)"]:::bridgeInfrastructure
        F007["F-007<br/>Android Manifest Permissions (INTERNET, network state, AD_ID)"]:::bridgeInfrastructure
    end
    subgraph sdkCore ["sdkCore"]
        F008["F-008<br/>SDK Initialization"]:::sdkCore
        F009["F-009<br/>Session-Ready Listener and Query"]:::sdkCore
        F010["F-010<br/>SDK Start (session launch)"]:::sdkCore
        F011["F-011<br/>SDK Stop (kill switch) and Stopped State"]:::sdkCore
        F012["F-012<br/>Plugin Metadata Reporting (setPluginInfo)"]:::sdkCore
        F013["F-013<br/>Debug Logging Toggle"]:::sdkCore
        F014["F-014<br/>Android Native Log Level"]:::sdkCore
        F015["F-015<br/>Native SDK Version Retrieval"]:::sdkCore
        F016["F-016<br/>AppsFlyer UID Retrieval"]:::sdkCore
        F017["F-017<br/>Custom Host Configuration"]:::sdkCore
        F018["F-018<br/>Customer User ID (CUID)"]:::sdkCore
        F019["F-019<br/>Custom Install ID"]:::sdkCore
        F020["F-020<br/>Minimum Time Between Sessions"]:::sdkCore
        F021["F-021<br/>Android Manual Session Logging and Pause"]:::sdkCore
        F022["F-022<br/>Update vs. Fresh-Install Flag"]:::sdkCore
        F023["F-023<br/>Android App ID Override"]:::sdkCore
        F024["F-024<br/>Android Launcher-Activity Referrer Collection"]:::sdkCore
        F025["F-025<br/>Uninstall Measurement (token + iOS sandbox)"]:::sdkCore
        F068["F-068<br/>Startup Ordering Contract"]:::sdkCore
    end
    subgraph privacyAndConsent ["privacyAndConsent"]
        F026["F-026<br/>Manual GDPR/DMA Consent"]:::privacyAndConsent
        F027["F-027<br/>TCF Automatic Consent Collection"]:::privacyAndConsent
        F028["F-028<br/>User Anonymization"]:::privacyAndConsent
        F029["F-029<br/>Partner Data Sharing Filter"]:::privacyAndConsent
        F030["F-030<br/>Advertising Identifier Collection Disable"]:::privacyAndConsent
        F031["F-031<br/>Hashed User PII and Clearing"]:::privacyAndConsent
        F032["F-032<br/>Android Device Identifier Controls (Android ID, IMEI, OAID)"]:::privacyAndConsent
        F033["F-033<br/>Android Network Data and AppSet ID Opt-outs"]:::privacyAndConsent
        F064["F-064<br/>iOS SKAdNetwork Opt-out"]:::privacyAndConsent
        F065["F-065<br/>iOS Apple Search Ads / Apple Ads Attribution Opt-out"]:::privacyAndConsent
        F066["F-066<br/>iOS Device Data Collection Controls (IDFV, device name)"]:::privacyAndConsent
        F069["F-069<br/>iOS Strict Mode (CocoaPods opt-in)"]:::privacyAndConsent
    end
    subgraph eventsAndRevenue ["eventsAndRevenue"]
        F047["F-047<br/>In-App Event Logging"]:::eventsAndRevenue
        F048["F-048<br/>Ad Revenue Logging"]:::eventsAndRevenue
        F049["F-049<br/>Currency Code Setting"]:::eventsAndRevenue
        F050["F-050<br/>Additional Custom Data"]:::eventsAndRevenue
        F051["F-051<br/>Manual Location Logging"]:::eventsAndRevenue
    end
    subgraph purchaseValidation ["purchaseValidation"]
        F052["F-052<br/>In-App Purchase Validation"]:::purchaseValidation
        F053["F-053<br/>iOS Receipt Validation Sandbox Toggle"]:::purchaseValidation
    end
    subgraph deepLinking ["deepLinking"]
        F034["F-034<br/>Unified Deep Linking (UDL) Listener"]:::deepLinking
        F035["F-035<br/>Conversion Data Listener (GCD)"]:::deepLinking
        F036["F-036<br/>Manual Deep-Link Resolution (performDeepLinking)"]:::deepLinking
        F037["F-037<br/>iOS Automatic Open-URL and Universal-Link Forwarding"]:::deepLinking
        F038["F-038<br/>iOS Launch-Options Forwarding"]:::deepLinking
        F039["F-039<br/>iOS JS-Side Open-URL and User-Activity Forwarding"]:::deepLinking
        F041["F-041<br/>Deep-Link Resolution Timeout"]:::deepLinking
        F042["F-042<br/>ESP Deep-Link URL Resolution Allow-list"]:::deepLinking
        F043["F-043<br/>Deep-Link URL Parameter Appending"]:::deepLinking
        F044["F-044<br/>Push Notification Deep-Link Path"]:::deepLinking
        F045["F-045<br/>Push Notification Re-engagement Measurement"]:::deepLinking
        F046["F-046<br/>Facebook Deferred App Links"]:::deepLinking
    end
    subgraph oneLinkAndGrowth ["oneLinkAndGrowth"]
        F054["F-054<br/>App Invite OneLink ID"]:::oneLinkAndGrowth
        F055["F-055<br/>User Invite Link Generation"]:::oneLinkAndGrowth
        F056["F-056<br/>User Invite Event Logging"]:::oneLinkAndGrowth
        F057["F-057<br/>Cross-Promotion Impression and Click Tracking"]:::oneLinkAndGrowth
        F058["F-058<br/>Branded OneLink Domains"]:::oneLinkAndGrowth
    end
    subgraph platformIntegration ["platformIntegration"]
        F059["F-059<br/>Partner-Specific Data"]:::platformIntegration
        F060["F-060<br/>Out-of-Store Install Source"]:::platformIntegration
        F061["F-061<br/>Android Preinstall Attribution and Detection"]:::platformIntegration
        F062["F-062<br/>Android Attribution ID Retrieval"]:::platformIntegration
        F063["F-063<br/>iOS Current Device Language Override"]:::platformIntegration
    end

    sdkCore --> F001
    privacyAndConsent --> F001
    eventsAndRevenue --> F001
    purchaseValidation --> F001
    deepLinking --> F001
    oneLinkAndGrowth --> F001
    platformIntegration --> F001
    F001 --> F002
    F001 --> F004
    F001 --> F005
    F001 --> F006
    F009 --> F003
    F009 --> F008
    F010 --> F007
    F010 --> F008
    F010 --> F009
    F012 --> F008
    F016 --> F008
    F021 --> F008
    F024 --> F008
    F034 --> F003
    F034 --> F010
    F035 --> F003
    F035 --> F008
    F035 --> F010
    F036 --> F034
    F037 --> F008
    F055 --> F054
    F068 --> F008
    F068 --> F009
    F068 --> F010
    F068 --> F034
    F068 --> F035
    F069 --> F006
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
    classDef privacyAndConsent fill:#7950F2,color:#fff
    classDef eventsAndRevenue fill:#E64980,color:#fff
    classDef purchaseValidation fill:#F59F00,color:#fff
    classDef deepLinking fill:#12B886,color:#fff
    classDef oneLinkAndGrowth fill:#1C7ED6,color:#fff
    classDef platformIntegration fill:#FD7E14,color:#fff
```

Isolated features (no `depends_on`, nothing depends on them): F-040, F-067. Each is either a build-time/lifecycle hook outside the RPC path or plugin-owned constants — see the Phase 3.5 audit below.

---

## Section 2 — Initialization Flow

Chronological, not a `depends_on` graph. Shows what configures, registers, or gates other features at startup, in the order the QA app (`examples/qa-test-app/src/main.ts`) and `docs/API.md` require.

```mermaid
flowchart LR
    BUILD["F-006 · Native packaging<br/>F-007 · Android permissions<br/>F-069 · iOS Strict Mode"]:::bridgeInfrastructure
    LOAD["Plugin load<br/>F-001 bridge · F-003 event channel<br/>F-037 iOS URL observers · F-040 Android intents"]:::bridgeInfrastructure
    UDL["F-034 · registerDeepLinkListener<br/>(before init)"]:::deepLinking
    PRE["Pre-init options<br/>F-033 disableAppSetId · F-064 SKAN opt-out<br/>F-043 append DL params · F-013 debug"]:::privacyAndConsent
    INIT["F-008 · init()"]:::sdkCore
    META["F-012 · setPluginInfo<br/>(fire-and-forget)"]:::sdkCore
    FLUSH["iOS bridgeReady → flush<br/>buffered URLs (F-037)"]:::deepLinking
    GCD["F-035 · registerConversionListener<br/>(synchronously after init)"]:::deepLinking
    CONSENT["Consent / identity before start<br/>F-026 · F-027 · F-018"]:::privacyAndConsent
    READY["F-009 · registerSessionReadyListener<br/>→ onSessionReady"]:::sdkCore
    START["F-010 · start()"]:::sdkCore

    BUILD --> LOAD --> UDL --> PRE --> INIT
    INIT --> META
    INIT --> FLUSH
    INIT --> GCD --> CONSENT --> READY --> START
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
    classDef privacyAndConsent fill:#7950F2,color:#fff
    classDef deepLinking fill:#12B886,color:#fff
```

On iOS, apps must also forward launch options from `AppDelegate` (F-038); it is not posted by Capacitor and is therefore not in this flow.

---

## Section 3 — Dependency Table

| Feature | Depends On | Note |
|---------|------------|------|
| F-001 | F-002 | Decodes native replies through the shared success/error envelope. |
| F-001 | F-004 | Android calls are dispatched on the executor lanes. |
| F-001 | F-005 | Calls reach the transport only after `resolveRpc` resolves the platform wire name. |
| F-001 | F-006 | The native RPC handlers the bridge forwards to are supplied by the packaged dependencies. |
| F-008 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-009 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-009 | F-003 | The `onSessionReady` callback is delivered over the `rpcEvent` channel. |
| F-009 | F-008 | The native session-ready listener is meaningful only on an initialized SDK. |
| F-010 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-010 | F-007 | Android Launch requests need the merged INTERNET permission. |
| F-010 | F-008 | Native session start requires initialization. |
| F-010 | F-009 | `start()` is called from inside the session-ready callback. |
| F-011 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-012 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-012 | F-008 | Plugin metadata is sent by `init()` itself, immediately before the init RPC. |
| F-013 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-014 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-015 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-016 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-016 | F-008 | The UID exists only after initialization. |
| F-017 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-018 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-019 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-020 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-021 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-021 | F-008 | Manual session calls require an initialized SDK. |
| F-022 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-023 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-024 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-024 | F-008 | Collected after `init()` and before the first `start()`. |
| F-025 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-026 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-027 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-028 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-029 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-030 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-031 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-032 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-033 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-034 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-034 | F-003 | UDL results are delivered over the `rpcEvent` channel. |
| F-034 | F-010 | The Launch sent by `start()` triggers deep-link resolution. |
| F-035 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-035 | F-003 | Conversion callbacks are delivered over the `rpcEvent` channel. |
| F-035 | F-008 | The conversion listener is registered synchronously after `init()`. |
| F-035 | F-010 | The Launch sent by `start()` triggers conversion-data retrieval. |
| F-036 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-036 | F-034 | The resolution result is delivered through the UDL callback. |
| F-037 | F-008 | Buffered URLs are released only when `initialize` succeeds (`bridgeReady`). |
| F-038 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-039 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-041 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-042 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-043 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-044 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-045 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-046 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-047 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-048 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-049 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-050 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-051 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-052 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-053 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-054 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-055 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-055 | F-054 | Invite links are built on the configured OneLink template. |
| F-056 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-057 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-058 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-059 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-060 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-061 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-062 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-063 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-064 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-065 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-066 | F-001 | Public method(s) are RPC calls carried by the Capacitor bridge. |
| F-068 | F-008 | Ordering contract step: `init()`. |
| F-068 | F-009 | Ordering contract step: session-ready registration. |
| F-068 | F-010 | Ordering contract step: `start()` inside the callback. |
| F-068 | F-034 | Ordering contract step: UDL listener before `init()`. |
| F-068 | F-035 | Ordering contract step: conversion listener after `init()`. |
| F-069 | F-006 | Strict Mode is a CocoaPods variant of the iOS packaging. |

Optional relationships are intentionally excluded: e.g. F-053 (receipt sandbox) is an optional switch for F-052; F-044 (push DL path) and F-045 (push measurement) work independently; F-039 duplicates F-037 by design rather than depending on it.

---

## Phase 3.5 — Dependency audit

| Feature | Was isolated | Hidden dependency found | Fixed |
|---------|-------------|------------------------|-------|
| F-001 | no | — | — |
| F-002 | yes | None — pure functions in both bridges; consumed by F-001 | Declared as F-001's dependency |
| F-003 | yes | None — registered in plugin `load()` / handler constructor, independent of `executeRpc` | Listener features (F-009, F-034, F-035) now depend on it |
| F-004 | yes | None — internal to `executeRpc` | Declared as F-001's dependency |
| F-005 | yes | None — resolver logic in js-core-plugin | Declared as F-001's dependency |
| F-006 | yes | None — build time | Declared as F-001's dependency; F-069 depends on it |
| F-007 | yes | None — manifest merge, no runtime caller | F-010 depends on it (Android network access) |
| F-008 | no (depended on) | Every API goes through F-001 (`AppsFlyerSDK.call` → transport) | `depends_on: [F-001]` |
| F-037 | candidate | Not RPC-backed (calls `AppsFlyerLib` directly), but gated by `bridgeReady` from F-008 | `depends_on: [F-008]` |
| F-040 | yes | None — Capacitor lifecycle override only | Kept isolated |
| F-067 | yes | None — constants consumed by F-048 / F-052 params, not a runtime dependency | Kept isolated |
| All RPC-backed API features | yes (before audit) | Shared middleware: `AppsFlyerSDK.call` → `resolveRpc` → `CapacitorTransport` → `executeRpc` | `depends_on` includes F-001 |
