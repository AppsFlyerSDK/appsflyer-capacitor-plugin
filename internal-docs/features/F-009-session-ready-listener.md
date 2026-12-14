---
id: F-009
name: Session-Ready Listener and Query
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001, F-003, F-008]
---

## Business Purpose
SDK 7 uses a manual-start model: the native SDK reports when a session can be started, and the app must call `start()` from inside that callback. This feature registers the `onSessionReady` callback, lets the app poll readiness, and unregisters the native listener. Without it apps cannot know when `start()` is safe and would either never start or start too early.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Register synchronously during startup, before `init()`'s promise settles (per `docs/API.md`). `onSessionReady` fires once per launch from native; `isSessionReady` is a one-off query.

---

## Call Chain
`registerSessionReadyListener` first calls `ensureEventsSubscribed()` (F-003) and stores `onReady` under `AF_EVENT.SESSION_READY = 'onSessionReady'` in `ListenerRegistry`, then sends the RPC with empty params.

```
AppsFlyer.{registerSessionReadyListener | isSessionReady | unregisterSessionReadyListener}(params)    [src/index.ts → AppsFlyerSDK singleton]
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
| `registerSessionReadyListener` | `registerSessionReadyListener` { — } | `registerSessionReadyListener` { — } |
| `isSessionReady` | `isSessionReady` { — } | `isSessionReady` { — } |
| `unregisterSessionReadyListener` | `unregisterSessionReadyListener` { — } | `unregisterSessionReadyListener` { — } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `registerSessionReadyListener`, `isSessionReady`, `unregisterSessionReadyListener` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | `registerSessionReadyListener(callback: () => void)`; the other two take no arguments. |
| **Output** | `register…` / `unregister…` resolve `Promise<void>` when the native registration RPC completes; `isSessionReady()` resolves `Promise<boolean>`. The callback is invoked with no arguments. |

---

## Tests
QA app and E2E phase 1 drive `start()` from this callback. No unit test covers the listener path in this repo.

---

## Known Limitations
- `unregisterSessionReadyListener` removes the native listener but js-core-plugin does not clear the JS callback from `ListenerRegistry`.
- Registering twice replaces the earlier JS callback (single slot per event name).

---

## Dependencies
```mermaid
flowchart LR
    F009["F-009 · Session-Ready Listener and Query"]:::sdkCore -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    F009 -->|"requires"| F003["F-003 · Native Event Channel (rpcEvent)"]:::bridgeInfrastructure
    F009 -->|"requires"| F008["F-008 · SDK Initialization"]:::sdkCore
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
