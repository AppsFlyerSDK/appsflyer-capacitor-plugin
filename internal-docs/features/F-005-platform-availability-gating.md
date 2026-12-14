---
id: F-005
name: Platform Availability Gating (UNSUPPORTED_ON_PLATFORM and web)
type: bridgeInfrastructure
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Many methods exist on only one platform. Availability is data in js-core-plugin's `RPC_MAP` (`android: null` / `ios: null`): `resolveRpc` rejects such calls with `AppsFlyerError('UNSUPPORTED_ON_PLATFORM')` before anything reaches the transport, so there is no per-method native stub to maintain. On web, `CapacitorTransport.platform` deliberately reports `'web'` (typed as `'ios' | 'android'`) so construction never fails.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Every public method call, inside `AppsFlyerSDK.call` before the transport is invoked.

---

## Call Chain
```
AppsFlyerSDK.call(method, params)                                     [js-core-plugin dist/appsflyer-sdk.js]
  → resolveRpc(method, params, transport.platform)                      [js-core-plugin dist/rpc-resolver.js]
      RPC_MAP[method][platform] === null      → throw AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise.reject
      RPC_MAP[method][platform] === undefined → pass { method, params } through unchanged (e.g. platform 'web')
      otherwise                              → { method: wire name, params: applyMappings(params, mappings) }
CapacitorTransport.platform = Capacitor.getPlatform() as 'ios' | 'android'   [src/capacitor-transport.ts]
  web → registerPlugin proxy rejects executeRpc with "not implemented on web"
```

---

## Files
| File | Role |
|------|------|
| `src/capacitor-transport.ts` | `platform` field (intentional type-lie for `'web'`) |
| `docs/API.md` | "Supported methods" table — human-readable mirror of `RPC_MAP` availability |

---

## Input / Output
| | |
|--|--|
| **Input** | Public method name + the current Capacitor platform. |
| **Output** | Rejected promise with `AppsFlyerError` code `UNSUPPORTED_ON_PLATFORM` (no native round trip), or the resolved wire call. |

---

## Tests
`src/__tests__/android-device-id-setters.test.ts` — Android-only setters reject with `UNSUPPORTED_ON_PLATFORM` on iOS without calling native, and pass through unmapped on `web`. `capacitor-transport.test.ts` — construction does not throw on web.

---

## Known Limitations
- On web, `RPC_MAP` has no `web` key, so calls fall through `resolveRpc`'s defensive branch and are rejected only by Capacitor's proxy — the error is Capacitor's generic "not implemented" rather than `UNSUPPORTED_ON_PLATFORM`.
- `docs/API.md` groups some cross-platform methods (`performDeepLinking`, `getHostName`, `getHostPrefix`, `isStopped`) under its "Android only" heading even though `RPC_MAP` maps them on both platforms; the support table is correct.

---

## Dependencies
```mermaid
flowchart LR
    F005["F-005 · Platform Availability Gating (UNSUPPORTED_ON_PLATFORM and web)"]:::bridgeInfrastructure
    classDef bridgeInfrastructure fill:#495057,color:#fff
```
