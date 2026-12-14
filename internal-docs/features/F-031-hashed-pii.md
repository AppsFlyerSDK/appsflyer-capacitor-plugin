---
id: F-031
name: Hashed User PII and Clearing
type: privacyAndConsent
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Supplies user email, phone, first/last name, and Facebook login ID, hashed by the native SDK before transmission, for advanced matching; `clearUserPii` wipes all of them (e.g. on logout).

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Any time after `init()`; clear on logout.

---

## Call Chain
```
AppsFlyer.{setUserEmail | setUserPhone | setUserFirstName | setUserLastName | setUserFbLoginId | clearUserPii}(params)    [src/index.ts → AppsFlyerSDK singleton]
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
| `setUserEmail` | `setUserEmail` { `email` } | `setUserEmail` { `email` } |
| `setUserPhone` | `setUserPhone` { `countryCode`, `phoneNumber` } | `setUserPhone` { `countryCode`, `phoneNumber` } |
| `setUserFirstName` | `setUserFirstName` { `firstName` } | `setUserFirstName` { `firstName` } |
| `setUserLastName` | `setUserLastName` { `lastName` } | `setUserLastName` { `lastName` } |
| `setUserFbLoginId` | `setUserFbLoginId` { `fbLoginId` } | `setUserFbLoginId` { `fbLoginId` } |
| `clearUserPii` | `clearUserPii` { — } | `clearUserPii` { — } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `setUserEmail`, `setUserPhone`, `setUserFirstName`, `setUserLastName`, `setUserFbLoginId`, `clearUserPii` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | `setUserEmail({ email })`, `setUserPhone({ countryCode, phoneNumber })`, `setUserFirstName({ firstName })`, `setUserLastName({ lastName })`, `setUserFbLoginId({ fbLoginId: string | number })`; `clearUserPii()` takes none. |
| **Output** | `Promise<void>`. |

---

## Tests
No unit test in this repo covers this feature's wire mapping (it lives in js-core-plugin); native SDK behavior is not tested here.

---

## Known Limitations
- `fbLoginId` values near 2^53 must be passed as strings or JS loses precision before hashing.
- 6.x multi-email `setUserEmails` and crypt-type option have no replacement.

---

## Dependencies
```mermaid
flowchart LR
    F031["F-031 · Hashed User PII and Clearing"]:::privacyAndConsent -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef privacyAndConsent fill:#7950F2,color:#fff
```
