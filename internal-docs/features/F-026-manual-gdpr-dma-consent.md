---
id: F-026
name: Manual GDPR/DMA Consent
type: privacyAndConsent
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Provides GDPR/DMA consent directly when the app does not use a TCF-compatible CMP. Required for EU DMA compliance; without it, EU traffic may be processed without recorded consent.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Before `start()` on every launch (consent must accompany the first request).

---

## Call Chain
```
AppsFlyer.setConsentData(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('setConsentData', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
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
| `setConsentData` | `setConsentData` { `isUserSubjectToGDPR`, `hasConsentForDataUsage`, `hasConsentForAdsPersonalization`, `hasConsentForAdStorage` } | `setConsentData` { `isUserSubjectToGDPR`, `hasConsentForDataUsage`, `hasConsentForAdsPersonalization`, `hasConsentForAdStorage` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `setConsentData` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |
| `docs/DMA.md` | CMP vs. manual consent guidance |

---

## Input / Output
| | |
|--|--|
| **Input** | `{ isUserSubjectToGDPR: boolean (required), hasConsentForDataUsage?, hasConsentForAdsPersonalization?, hasConsentForAdStorage? }`. |
| **Output** | `Promise<void>`. |

---

## Tests
CapacitorReact demo. No automated test.

---

## Known Limitations
- 6.x `AppsFlyerConsent` class and `setConsentDataV2` are gone; 7.x `setConsentData` takes the flat V2 shape (`MIGRATION.md`).

---

## Dependencies
```mermaid
flowchart LR
    F026["F-026 · Manual GDPR/DMA Consent"]:::privacyAndConsent -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef privacyAndConsent fill:#7950F2,color:#fff
```
