---
id: F-052
name: In-App Purchase Validation
type: purchaseValidation
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Asks Apple/Google (via AppsFlyer) to validate a purchase and logs it as a validated revenue event, preventing fraudulent revenue. One method replaces 6.x's three variants; the `purchase` object shape is per platform.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
After a successful store purchase.

---

## Call Chain
Android sends a flat `{ purchaseType, purchaseToken, productId, additionalParameters }` (runs on `awaitResponseExecutor`, F-004); iOS sends nested `{ product: { productId }, transaction: { transactionId, purchaseType }, additionalParameters }`.

```
AppsFlyer.validateAndLogInAppPurchase(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('validateAndLogInAppPurchase', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
    → resolveRpc(method, params, transport.platform)   [js-core-plugin dist/rpc-resolver.js + dist/generated/rpc-map.js]
        platform entry null → reject AppsFlyerError('UNSUPPORTED_ON_PLATFORM')   (F-005)
      → CapacitorTransport.call(wireMethod, wireParams)  [src/capacitor-transport.ts]
        → AppsFlyerNative.executeRpc({ requestJson })   (F-001)
          → Android: AppsFlyerPlugin.executeRpc → awaitResponseExecutor → AppsFlyerRpcHandler.execute   [android/.../AppsFlyerPlugin.kt]
          → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson   [ios/Plugin/AppsFlyerPlugin.swift]
        ← normalized envelope → resolved data | AppsFlyerRpcError(code, message)   (F-002)
```

Wire mapping (from `RPC_MAP`; `to ← from` means the public param is renamed on the wire):

| Public method | Android wire | iOS wire |
|---|---|---|
| `validateAndLogInAppPurchase` | `validateAndLogInAppPurchase` { `purchaseType ← purchase.purchaseType (androidPurchaseType)`, `purchaseToken ← purchase.purchaseToken`, `productId ← purchase.productId`, `additionalParameters` } · `awaitResponseExecutor` | `validateAndLogInAppPurchase` { `product/productId ← purchase.productId`, `transaction/transactionId ← purchase.transactionId`, `transaction/purchaseType ← purchase.purchaseType (iosPurchaseType)`, `additionalParameters` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `validateAndLogInAppPurchase` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |
| `src/constants.ts` | `AFPurchaseType` enum (`one_time_purchase`, `subscription`) |
| `docs/InAppEvents.md` | Purchase validation section |

---

## Input / Output
| | |
|--|--|
| **Input** | `{ purchase: { purchaseType, productId, purchaseToken } (Android) | { purchaseType, productId, transactionId } (iOS), additionalParameters? }`. |
| **Output** | `Promise<Record<string, unknown>>` with the native validation result. A 401/500 logged via `console.warn` means the app is not registered for validation server-side. |

---

## Tests
CapacitorReact demo. No automated test of the per-platform mapping.

---

## Known Limitations
- **Unverified on device — possible iOS mismatch:** `AFPurchaseType.oneTimePurchase` is `'one_time_purchase'`, while js-core-plugin's `iosPurchaseType` transform is an identity whose comment says the iOS wire expects `'oneTimePurchase' | 'subscription'`. The enum value would reach iOS unchanged. Needs confirmation against `AppsFlyerRPC`.
- Apps must branch on `Capacitor.getPlatform()` to build the right `purchase` shape; TypeScript types it as `unknown`.

---

## Dependencies
```mermaid
flowchart LR
    F052["F-052 · In-App Purchase Validation"]:::purchaseValidation -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef purchaseValidation fill:#F59F00,color:#fff
```
