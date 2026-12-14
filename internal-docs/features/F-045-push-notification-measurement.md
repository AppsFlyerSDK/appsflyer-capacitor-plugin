---
id: F-045
name: Push Notification Re-engagement Measurement
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Attributes push-notification opens to re-engagement campaigns. The platforms take different shapes: Android `sendPushNotificationData({ campaign, pid, … })`, iOS `handlePushNotification({ pushPayload })` with the raw payload.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
When the user opens a push notification, while the activity/app is alive.

---

## Call Chain
```
AppsFlyer.{sendPushNotificationData | handlePushNotification}(params)    [src/index.ts → AppsFlyerSDK singleton]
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
| `sendPushNotificationData` | `sendPushNotificationData` { `campaign`, `pid`, `isRetargeting`, `additionalParameters` } | — rejects `UNSUPPORTED_ON_PLATFORM` |
| `handlePushNotification` | — rejects `UNSUPPORTED_ON_PLATFORM` | `handlePushNotification` { `pushPayload` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `sendPushNotificationData`, `handlePushNotification` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | Android: `{ campaign, pid, isRetargeting?, additionalParameters? }`; iOS: `{ pushPayload: object }`. |
| **Output** | `Promise<void>`; each rejects `UNSUPPORTED_ON_PLATFORM` on the other platform. |

---

## Tests
CapacitorReact demo calls `sendPushNotificationData`.

---

## Known Limitations
- No single cross-platform call — apps must branch on `Capacitor.getPlatform()`.

---

## Dependencies
```mermaid
flowchart LR
    F045["F-045 · Push Notification Re-engagement Measurement"]:::deepLinking -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef deepLinking fill:#12B886,color:#fff
```
