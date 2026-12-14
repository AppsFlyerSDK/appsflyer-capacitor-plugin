---
id: F-021
name: Android Manual Session Logging and Pause
type: sdkCore
platform: android
status: active
last_verified: 2026-12-14
depends_on: [F-001, F-008]
---

## Business Purpose
Lets Android apps explicitly log a session or signal that the activity paused, for integrations that manage lifecycle manually.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
App-controlled; `onPause` when the activity pauses.

---

## Call Chain
```
AppsFlyer.{logSession | onPause}(params)    [src/index.ts → AppsFlyerSDK singleton]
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
| `logSession` | `logSession` { — } | — rejects `UNSUPPORTED_ON_PLATFORM` |
| `onPause` | `onPause` { — } | — rejects `UNSUPPORTED_ON_PLATFORM` |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `logSession`, `onPause` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | No arguments. |
| **Output** | `Promise<void>`; both reject `UNSUPPORTED_ON_PLATFORM` on iOS. |

---

## Tests
No unit test in this repo covers this feature's wire mapping (it lives in js-core-plugin); native SDK behavior is not tested here.

---

## Known Limitations
- Most apps should rely on `start()` and the SDK's own lifecycle tracking; double-logging sessions is possible if combined carelessly.

---

## Dependencies
```mermaid
flowchart LR
    F021["F-021 · Android Manual Session Logging and Pause"]:::sdkCore -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    F021 -->|"requires"| F008["F-008 · SDK Initialization"]:::sdkCore
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
