---
id: F-010
name: SDK Start (session launch)
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001, F-007, F-008, F-009]
---

## Business Purpose
Records the install or session (the Launch request). Conversion data and deep-link resolution are produced as a consequence of this request, so nothing is measured until it is called.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
From inside the `registerSessionReadyListener` callback on every launch, after collecting any consent/ATT state. Native never auto-starts.

---

## Call Chain
On Android, `start` is in `AWAIT_RESPONSE_METHODS`, so it runs on `awaitResponseExecutor` (F-004).

```
AppsFlyer.start(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('start', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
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
| `start` | `start` { `awaitResponse` } · `awaitResponseExecutor` | `start` { `awaitResponse` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `start` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | Optional `{ awaitResponse?: boolean }` (`params` may be omitted). |
| **Output** | `Promise<void>`. By default resolves once native accepts the call; with `awaitResponse: true` it waits for the native SDK's completion handler. |

---

## Tests
QA app + E2E phase 1 (`[AF_QA][start] result: SUCCESS`, ≥3 HTTP 200s). No unit test.

---

## Known Limitations
- Calling `start()` before session-ready does not throw but skips the ready-state guarantees (`docs/API.md`).
- ATT (`waitForATTUserAuthorization`) has no plugin-side replacement in 7.x — the app must request ATT itself before calling `start()`.

---

## Dependencies
```mermaid
flowchart LR
    F010["F-010 · SDK Start (session launch)"]:::sdkCore -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    F010 -->|"network access (Android)"| F007["F-007 · Android Manifest Permissions (INTERNET, network state, AD_ID)"]:::bridgeInfrastructure
    F010 -->|"requires"| F008["F-008 · SDK Initialization"]:::sdkCore
    F010 -->|"called from"| F009["F-009 · Session-Ready Listener and Query"]:::sdkCore
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
