---
id: F-035
name: Conversion Data Listener (GCD)
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001, F-003, F-008, F-010]
---

## Business Purpose
Delivers install conversion data (organic vs. non-organic, media source, campaign, `is_first_launch`) — the basis for deferred deep linking and attribution-aware onboarding.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Register synchronously right after `init()` (not inside `init().then`). Data arrives after the Launch sent by `start()`.

---

## Call Chain
js-core-plugin stores the two callbacks under `onConversionDataSuccess` / `onConversionDataFail` and sends `registerConversionListener {}`. The callback receives the conversion object directly (no `{data, status, type}` wrapper).

```
AppsFlyer.{registerConversionListener | unregisterConversionListener}(params)    [src/index.ts → AppsFlyerSDK singleton]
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
| `registerConversionListener` | `registerConversionListener` { — } | `registerConversionListener` { — } |
| `unregisterConversionListener` | `unregisterConversionListener` { — } | — rejects `UNSUPPORTED_ON_PLATFORM` |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `registerConversionListener`, `unregisterConversionListener` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | `registerConversionListener({ onConversionDataSuccess?, onConversionDataFail? })`; `unregisterConversionListener()` (Android only). |
| **Output** | `Promise<void>` on registration; callbacks receive `ConversionData` or the failure payload. |

---

## Tests
QA app + E2E phase 1 (`onInstallConversionData` with `is_first_launch=true`).

---

## Known Limitations
- Both native listener methods fire unconditionally — pass a no-op for the one you ignore.
- `unregisterConversionListener` rejects `UNSUPPORTED_ON_PLATFORM` on iOS (no RPC equivalent).

---

## Dependencies
```mermaid
flowchart LR
    F035["F-035 · Conversion Data Listener (GCD)"]:::deepLinking -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    F035 -->|"requires"| F003["F-003 · Native Event Channel (rpcEvent)"]:::bridgeInfrastructure
    F035 -->|"registered after"| F008["F-008 · SDK Initialization"]:::sdkCore
    F035 -->|"data produced by launch from"| F010["F-010 · SDK Start (session launch)"]:::sdkCore
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
    classDef deepLinking fill:#12B886,color:#fff
```
