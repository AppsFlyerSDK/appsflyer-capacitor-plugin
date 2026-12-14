---
id: F-003
name: Native Event Channel (rpcEvent)
type: bridgeInfrastructure
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Persistent native callbacks (session ready, conversion data, deep links) are pushed over a single Capacitor event, `rpcEvent`, carrying `{ envelopeJson }`. `CapacitorTransport.subscribe` parses each envelope into an `RpcEvent` and hands it to js-core-plugin's `ListenerRegistry`, which routes by event name. Without it no listener callback would ever fire.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
The first time any `register*Listener` is called (`AppsFlyerSDK.ensureEventsSubscribed` subscribes once per SDK instance). Native emits whenever the RPC layer raises an event.

---

## Call Chain
```
AppsFlyerSDK.register{SessionReady|Conversion|DeepLink}Listener(cb)  [js-core-plugin dist/appsflyer-sdk.js]
  → ensureEventsSubscribed() → transport.subscribe(listener)            (once per instance)
    → CapacitorTransport.subscribe                                      [src/capacitor-transport.ts]
        (second call on the same instance → console.warn + no-op handle)
      → AppsFlyerNative.addListener('rpcEvent', ({ envelopeJson }) → …)
Native emit:
  Android: AppsFlyerRpcHandler(pluginNotifier = { rawEventJson → … })   [android/.../AppsFlyerPlugin.kt]
      → normalizeDeepLinkEvent(rawEventJson) → notifyListeners("rpcEvent", { envelopeJson })
  iOS: AppsFlyerRPCBridge.shared.setEventHandler { jsonEvent → … }      [ios/Plugin/AppsFlyerPlugin.swift load()]
      → DispatchQueue.main.async → notifyListeners("rpcEvent", ["envelopeJson": jsonEvent])
JS: JSON.parse(envelopeJson) → isRpcEvent → ListenerRegistry.dispatch(event)   (malformed → console.warn, dropped)
      → callbacks.get(event.event)?.(event.data)
```

---

## Files
| File | Role |
|------|------|
| `src/capacitor-transport.ts` | `subscribe`, single-subscription guard, `isRpcEvent`, `remove()` handle |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | `pluginNotifier` lambda in `rpcHandler`, `RPC_EVENT_NAME` |
| `ios/Plugin/AppsFlyerPlugin.swift` | `load()` registers `setEventHandler`, main-thread hop for `notifyListeners` |

---

## Input / Output
| | |
|--|--|
| **Input** | Native event JSON `{ event, data }` (event names `onSessionReady`, `onConversionDataSuccess`, `onConversionDataFail`, `onDeepLinkReceived`, `onDeepLinking`). |
| **Output** | Synchronous invocation of the registered JS callback with `event.data`. Malformed payloads are logged with `console.warn` and dropped, never thrown. |

---

## Tests
`src/__tests__/capacitor-transport.test.ts` — envelope parsing, malformed/non-JSON/missing-`event` payloads dropped, `remove()` unregisters, double-subscribe ignored, re-subscribe after `remove()`. No native test exercises event emission.

---

## Known Limitations
- `ListenerRegistry.on` stores one callback per event name, so registering the same listener type twice replaces the earlier callback rather than adding one.
- Events raised natively before JS subscribes are not buffered by this repo; delivery of early events depends on native RPC-layer behavior (see the ordering rules in F-034).
- iOS sends the raw event; js-core-plugin's own comment claims the Capacitor Swift bridge remaps `onDeepLinkReceived` → `onDeepLinking`, which this repo does not do. It is harmless only because `registerDeepLinkListener` listens for both names.

---

## Dependencies
```mermaid
flowchart LR
    F003["F-003 · Native Event Channel (rpcEvent)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
```
