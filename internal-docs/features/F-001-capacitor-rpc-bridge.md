---
id: F-001
name: Capacitor RPC Bridge (AppsFlyer entry point and transport)
type: bridgeInfrastructure
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-002, F-004, F-005, F-006]
---

## Business Purpose
Every public `AppsFlyer.*` call reaches native code through this bridge. `src/index.ts` constructs the module-level `AppsFlyer` singleton as `new AppsFlyerSDK(new CapacitorTransport(), { plugin: 'capacitor', pluginVersion: version })` and re-exports js-core-plugin's types; `CapacitorTransport` serializes each resolved call as `{ method, params }` JSON and sends it through the plugin's single native method, `executeRpc`. Without it the plugin exposes no working API on either platform.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Every RPC-backed method call, for the lifetime of the JS context. The singleton is created at module import time, so importing `appsflyer-capacitor-plugin` alone constructs the transport (construction never throws, even on web).

---

## Call Chain
```
AppsFlyer.<method>(params)                                  [src/index.ts — AppsFlyerSDK singleton]
  → AppsFlyerSDK.call(method, params)                         [@appsflyer-sdk/js-core-plugin dist/appsflyer-sdk.js]
    → resolveRpc(method, params, transport.platform)          [js-core-plugin dist/rpc-resolver.js → RPC_MAP]
      → CapacitorTransport.call(wireMethod, wireParams)       [src/capacitor-transport.ts]
        → JSON.stringify({ method, params })
        → AppsFlyerNative.executeRpc({ requestJson })         [registerPlugin<AppsFlyerNativePlugin>('AppsFlyerPlugin')]
          → Android: AppsFlyerPlugin.executeRpc(call)         [android/.../AppsFlyerPlugin.kt]
              → isAwaitResponseCall(requestJson) ? awaitResponseExecutor : rpcExecutor
              → dispatch → safeDispatchToNative → rpcHandler.execute(requestJson)   [AppsFlyerRpcHandler, af-android-plugin-bridge]
              → normalize(RpcResponse) → call.resolve({ responseJson })
          → iOS: AppsFlyerPlugin.executeRpc(_:)               [ios/Plugin/AppsFlyerPlugin.swift]
              → AppsFlyerRPCBridge.shared.executeJson(requestJson)                   [AppsFlyerRPC]
              → normalize(iosResponseJson:) → call.resolve(["responseJson": …])
        ← JSON.parse(responseJson) → isRpcResponse → data | throw AppsFlyerRpcError(code, message)
```

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Builds the `AppsFlyer` singleton with plugin identity; `export *` from js-core-plugin and `./constants`; named + default export |
| `src/capacitor-transport.ts` | `CapacitorTransport.call`, `AppsFlyerRpcError`, `isRpcResponse`, native plugin registration |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | `@CapacitorPlugin(name = "AppsFlyerPlugin")`, `executeRpc`, `dispatch`, `safeDispatchToNative` |
| `ios/Plugin/AppsFlyerPlugin.swift` | `CAPBridgedPlugin` with one `CAPPluginMethod(name: "executeRpc")`, `executeRpc(_:)` |

---

## Input / Output
| | |
|--|--|
| **Input** | Any public method's params object; js-core-plugin resolves it to the platform wire `{ method, params }`. Native rejects a call with no `requestJson` (`"requestJson is required"`, Android code `INVALID_REQUEST`). |
| **Output** | `Promise` resolving with the envelope's `data` (typed per method by js-core-plugin), or rejecting with `AppsFlyerRpcError(code, message)` for a `{ success: false }` envelope, `Error('Malformed RPC response …')` for unparseable JSON, or a Capacitor rejection (`NATIVE_DISPATCH_ERROR`, `PLUGIN_SHUTTING_DOWN`, or "not implemented on web"). |

---

## Tests
`src/__tests__/index.test.ts` — singleton construction with `CapacitorTransport` and `{ plugin: 'capacitor', pluginVersion }`, named/default export identity. `src/__tests__/capacitor-transport.test.ts` — request serialization, success/failure/malformed responses. `src/__tests__/android-device-id-setters.test.ts` — the only suite that wires the real `AppsFlyerSDK` + `CapacitorTransport` end to end (mocked native).

---

## Known Limitations
- The public API, wire names, and param mappings live in `@appsflyer-sdk/js-core-plugin` (an npm dependency), not in this repo; a dependency bump can change the surface without any diff here. `src/__tests__/public-types.smoke.ts` only guards a handful of exported type names.
- Native handlers (`AppsFlyerRpcHandler`, `AppsFlyerRPCBridge`) are binary dependencies; behavior past `executeRpc` cannot be verified from this repo.
- `AppsFlyerRpcError` is exported from `src/capacitor-transport.ts` but `src/index.ts` does not re-export it, so apps cannot `instanceof`-check it via the package entry point.

---

## Dependencies
```mermaid
flowchart LR
    F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure -->|"decodes replies with"| F002["F-002 · Native Response Envelope Normalization"]:::bridgeInfrastructure
    F001 -->|"Android dispatch via"| F004["F-004 · Android RPC Executor Lanes and Shutdown"]:::bridgeInfrastructure
    F001 -->|"calls resolved by"| F005["F-005 · Platform Availability Gating (UNSUPPORTED_ON_PLATFORM and web)"]:::bridgeInfrastructure
    F001 -->|"native handlers packaged by"| F006["F-006 · Native Dependency Packaging (Gradle, CocoaPods, SwiftPM)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
```
