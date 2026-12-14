---
id: F-007
name: Android Manifest Permissions (INTERNET, network state, AD_ID)
type: bridgeInfrastructure
platform: android
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
The library manifest merges `INTERNET`, `ACCESS_NETWORK_STATE`, and `com.google.android.gms.permission.AD_ID` into the host app so the SDK can reach AppsFlyer servers and read the Google Advertising ID on Android 13+. The same three are declared on the `@CapacitorPlugin` annotation.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Manifest merge at host-app build time.

---

## Call Chain
```
android/src/main/AndroidManifest.xml  <uses-permission …INTERNET | ACCESS_NETWORK_STATE | AD_ID/>
@CapacitorPlugin(name = "AppsFlyerPlugin", permissions = [Permission(strings = [INTERNET, ACCESS_NETWORK_STATE, AD_ID])])   [android/.../AppsFlyerPlugin.kt]
```

---

## Files
| File | Role |
|------|------|
| `android/src/main/AndroidManifest.xml` | Declares the three permissions |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | `@CapacitorPlugin` permission declaration |
| `docs/Installation.md` | "Adding AD_ID permission for Android" guidance |

---

## Input / Output
| | |
|--|--|
| **Input** | — |
| **Output** | Merged permissions in the host APK/AAB. |

---

## Tests
No automated test; exercised implicitly by Android E2E (HTTP 200 checks in `.af-e2e/test-plan.json`).

---

## Known Limitations
- Apps that must not collect GAID (e.g. kids apps) need to remove `AD_ID` with `tools:node="remove"` in their own manifest; the plugin always adds it.

---

## Dependencies
```mermaid
flowchart LR
    F007["F-007 · Android Manifest Permissions (INTERNET, network state, AD_ID)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
```
