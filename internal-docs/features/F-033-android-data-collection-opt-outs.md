---
id: F-033
name: Android Network Data and AppSet ID Opt-outs
type: privacyAndConsent
platform: android
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Opts out of collecting the device's network/SIM operator name and the Google AppSet ID.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
`disableAppSetId` must run before `init()`; `setDisableNetworkData` before `start()`.

---

## Call Chain
```
AppsFlyer.{setDisableNetworkData | disableAppSetId}(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('<method>', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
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
| `setDisableNetworkData` | `setDisableNetworkData` { `isDisable` } | — rejects `UNSUPPORTED_ON_PLATFORM` |
| `disableAppSetId` | `disableAppSetId` { — } | — rejects `UNSUPPORTED_ON_PLATFORM` |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `setDisableNetworkData`, `disableAppSetId` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | `setDisableNetworkData({ isDisable })`; `disableAppSetId()` takes none. |
| **Output** | `Promise<void>`; reject `UNSUPPORTED_ON_PLATFORM` on iOS. |

---

## Tests
CapacitorReact demo calls `disableAppSetId`.

---

## Known Limitations
- Calling `disableAppSetId` after `init()` has no effect on already-collected data.

---

## Dependencies
```mermaid
flowchart LR
    F033["F-033 · Android Network Data and AppSet ID Opt-outs"]:::privacyAndConsent -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef privacyAndConsent fill:#7950F2,color:#fff
```
