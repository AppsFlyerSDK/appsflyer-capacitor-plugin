---
id: F-047
name: In-App Event Logging
type: eventsAndRevenue
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Records in-app events (purchases, registrations, content views) with optional values — the core of post-install measurement and ROI reporting.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Any time after `start()`.

---

## Call Chain
On Android, `logEvent` runs on `awaitResponseExecutor` (F-004).

```
AppsFlyer.logEvent(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('logEvent', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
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
| `logEvent` | `logEvent` { `eventName`, `eventValues`, `awaitResponse` } · `awaitResponseExecutor` | `logEvent` { `eventName`, `eventValues`, `awaitResponse` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `logEvent` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |
| `docs/InAppEvents.md` | Usage guide |

---

## Input / Output
| | |
|--|--|
| **Input** | `{ eventName: string, eventValues?: object, awaitResponse?: boolean }` (6.x used `eventValue`). |
| **Output** | `Promise<void>`; resolves when queued unless `awaitResponse: true`. |

---

## Tests
QA app + E2E phases 1 and 4 (custom event with parameters).

---

## Known Limitations
- Event names over 45 characters or invalid value types are handled natively; the plugin does not validate.

---

## Dependencies
```mermaid
flowchart LR
    F047["F-047 · In-App Event Logging"]:::eventsAndRevenue -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef eventsAndRevenue fill:#E64980,color:#fff
```
