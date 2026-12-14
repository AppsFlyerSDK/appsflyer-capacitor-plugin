---
id: F-006
name: Native Dependency Packaging (Gradle, CocoaPods, SwiftPM)
type: bridgeInfrastructure
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Pins and wires the native AppsFlyer SDKs and RPC layers the bridge forwards to, using `package.json` as the single version source: Android reads `androidSdkVersion` / `androidPluginBridgeVersion` / `version` / `buildNumber`; the podspec reads `iosSdkVersion`; `Package.swift` pins `AppsFlyerRPC` 7.0.41 and `AppsFlyerFramework-Static` 7.0.4 explicitly. Without it the native RPC handlers do not exist in the host app.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Host-app build time (`npx cap sync`, Gradle sync, `pod install`, or SwiftPM resolution).

---

## Call Chain
```
package.json { version, iosSdkVersion, androidSdkVersion, androidPluginBridgeVersion, buildNumber }
  → Android: android/build.gradle getPackageJson() (APPSFLYER_PACKAGE_JSON_PATH | relative paths | node_modules walk)
      → platform("com.appsflyer:af-android-sdk-bom:$af_sdk_version") + af-android-sdk
      → "com.appsflyer:af-android-plugin-bridge:$af_plugin_bridge_version" + installreferrer:2.2
      → BuildConfig VERSION_CODE / VERSION_NAME from buildNumber / version
  → iOS CocoaPods: AppsflyerCapacitorPlugin.podspec → s.dependency 'AppsFlyerRPC', iosSdkVersion  (Strict variant: F-069)
  → iOS SwiftPM: Package.swift → appsflyer-apple-rpc exact 7.0.41 + AppsFlyerFramework-Static exact 7.0.4 + capacitor-swift-pm from 8.0.0
```

---

## Files
| File | Role |
|------|------|
| `android/build.gradle` | Locates `package.json`, BOM + plugin-bridge + install-referrer dependencies, JDK 21 / compileSdk 36 / minSdk 24 |
| `AppsflyerCapacitorPlugin.podspec` | CocoaPods spec; iOS 15; `AppsFlyerRPC` (or `AppsFlyerRPC/Strict`) at `iosSdkVersion` |
| `Package.swift` | SwiftPM target `AppsFlyerPlugin` over `ios/Plugin`; explicit Framework pin |
| `ios/Podfile` | Development pod for the plugin's own Xcode project/tests |
| `.github/workflows/scripts/checkPackageSwiftPins.sh` | CI check that SwiftPM pins are compatible |
| `.github/workflows/scripts/updatePlugin.sh` | RC-PREP orchestrator that bumps all version surfaces |

---

## Input / Output
| | |
|--|--|
| **Input** | Version fields in `package.json`. |
| **Output** | Resolved native dependencies in the host app; Android `BuildConfig` version fields. |

---

## Tests
`lint-test-build.yml` builds the QA app for Android and iOS and runs `checkPackageSwiftPins.sh`. No unit tests.

---

## Known Limitations
- SwiftPM cannot inherit the Framework pin from the RPC package, so `Package.swift` must be bumped in lockstep with every `AppsFlyerRPC` release (comment in `Package.swift`).
- If Gradle cannot locate `package.json`, `af_sdk_version` is null and the build fails late with an unresolved dependency; set `APPSFLYER_PACKAGE_JSON_PATH` for unusual layouts.
- The `.cursor` rule lists `APPSFLYER_PLUGIN_VERSION` in `AppsFlyerPlugin.swift` as a version surface; that constant no longer exists (plugin version now flows from `src/version.ts` via F-012).

---

## Dependencies
```mermaid
flowchart LR
    F006["F-006 · Native Dependency Packaging (Gradle, CocoaPods, SwiftPM)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
```
