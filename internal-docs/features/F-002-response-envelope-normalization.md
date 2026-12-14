---
id: F-002
name: Native Response Envelope Normalization
type: bridgeInfrastructure
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
The Android (`RpcResponse` sealed class) and iOS (`AFRPCResponse` JSON) RPC layers return different shapes. Both bridges normalize them into one envelope, `{ success: true, data }` or `{ success: false, error: { code, message } }`, so `CapacitorTransport` can treat every platform identically. Removing it would leak platform-specific response formats into JS and break error mapping.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
On every `executeRpc` completion, before the Capacitor promise resolves.

---

## Call Chain
```
Android: AppsFlyerPlugin.safeDispatchToNative(requestJson)            [android/.../AppsFlyerPlugin.kt]
  → normalize(rpcHandler.execute(requestJson))
      Success<*>   → { success: true, data: JSONObject.wrap(result) ?: NULL }
      VoidSuccess  → { success: true, data: null }
      Error        → normalizeError(code, message)
  → on any exception → normalizeError(500, "Unexpected native RPC failure")   (exception text never forwarded)
iOS: AppsFlyerPlugin.executeRpc → executeJson completion                    [ios/Plugin/AppsFlyerPlugin.swift]
  → normalize(iosResponseJson:)
      unparseable JSON          → error 500 "Malformed AFRPCResponse from native RPC layer"
      response.error            → error(code ?? 500, message)
      result missing            → error 500 "Missing result in AFRPCResponse"
      result.success missing    → error 500 (fail closed)
      result.success == false   → error 500 (result.error ?? result.message ?? "SDK-level failure")
      success                   → { success: true, data: result.data ?? null }
JS: CapacitorTransport.call → isRpcResponse(parsed) → data | AppsFlyerRpcError  [src/capacitor-transport.ts]
```

---

## Files
| File | Role |
|------|------|
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Top-level `normalize(RpcResponse)` and `normalizeError(code, message)`; `safeDispatchToNative` catch-all |
| `ios/Plugin/AppsFlyerPlugin.swift` | `static normalize(iosResponseJson:)`, `encodeNormalizedError`, `encodeJSONOrFallback`; also reports `succeeded` for the `initialize` bridge-ready hook |
| `src/capacitor-transport.ts` | `RpcSuccess`/`RpcFailure` types, `isRpcResponse`, `AppsFlyerRpcError` |

---

## Input / Output
| | |
|--|--|
| **Input** | Native RPC result (`RpcResponse` on Android, `AFRPCResponse` JSON string on iOS). |
| **Output** | Normalized JSON string in `responseJson`. `error.code` is always numeric on the wire. |

---

## Tests
`android/src/test/.../AppsFlyerPluginTest.kt` and `ios/PluginTests/AppsFlyerPluginTests.swift` assert byte-identical envelopes for success-with-data, void success, and protocol error (cross-platform parity), plus iOS fail-closed and malformed-JSON cases. Neither native suite runs in CI (`lint-test-build.yml`).

---

## Known Limitations
- The two implementations are kept in sync by convention and parity tests only — a change on one side without the other silently diverges.
- iOS maps every SDK-level failure (`result.success == false`) to code 500, losing any finer-grained native code.
- Android never forwards exception messages to JS (CWE-209 hardening), so unexpected native failures surface only as a generic 500.

---

## Dependencies
```mermaid
flowchart LR
    F002["F-002 · Native Response Envelope Normalization"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
```
