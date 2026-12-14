---
id: F-034
name: Unified Deep Linking (UDL) Listener
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001, F-003, F-010]
---

## Business Purpose
Delivers deferred and direct deep-link results (including the former OAOA app-open attribution, folded in since 7.0.2) to the app through one `onDeepLinking` callback with a normalized `status` of `FOUND | NOT_FOUND | ERROR`. This is how apps route users to in-app content from OneLinks.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Register **before** `init()` on both platforms — Android drops results that arrive before a listener is attached. Results arrive after `start()` (or `performDeepLinking`).

---

## Call Chain
Wire names differ: Android `subscribeForDeepLink` / `unsubscribeForDeepLink`, iOS `registerDeeplinkListener` (no iOS unregister). js-core-plugin registers the callback under both `onDeepLinkReceived` and `onDeepLinking` and wraps it in `normalizeDeepLinkData` (status casing, Android JSON-string `deepLink` → object). On Android, the bridge's `pluginNotifier` passes events through `normalizeDeepLinkEvent`, which lower-cases `data.error` for `onDeepLinking` events.

```
AppsFlyer.{registerDeepLinkListener | unregisterDeepLinkListener}(params)    [src/index.ts → AppsFlyerSDK singleton]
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
| `registerDeepLinkListener` | `subscribeForDeepLink` { — } | `registerDeeplinkListener` { — } |
| `unregisterDeepLinkListener` | `unsubscribeForDeepLink` { — } | — rejects `UNSUPPORTED_ON_PLATFORM` |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `registerDeepLinkListener`, `unregisterDeepLinkListener` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code); `normalizeDeepLinkEvent` (lower-cases `error`, leaves `status` to js-core-plugin) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |

---

## Input / Output
| | |
|--|--|
| **Input** | `registerDeepLinkListener({ onDeepLinking?: (data: DeepLinkData) => void })`; `unregisterDeepLinkListener()` (Android only). |
| **Output** | `Promise<void>` on registration. Callback receives `DeepLinkData` with `status`, optional `deepLink` object, and `error`. |

---

## Tests
`AppsFlyerPluginTest.kt` — `normalizeDeepLinkEvent` leaves status/non-deep-link events untouched, lower-cases `error`, tolerates missing `data`. QA app + E2E phases 1–3 (clean launch NOT_FOUND, background and foreground deep links).

---

## Known Limitations
- `unregisterDeepLinkListener` rejects `UNSUPPORTED_ON_PLATFORM` on iOS.
- Registering after `init()` can permanently lose the cold-start result on Android.
- There is no separate OAOA callback anymore; 6.x `oaoa_callback` users must migrate to `onDeepLinking`.

---

## Dependencies
```mermaid
flowchart LR
    F034["F-034 · Unified Deep Linking (UDL) Listener"]:::deepLinking -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    F034 -->|"requires"| F003["F-003 · Native Event Channel (rpcEvent)"]:::bridgeInfrastructure
    F034 -->|"resolution triggered by launch from"| F010["F-010 · SDK Start (session launch)"]:::sdkCore
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
    classDef deepLinking fill:#12B886,color:#fff
```
