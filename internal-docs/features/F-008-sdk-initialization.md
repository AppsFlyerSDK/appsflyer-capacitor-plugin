---
id: F-008
name: SDK Initialization
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Configures the native AppsFlyer SDK 7 instance with the dev key and, on iOS, the Apple App ID. It must precede every other call except `registerDeepLinkListener` and pre-init opt-outs. On iOS a successful `initialize` also flips `AppsFlyerAttribution.bridgeReady`, releasing any buffered open-URL / universal-link forwards (F-037). Initialization does not start a session.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Once during app startup, after `registerDeepLinkListener` (F-034) and pre-init configuration, and before `registerConversionListener` / `start()`.

---

## Call Chain
Before the `init` RPC, `AppsFlyerSDK.init` fires `setPluginInfo` without awaiting it (F-012). On iOS, `AppsFlyerPlugin.executeRpc` detects `canonicalMethod == "initialize"` and, when the normalized response succeeded, sets `AppsFlyerAttribution.shared.bridgeReady = true` → `flushPending()`.

```
AppsFlyer.init(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('init', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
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
| `init` | `init` { `devKey` } | `initialize` { `devKey`, `appId` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `init` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code); `canonicalMethod(ofRequestJson:)`; bridge-ready hook after a successful `initialize` |
| `docs/API.md` | Public reference for the method(s) |
| `ios/Plugin/AppsFlyerAttribution.swift` | `bridgeReady` setter flushes buffered URL / user-activity forwards |

---

## Input / Output
| | |
|--|--|
| **Input** | `{ devKey: string, appId?: string | null }`. Android drops `appId` (wire maps only `devKey`); iOS sends both to `initialize`. |
| **Output** | `Promise<void>` resolving when the native init RPC completes; native validation errors surface as `AppsFlyerRpcError`. No session or attribution request is sent. |

---

## Tests
`AppsFlyerPluginTests.swift` covers `canonicalMethod` extraction; `AppsFlyerAttributionTests.swift` covers flush-on-ready. QA app / E2E phase 1 exercises `init` on devices.

---

## Known Limitations
- The iOS bridge-ready flag is only ever set to `true`; there is no reset path if the SDK is later stopped.
- `appId` is silently ignored on Android — passing it unconditionally is the documented pattern.
- js-core-plugin does not guard against multiple `init()` calls; behavior of repeated init is native-defined.

---

## Dependencies
```mermaid
flowchart LR
    F008["F-008 · SDK Initialization"]:::sdkCore -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
