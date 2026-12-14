---
id: F-037
name: iOS Automatic Open-URL and Universal-Link Forwarding
type: deepLinking
platform: ios
status: active
last_verified: 2026-12-14
depends_on: [F-008]
---

## Business Purpose
Capacitor apps get URL-scheme and universal-link deep links into the AppsFlyer SDK without editing `AppDelegate`: the plugin observes Capacitor's `capacitorOpenURL` / `capacitorOpenUniversalLink` notifications and forwards them through `AppsFlyerAttribution`, which buffers them until the RPC bridge is ready so cold-start links are not lost.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Whenever Capacitor posts an open-URL or universal-link notification (cold or warm start, including UIScene apps on Capacitor ≥ 8.5).

---

## Call Chain
```
AppsFlyerPlugin.load()                                                  [ios/Plugin/AppsFlyerPlugin.swift]
  → NotificationCenter observers: .capacitorOpenURL → handleUrlOpened, .capacitorOpenUniversalLink → handleUniversalLink
handleUrlOpened(notification) → object["url"], object["options"]
  → AppsFlyerAttribution.shared.handleOpen(url, options:)               [ios/Plugin/AppsFlyerAttribution.swift]
handleUniversalLink(notification) → NSUserActivity(BrowsingWeb, webpageURL: url)
  → AppsFlyerAttribution.shared.continueUserActivity(userActivity)
AppsFlyerAttribution (lock-guarded):
  bridgeReady == false → store pendingUrl+options / pendingUserActivity (last one wins)
  bridgeReady == true  → AppsFlyerLib.shared().handleOpen(url, options:) / .continue(userActivity, restorationHandler:)
  bridgeReady set true (successful `initialize`, F-008) → flushPending(): url+options first, then userActivity
```

---

## Files
| File | Role |
|------|------|
| `ios/Plugin/AppsFlyerPlugin.swift` | Notification observers and payload unpacking |
| `ios/Plugin/AppsFlyerAttribution.swift` | Singleton facade, `NSLock`-guarded buffers, `flushPending` |
| `docs/AdvancedAPI.md` | Explains that URL forwarding is auto-wired; only launch options need AppDelegate code |

---

## Input / Output
| | |
|--|--|
| **Input** | Capacitor notification objects (`url`, `options`). |
| **Output** | Direct calls into `AppsFlyerLib` (not via RPC); results surface through UDL (F-034). |

---

## Tests
`AppsFlyerAttributionTests.swift` — open-URL buffered until ready; flush drains both buffered URL and user activity. iOS E2E phases 2–3 replay deep links via the QA app's `AppDelegate` `-deepLinkURL` launch arg.

---

## Known Limitations
- Only one pending URL and one pending user activity are kept; earlier ones are overwritten before the bridge is ready.
- Calls `AppsFlyerLib` directly, bypassing the RPC layer — the one place the plugin talks to the native SDK outside `executeRpc`.
- If `init()` never succeeds, buffered links are never delivered.

---

## Dependencies
```mermaid
flowchart LR
    F037["F-037 · iOS Automatic Open-URL and Universal-Link Forwarding"]:::deepLinking -->|"buffer released by"| F008["F-008 · SDK Initialization"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
    classDef deepLinking fill:#12B886,color:#fff
```
