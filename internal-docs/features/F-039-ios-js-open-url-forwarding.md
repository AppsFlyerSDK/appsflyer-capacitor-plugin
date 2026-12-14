---
id: F-039
name: iOS JS-Side Open-URL and User-Activity Forwarding
type: deepLinking
platform: ios
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Escape hatch for apps that cannot rely on F-037 (e.g. custom URL plumbing): forwards an open-URL event or universal-link activity to the SDK from JavaScript over RPC.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
App-controlled, when the app receives a URL through its own plumbing.

---

## Call Chain
```
AppsFlyer.{handleOpenURL | handleOpenUrl | continueUserActivity}(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('<method>', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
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
| `handleOpenURL` | — rejects `UNSUPPORTED_ON_PLATFORM` | `handleOpenURL` { `url`, `options` } |
| `handleOpenUrl` | — rejects `UNSUPPORTED_ON_PLATFORM` | `handleOpenUrl` { `url`, `options` } |
| `continueUserActivity` | — rejects `UNSUPPORTED_ON_PLATFORM` | `continueUserActivity` { `url`, `activityType` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `handleOpenURL`, `handleOpenUrl`, `continueUserActivity` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | `handleOpenURL` / `handleOpenUrl`: `{ url, options? }`; `continueUserActivity`: `{ url, activityType? }`. |
| **Output** | `Promise<void>`; reject `UNSUPPORTED_ON_PLATFORM` on Android. |

---

## Tests
No unit test in this repo covers this feature's wire mapping (it lives in js-core-plugin); native SDK behavior is not tested here.

---

## Known Limitations
- Using both this and the automatic forwarding (F-037) for the same URL can double-report it.
- `handleOpenURL` and `handleOpenUrl` are two case-variant methods kept for parity with the native RPC surface.

---

## Dependencies
```mermaid
flowchart LR
    F039["F-039 · iOS JS-Side Open-URL and User-Activity Forwarding"]:::deepLinking -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef deepLinking fill:#12B886,color:#fff
```
