---
id: F-057
name: Cross-Promotion Impression and Click Tracking
type: oneLinkAndGrowth
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Attributes cross-promotion impressions and clicks between the advertiser's own apps; `logAndOpenStore` also opens the store page.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
When a cross-promo creative is shown / tapped.

---

## Call Chain
```
AppsFlyer.{logCrossPromoteImpression | logAndOpenStore}(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('<method>', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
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
| `logCrossPromoteImpression` | `logCrossPromoteImpression` { `appId`, `campaign`, `userParams` } | `logCrossPromoteImpression` { `appId`, `campaign`, `userParams` } |
| `logAndOpenStore` | `logAndOpenStore` { `promotedAppId`, `campaign`, `userParams` } | `logAndOpenStore` { `promotedAppId`, `campaign`, `userParams` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `logCrossPromoteImpression`, `logAndOpenStore` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | `logCrossPromoteImpression({ appId, campaign?, userParams? })`; `logAndOpenStore({ promotedAppId, campaign?, userParams? })`. |
| **Output** | `Promise<void>`. |

---

## Tests
No unit test in this repo covers this feature's wire mapping (it lives in js-core-plugin); native SDK behavior is not tested here.

---

## Known Limitations
- The promoted-app field is `appId` in one method and `promotedAppId` in the other — a historical API inconsistency.

---

## Dependencies
```mermaid
flowchart LR
    F057["F-057 · Cross-Promotion Impression and Click Tracking"]:::oneLinkAndGrowth -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef oneLinkAndGrowth fill:#1C7ED6,color:#fff
```
