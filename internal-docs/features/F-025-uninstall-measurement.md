---
id: F-025
name: Uninstall Measurement (token + iOS sandbox)
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001]
---

## Business Purpose
Registers the push token AppsFlyer uses for silent-push uninstall measurement, and (iOS) selects the sandbox APNs endpoint for development builds. The public name hides a platform divergence: iOS sends `registerUninstall { deviceToken }`.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Whenever the app obtains or refreshes its FCM (Android) / APNs (iOS) token; `setUseUninstallSandbox` before registering on iOS dev builds.

---

## Call Chain
```
AppsFlyer.{updateServerUninstallToken | setUseUninstallSandbox}(params)    [src/index.ts → AppsFlyerSDK singleton]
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
| `updateServerUninstallToken` | `updateServerUninstallToken` { `token` } | `registerUninstall` { `deviceToken ← token` } |
| `setUseUninstallSandbox` | — rejects `UNSUPPORTED_ON_PLATFORM` | `setUseUninstallSandbox` { `sandbox` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `updateServerUninstallToken`, `setUseUninstallSandbox` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |
| `docs/AdvancedAPI.md` | Uninstall setup (native token forwarding vs. passing the token from TS) |

---

## Input / Output
| | |
|--|--|
| **Input** | `updateServerUninstallToken({ token: string })`; `setUseUninstallSandbox({ sandbox: boolean })` (iOS only). |
| **Output** | `Promise<void>`. `setUseUninstallSandbox` rejects `UNSUPPORTED_ON_PLATFORM` on Android. |

---

## Tests
CapacitorReact demo calls `updateServerUninstallToken`. No automated test.

---

## Known Limitations
- On iOS, the token must be the APNs token as a string; the native-`Data` option in `docs/AdvancedAPI.md` bypasses the plugin entirely.
- Using the sandbox endpoint in production builds breaks uninstall measurement.

---

## Dependencies
```mermaid
flowchart LR
    F025["F-025 · Uninstall Measurement (token + iOS sandbox)"]:::sdkCore -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
