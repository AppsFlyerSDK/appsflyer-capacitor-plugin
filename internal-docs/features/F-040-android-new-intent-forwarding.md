---
id: F-040
name: Android New-Intent Deep-Link Forwarding
type: deepLinking
platform: android
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Keeps `activity.intent` current when a warm-start deep link arrives through `onNewIntent`, so the native SDK resolves the new link instead of the stale launch intent.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Each `handleOnNewIntent` callback Capacitor delivers to the plugin.

---

## Call Chain
```
Capacitor Bridge → AppsFlyerPlugin.handleOnNewIntent(intent)          [android/.../AppsFlyerPlugin.kt]
  → super.handleOnNewIntent(intent)
  → intent == null ? return : activity.intent = intent
  → native SDK reads the updated activity intent on its next lifecycle pass
```

---

## Files
| File | Role |
|------|------|
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | `handleOnNewIntent` override |

---

## Input / Output
| | |
|--|--|
| **Input** | New `Intent` from the host activity. |
| **Output** | Mutated `activity.intent`; results surface via UDL (F-034). |

---

## Tests
Android E2E phase 3 (foreground deep link). No unit test.

---

## Known Limitations
- Relies on the native SDK reading `activity.intent` on resume; no explicit SDK call is made here.

---

## Dependencies
```mermaid
flowchart LR
    F040["F-040 · Android New-Intent Deep-Link Forwarding"]:::deepLinking
    classDef deepLinking fill:#12B886,color:#fff
```
