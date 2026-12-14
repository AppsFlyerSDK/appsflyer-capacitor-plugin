---
id: F-NNN
name: Feature Name
type: [category]
platform: [platform]
status: active / planned / deprecated / removed
last_verified: YYYY-MM-DD
depends_on: []
---

Metadata rules:

- `type` is one of `bridgeInfrastructure`, `sdkCore`, `privacyAndConsent`, `eventsAndRevenue`, `purchaseValidation`, `deepLinking`, `oneLinkAndGrowth`, `platformIntegration`.
- `active` means the current js-core-plugin API, `RPC_MAP` entry, and native bridge support the feature. Use `removed` for a tombstone that documents a deleted API and its replacement. Use `planned` or `deprecated` only when implementation/release evidence supports that state.
- `platform` is exactly `android`, `ios`, or `both`. For RPC-backed features it must match `RPC_MAP` (a `null` platform entry means that platform rejects with `UNSUPPORTED_ON_PLATFORM`).
- `depends_on` lists only feature IDs required by the implemented capability or its complete documented workflow. Every RPC-backed feature lists F-001 (the Capacitor RPC bridge). Do not add thematic similarity, optional configuration, or an inverse "is used by" relationship. In dependency diagrams, `A --> B` means A depends on B.
- Update `last_verified` only after checking the TypeScript entry point, the pinned js-core-plugin API and `RPC_MAP`, the Android/iOS bridge, tests, and dependency configuration. A prose-only edit is not implementation verification.

## Business Purpose
Why this feature exists. What the user or product loses if it is removed.

---

## Trigger
When this feature runs. State verified ordering such as before `init()`, after `init()`, before `start()`, or once per launch. If ordering differs by platform, list each platform separately.

---

## Call Chain
```
AppsFlyer.method(params)                         [src/index.ts]
  → AppsFlyerSDK.call → resolveRpc               [@appsflyer-sdk/js-core-plugin]
    → CapacitorTransport.call → executeRpc       [src/capacitor-transport.ts]
      → Android / iOS bridge                     [android/.../AppsFlyerPlugin.kt, ios/Plugin/AppsFlyerPlugin.swift]
```

For RPC-backed features add the per-platform wire mapping from `RPC_MAP` (wire name, renamed params, transforms, Android executor lane).

---

## Files
| File | Role |
|------|------|

---

## Input / Output
| | |
|--|--|
| **Input** | What comes in |
| **Output** | What goes out |

For a `Promise`, say whether resolution means native acceptance, native completion (`awaitResponse`), or event delivery. Keep `UNSUPPORTED_ON_PLATFORM`, `AppsFlyerRpcError` (failure envelope), malformed-response errors, and Capacitor rejections (`NATIVE_DISPATCH_ERROR`, `PLUGIN_SHUTTING_DOWN`, web "not implemented") distinct.

---

## Tests
`path/to/test_file` — what the tests cover.

State missing native, lifecycle, packaging, or end-to-end coverage explicitly. A TypeScript transport test does not prove native SDK behavior.

---

## Known Limitations
- Limitation — why it exists, what the risk is

---

## Dependencies
```mermaid
flowchart LR
    FXXX["F-XXX · This Feature"]:::typeA -->|"relationship"| FYYY["F-YYY · Other Feature"]:::typeB
    [classDef blocks — one per approved category]
```

Category colors: `bridgeInfrastructure` #495057, `sdkCore` #4C6EF5, `privacyAndConsent` #7950F2, `eventsAndRevenue` #E64980, `purchaseValidation` #F59F00, `deepLinking` #12B886, `oneLinkAndGrowth` #1C7ED6, `platformIntegration` #FD7E14.
