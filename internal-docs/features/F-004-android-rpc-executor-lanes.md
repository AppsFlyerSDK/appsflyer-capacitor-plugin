---
id: F-004
name: Android RPC Executor Lanes and Shutdown
type: bridgeInfrastructure
platform: android
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Android's `AppsFlyerRpcHandler` blocks the calling thread for some methods, and its listener fields are unsynchronized. The bridge therefore runs ordinary RPCs on a single-thread `rpcExecutor` (serializing listener registration against dispatch) and the four blocking methods on a separate fixed pool so they cannot head-of-line-block everything else. Removing it would either block Capacitor's plugin thread or race listener registration.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Every Android `executeRpc` call; executors are shut down in `handleOnDestroy`.

---

## Call Chain
```
AppsFlyerPlugin.executeRpc(call)                                       [android/.../AppsFlyerPlugin.kt]
  → isAwaitResponseCall(requestJson)        // method ∈ AWAIT_RESPONSE_METHODS
      = { start, logEvent, generateInviteLink, validateAndLogInAppPurchase }
  → dispatch(call, awaitResponseExecutor (fixed pool, size 4) | rpcExecutor (single thread), requestJson)
      → executor.execute { safeDispatchToNative … call.resolve | call.reject("NATIVE_DISPATCH_ERROR") }
      → RejectedExecutionException → call.reject("Plugin is shutting down", "PLUGIN_SHUTTING_DOWN")
AppsFlyerPlugin.handleOnDestroy()
  → shutdownNow() both executors → awaitTermination(2 s) each
```

---

## Files
| File | Role |
|------|------|
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | `AWAIT_RESPONSE_METHODS`, `isAwaitResponseCall`, `awaitResponseExecutor`, `rpcExecutor`, `dispatch`, `handleOnDestroy` |

---

## Input / Output
| | |
|--|--|
| **Input** | Raw `requestJson`; routing uses only its `method` field (parse failure → treated as non-blocking). |
| **Output** | Promise resolution on a background thread; rejection codes `NATIVE_DISPATCH_ERROR` / `PLUGIN_SHUTTING_DOWN`. |

---

## Tests
`AppsFlyerPluginTest.kt` — `isAwaitResponseCall` true for the four blocking methods and false for fire-and-forget ones. No test covers shutdown or concurrency.

---

## Known Limitations
- `AWAIT_RESPONSE_METHODS` is a hand-maintained list keyed by wire name; a new blocking method added to the native handler must be added here or it will stall the single-threaded lane.
- `shutdownNow` drops queued calls on destroy; their promises are never settled.
- iOS has no equivalent lane logic — `AppsFlyerRPCBridge.executeJson` is asynchronous with a completion handler.

---

## Dependencies
```mermaid
flowchart LR
    F004["F-004 · Android RPC Executor Lanes and Shutdown"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
```
