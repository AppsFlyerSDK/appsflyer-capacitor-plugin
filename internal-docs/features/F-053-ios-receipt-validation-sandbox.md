---
id: F-053
name: iOS Receipt Validation Sandbox Toggle
type: purchaseValidation
platform: ios
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Validates iOS purchases against Apple's sandbox environment during testing.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Before calling `validateAndLogInAppPurchase` in sandbox builds.

---

## Call Chain
```
AppsFlyer.setUseReceiptValidationSandbox(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('setUseReceiptValidationSandbox', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
    → resolveRpc(method, params, transport.platform)   [js-core-plugin dist/rpc-resolver.js + dist/generated/rpc-map.js]
        platform entry null → reject AppsFlyerError('UNSUPPORTED_ON_PLATFORM')   (F-005)
      → CapacitorTransport.call(wireMethod, wireParams)  [src/capacitor-transport.ts]
        → AppsFlyerNative.executeRpc({ requestJson })   (F-001)
          → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson   [ios/Plugin/AppsFlyerPlugin.swift]
        ← normalized envelope → resolved data | AppsFlyerRpcError(code, message)   (F-002)
```

Wire mapping (from `RPC_MAP`; `to ← from` means the public param is renamed on the wire):

| Public method | Android wire | iOS wire |
|---|---|---|
| `setUseReceiptValidationSandbox` | — rejects `UNSUPPORTED_ON_PLATFORM` | `setUseReceiptValidationSandbox` { `sandbox` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `setUseReceiptValidationSandbox` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | `{ sandbox: boolean }`. |
| **Output** | `Promise<void>`; rejects `UNSUPPORTED_ON_PLATFORM` on Android. |

---

## Tests
No unit test in this repo covers this feature's wire mapping (it lives in js-core-plugin); native SDK behavior is not tested here.

---

## Known Limitations
- Leaving it enabled in production causes validation failures.

---

## Dependencies
```mermaid
flowchart LR
    F053["F-053 · iOS Receipt Validation Sandbox Toggle"]:::purchaseValidation -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef purchaseValidation fill:#F59F00,color:#fff
```
