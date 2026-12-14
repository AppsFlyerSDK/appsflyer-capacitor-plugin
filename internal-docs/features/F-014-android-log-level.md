---
id: F-014
name: Android Native Log Level
type: sdkCore
platform: android
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Sets the Android SDK's log verbosity with finer control than `enableDebug`. js-core-plugin upper-cases the public value (`androidLogLevel` transform) to match Android's enum names.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Any time; typically before `init()`.

---

## Call Chain
```
AppsFlyer.setLogLevel(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('setLogLevel', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
    → resolveRpc(method, params, transport.platform)   [js-core-plugin dist/rpc-resolver.js + dist/generated/rpc-map.js]
        platform entry null → reject AppsFlyerError('UNSUPPORTED_ON_PLATFORM')   (F-005)
      → CapacitorTransport.call(wireMethod, wireParams)  [src/capacitor-transport.ts]
        → AppsFlyerNative.executeRpc({ requestJson })   (F-001)
          → Android: AppsFlyerPlugin.executeRpc → rpcExecutor → AppsFlyerRpcHandler.execute   [android/.../AppsFlyerPlugin.kt]
        ← normalized envelope → resolved data | AppsFlyerRpcError(code, message)   (F-002)
```

Wire mapping (from `RPC_MAP`; `to ← from` means the public param is renamed on the wire):

| Public method | Android wire | iOS wire |
|---|---|---|
| `setLogLevel` | `setLogLevel` { `logLevel (androidLogLevel)` } | — rejects `UNSUPPORTED_ON_PLATFORM` |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `setLogLevel` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | `{ logLevel: 'none' | 'error' | 'warning' | 'info' | 'debug' | 'verbose' }` → wire `'NONE'…'VERBOSE'`. |
| **Output** | `Promise<void>`; rejects `UNSUPPORTED_ON_PLATFORM` on iOS. |

---

## Tests
No unit test in this repo covers this feature's wire mapping (it lives in js-core-plugin); native SDK behavior is not tested here.

---

## Known Limitations
- No iOS equivalent in `RPC_MAP`; use `enableDebug` for cross-platform logging.

---

## Dependencies
```mermaid
flowchart LR
    F014["F-014 · Android Native Log Level"]:::sdkCore -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
