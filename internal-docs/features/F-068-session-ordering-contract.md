---
id: F-068
name: Startup Ordering Contract
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-008, F-009, F-010, F-034, F-035]
---

## Business Purpose
Documents and enforces (by convention, not code) the SDK 7 startup sequence that every integration must follow: `registerDeepLinkListener` → pre-init opt-outs → `init()` → `registerConversionListener` (synchronously) → `registerSessionReadyListener` → `start()` inside the callback. Violations lose deep links or conversion data without any error.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Every cold start.

---

## Call Chain
```
AppsFlyer.registerDeepLinkListener({ onDeepLinking })        F-034  (before init — Android drops earlier results)
AppsFlyer.disableAppSetId() / setDisableSKAdNetwork(...) / appendParametersToDeepLinkingURL(...)   (pre-init options)
await AppsFlyer.init({ devKey, appId })                       F-008  (+ setPluginInfo, F-012; iOS bridgeReady, F-037)
AppsFlyer.registerConversionListener({ … })                   F-035  (synchronously, not in init().then)
AppsFlyer.registerSessionReadyListener(() => AppsFlyer.start())   F-009 → F-010
  (consent / ATT collected before start(): F-026, F-027)
```

---

## Files
| File | Role |
|------|------|
| `docs/API.md` | "Session-ready ordering" and "Listeners" sections |
| `MIGRATION.md` | `initSDK` → `init` + explicit startup, three ordering rules |
| `examples/qa-test-app/src/main.ts` | Reference implementation used by E2E |

---

## Input / Output
| | |
|--|--|
| **Input** | — |
| **Output** | — |

---

## Tests
QA app + E2E phase 1 follow this order on both platforms.

---

## Known Limitations
- Nothing in js-core-plugin or the bridge detects an out-of-order call; failures are silent data loss.

---

## Dependencies
```mermaid
flowchart LR
    F068["F-068 · Startup Ordering Contract"]:::sdkCore -->|"requires"| F008["F-008 · SDK Initialization"]:::sdkCore
    F068 -->|"requires"| F009["F-009 · Session-Ready Listener and Query"]:::sdkCore
    F068 -->|"requires"| F010["F-010 · SDK Start (session launch)"]:::sdkCore
    F068 -->|"requires"| F034["F-034 · Unified Deep Linking (UDL) Listener"]:::deepLinking
    F068 -->|"requires"| F035["F-035 · Conversion Data Listener (GCD)"]:::deepLinking
    classDef sdkCore fill:#4C6EF5,color:#fff
    classDef deepLinking fill:#12B886,color:#fff
```
