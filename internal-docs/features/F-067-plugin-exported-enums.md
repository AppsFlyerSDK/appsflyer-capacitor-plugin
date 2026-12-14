---
id: F-067
name: Plugin-Owned Enums (AFPurchaseType, MediationNetwork)
type: bridgeInfrastructure
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
js-core-plugin does not export enums for purchase types or mediation networks, so the plugin ships its own in `src/constants.ts` and re-exports them from the package entry point. They are the only hand-written public exports in the repo.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Imported by apps building `validateAndLogInAppPurchase` (F-052) and `logAdRevenue` (F-048) params.

---

## Call Chain
```
src/constants.ts  export enum AFPurchaseType { oneTimePurchase = 'one_time_purchase', subscription = 'subscription' }
                  export enum MediationNetwork { IRONSOURCE = 'ironsource', … DIRECT_MONETIZATION_NETWORK = 'direct_monetization_network' }
src/index.ts      export * from './constants'
App → AppsFlyer.logAdRevenue({ mediationNetwork: MediationNetwork.X }) / validateAndLogInAppPurchase({ purchase: { purchaseType: AFPurchaseType.X } })
  → js-core-plugin resolveRpc applies per-platform transforms (see F-048, F-052)
```

---

## Files
| File | Role |
|------|------|
| `src/constants.ts` | Enum definitions |
| `src/index.ts` | Re-export |

---

## Input / Output
| | |
|--|--|
| **Input** | — |
| **Output** | String enum values passed through the RPC params. |

---

## Tests
No direct test; `public-types.smoke.ts` does not cover these enums.

---

## Known Limitations
- Values are snake_case while js-core-plugin's public/iOS purchase-type vocabulary is camelCase — see the iOS purchase-type note in F-052.
- New networks added to js-core-plugin's `valueMap` (`googleAdManager`, `cloudX`) need a manual enum update here.

---

## Dependencies
```mermaid
flowchart LR
    F067["F-067 · Plugin-Owned Enums (AFPurchaseType, MediationNetwork)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
```
