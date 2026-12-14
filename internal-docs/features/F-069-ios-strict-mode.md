---
id: F-069
name: iOS Strict Mode (CocoaPods opt-in)
type: privacyAndConsent
platform: ios
status: active
last_verified: 2026-12-14
depends_on: [F-006]
---

## Business Purpose
Builds the iOS SDK without IDFA collection or AdSupport linkage (e.g. for kids apps) by switching the CocoaPods dependency to `AppsFlyerRPC/Strict`.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Host-app `pod install` when `$AppsFlyerStrictMode = true` is set in the app's Podfile.

---

## Call Chain
```
ios/App/Podfile: $AppsFlyerStrictMode = true
  → AppsflyerCapacitorPlugin.podspec
      → s.dependency 'AppsFlyerRPC/Strict', iosSdkVersion
      → s.pod_target_xcconfig OTHER_SWIFT_FLAGS = '-D AFSDK_NO_IDFA'
  (unset → s.dependency 'AppsFlyerRPC', iosSdkVersion)
```

---

## Files
| File | Role |
|------|------|
| `AppsflyerCapacitorPlugin.podspec` | Strict-mode branch |
| `README.md` | "Strict mode for kids apps (iOS)" |
| `docs/Installation.md` | Strict mode section |

---

## Input / Output
| | |
|--|--|
| **Input** | Podfile global `$AppsFlyerStrictMode`. |
| **Output** | Strict native dependency and `AFSDK_NO_IDFA` compile flag. |

---

## Tests
No automated test.

---

## Known Limitations
- CocoaPods only — Swift Package Manager consumers cannot enable strict mode (`Package.swift` has no strict variant).
- The plugin's own Swift sources do not reference `AFSDK_NO_IDFA`; the flag only matters if such code is added.

---

## Dependencies
```mermaid
flowchart LR
    F069["F-069 · iOS Strict Mode (CocoaPods opt-in)"]:::privacyAndConsent -->|"variant of"| F006["F-006 · Native Dependency Packaging (Gradle, CocoaPods, SwiftPM)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef privacyAndConsent fill:#7950F2,color:#fff
```
