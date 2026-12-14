---
id: F-012
name: Plugin Metadata Reporting (setPluginInfo)
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001, F-008]
---

## Business Purpose
Identifies the integration to the native SDK as `plugin: 'capacitor'` with the npm package version, so AppsFlyer can attribute SDK traffic and issues to the Capacitor wrapper. Not a public method: `AppsFlyerSDK.init` dispatches it automatically.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
Inside every `AppsFlyerSDK.init()` call, fire-and-forget, immediately before the `init` RPC.

---

## Call Chain
```
scripts/gen-version.mjs (pretest / build) → writes src/version.ts { version } from package.json
src/index.ts → new AppsFlyerSDK(transport, { plugin: 'capacitor', pluginVersion: version })
AppsFlyer.init(params)                                                   [js-core-plugin dist/appsflyer-sdk.js]
  → this.call('setPluginInfo', { plugin, pluginVersion }).catch(() => {})   (not awaited)
    → resolveRpc → wire setPluginInfo { plugin, pluginVersion }  (iOS mapping also allows additionalParams; never sent)
      → CapacitorTransport.call → executeRpc → AppsFlyerRpcHandler / AppsFlyerRPCBridge
```

Wire mapping (from `RPC_MAP`; `to ← from` means the public param is renamed on the wire):

| Public method | Android wire | iOS wire |
|---|---|---|
| `setPluginInfo` | `setPluginInfo` { `plugin`, `pluginVersion` } | `setPluginInfo` { `plugin`, `pluginVersion`, `additionalParams` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`); Supplies the plugin identity |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `setPluginInfo` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |
| `scripts/gen-version.mjs` | Generates `src/version.ts` (gitignored) from `package.json` |
| `src/__tests__/index.test.ts` | Asserts identity `{ plugin: 'capacitor', pluginVersion: pkg.version }` |

---

## Input / Output
| | |
|--|--|
| **Input** | Plugin identity captured at construction. |
| **Output** | No caller-visible result; failures are swallowed and never fail `init()`. |

---

## Tests
`src/__tests__/index.test.ts` verifies the identity passed to `AppsFlyerSDK`. Native receipt is untested.

---

## Known Limitations
- Best-effort: a failed `setPluginInfo` is invisible to the app.
- `src/version.ts` only exists after `npm test` / `npm run build` runs `gen-version.mjs`; a raw `tsc` in a fresh clone fails on the missing module.

---

## Dependencies
```mermaid
flowchart LR
    F012["F-012 · Plugin Metadata Reporting (setPluginInfo)"]:::sdkCore -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    F012 -->|"requires"| F008["F-008 · SDK Initialization"]:::sdkCore
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
