---
id: F-038
name: iOS Launch-Options Forwarding
type: deepLinking
platform: ios
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Forwards `didFinishLaunchingWithOptions` launch options to the SDK for cold-start deep-link/attribution resolution. Capacitor posts no notification for this, so apps add `AppsFlyerAttribution.shared.handleLaunchOptions(launchOptions)` to `AppDelegate`; a JS RPC variant also exists.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Cold start, in `application(_:didFinishLaunchingWithOptions:)` (native) or from JS as early as possible.

---

## Call Chain
Native path (no RPC, no buffering): `AppDelegate.application(_:didFinishLaunchingWithOptions:)` → `AppsFlyerAttribution.shared.handleLaunchOptions(launchOptions)` → `AppsFlyerLib.shared().handleLaunchOptions(launchOptions)` [`ios/Plugin/AppsFlyerAttribution.swift`]. Used by `examples/qa-test-app/ios/App/App/AppDelegate.swift`.

```
AppsFlyer.handleLaunchOptions(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('handleLaunchOptions', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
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
| `handleLaunchOptions` | — rejects `UNSUPPORTED_ON_PLATFORM` | `handleLaunchOptions` { `launchOptions` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `handleLaunchOptions` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |
| `ios/Plugin/AppsFlyerAttribution.swift` | `handleLaunchOptions` forwards immediately |
| `docs/AdvancedAPI.md` | Required AppDelegate snippet |

---

## Input / Output
| | |
|--|--|
| **Input** | Native: launch-options dictionary. JS: `{ launchOptions?: object }` (params optional). |
| **Output** | Native: none. JS: `Promise<void>`; rejects `UNSUPPORTED_ON_PLATFORM` on Android. |

---

## Tests
`AppsFlyerAttributionTests.swift` — `handleLaunchOptions` forwards immediately.

---

## Known Limitations
- Easy to miss: without the AppDelegate line, cold-start launch-option attribution is lost (documented in `docs/AdvancedAPI.md`).

---

## Dependencies
```mermaid
flowchart LR
    F038["F-038 · iOS Launch-Options Forwarding"]:::deepLinking -->|"JS variant via"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef deepLinking fill:#12B886,color:#fff
```
