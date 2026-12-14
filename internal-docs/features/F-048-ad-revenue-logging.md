---
id: F-048
name: Ad Revenue Logging
type: eventsAndRevenue
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Reports impression-level ad revenue from mediation networks for LTV and ROAS. Uses the plugin-owned `MediationNetwork` enum (`src/constants.ts`).

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Per ad impression revenue callback.

---

## Call Chain
`MediationNetwork` values are snake_case (e.g. `applovin_max`). They do not match `RPC_MAP`'s camelCase `valueMap` keys, so the transforms apply: Android `androidMediationNetwork` is identity; iOS `iosMediationNetwork` rewrites `custom_mediation` → `custom` and `direct_monetization_network` → `directmonetization`.

```
AppsFlyer.logAdRevenue(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('logAdRevenue', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
    → resolveRpc(method, params, transport.platform)   [js-core-plugin dist/rpc-resolver.js + dist/generated/rpc-map.js]
        platform entry null → reject AppsFlyerError('UNSUPPORTED_ON_PLATFORM')   (F-005)
      → CapacitorTransport.call(wireMethod, wireParams)  [src/capacitor-transport.ts]
        → AppsFlyerNative.executeRpc({ requestJson })   (F-001)
          → Android: AppsFlyerPlugin.executeRpc → rpcExecutor → AppsFlyerRpcHandler.execute   [android/.../AppsFlyerPlugin.kt]
          → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson   [ios/Plugin/AppsFlyerPlugin.swift]
        ← normalized envelope → resolved data | AppsFlyerRpcError(code, message)   (F-002)
```

Wire mapping (from `RPC_MAP`; `to ← from` means the public param is renamed on the wire):

| Public method | Android wire | iOS wire |
|---|---|---|
| `logAdRevenue` | `logAdRevenue` { `monetizationNetwork`, `mediationNetwork (androidMediationNetwork)`, `currencyIso4217Code`, `revenue`, `additionalParameters` } | `logAdRevenue` { `monetizationNetwork`, `mediationNetwork (iosMediationNetwork)`, `currencyIso4217Code`, `revenue`, `additionalParameters` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `logAdRevenue` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |
| `src/constants.ts` | `MediationNetwork` enum (14 values) |

---

## Input / Output
| | |
|--|--|
| **Input** | `{ monetizationNetwork, mediationNetwork: MediationNetwork, currencyIso4217Code, revenue: number, additionalParameters? }`. |
| **Output** | `Promise<void>`. |

---

## Tests
CapacitorReact demo. No automated test of enum mapping.

---

## Known Limitations
- `RPC_MAP`'s `valueMap` also knows `googleAdManager` and `cloudX`, which `MediationNetwork` does not expose.

---

## Dependencies
```mermaid
flowchart LR
    F048["F-048 · Ad Revenue Logging"]:::eventsAndRevenue -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef eventsAndRevenue fill:#E64980,color:#fff
```
