---
id: F-032
name: Android Device Identifier Controls (Android ID, IMEI, OAID)
type: privacyAndConsent
platform: android
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Controls whether the SDK collects Android ID itself, and lets apps that already collect Android ID, IMEI, or OAID report them (OAID matters on non-GMS devices). The three manual setters were added in 7.0.2-v2 with js-core-plugin 7.1.0.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Before `start()` so the values reach the first Launch.

---

## Call Chain
```
AppsFlyer.{setCollectAndroidID | setAndroidIdData | setImeiData | setOaidData}(params)    [src/index.ts → AppsFlyerSDK singleton]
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
| `setCollectAndroidID` | `setCollectAndroidID` { `isCollect` } | — rejects `UNSUPPORTED_ON_PLATFORM` |
| `setAndroidIdData` | `setAndroidIdData` { `androidId` } | — rejects `UNSUPPORTED_ON_PLATFORM` |
| `setImeiData` | `setImeiData` { `imei` } | — rejects `UNSUPPORTED_ON_PLATFORM` |
| `setOaidData` | `setOaidData` { `oaid` } | — rejects `UNSUPPORTED_ON_PLATFORM` |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `setCollectAndroidID`, `setAndroidIdData`, `setImeiData`, `setOaidData` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | `setCollectAndroidID({ isCollect })`, `setAndroidIdData({ androidId })`, `setImeiData({ imei })`, `setOaidData({ oaid })`. |
| **Output** | `Promise<void>`; all reject `UNSUPPORTED_ON_PLATFORM` on iOS without a native call. |

---

## Tests
`src/__tests__/android-device-id-setters.test.ts` — real `AppsFlyerSDK` + `CapacitorTransport`: exact wire `{ method, params }`, failure envelope → `AppsFlyerRpcError`, malformed response, iOS `UNSUPPORTED_ON_PLATFORM`, web pass-through. CapacitorReact demo calls the three setters.

---

## Known Limitations
- Collecting these identifiers is restricted by Google Play policy and privacy law; `docs/API.md` carries the compliance warnings. Never log the raw values.

---

## Dependencies
```mermaid
flowchart LR
    F032["F-032 · Android Device Identifier Controls (Android ID, IMEI, OAID)"]:::privacyAndConsent -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef privacyAndConsent fill:#7950F2,color:#fff
```
