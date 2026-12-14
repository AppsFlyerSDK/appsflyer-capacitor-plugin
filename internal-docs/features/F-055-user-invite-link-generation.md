---
id: F-055
name: User Invite Link Generation
type: oneLinkAndGrowth
platform: both
status: active
last_verified: 2026-12-14
depends_on: [F-001, F-054]
---

## Business Purpose
Generates a OneLink user-invite (referral) URL with channel, campaign, referrer, and custom parameters — the basis of referral programs.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 to fill this automatically.

---

## Trigger
When the user shares an invite.

---

## Call Chain
Params nest under `parameters`; js-core-plugin flattens them. Android maps `referrerCustomerId` → wire `customerId` and forwards `awaitResponse`; iOS keeps `referrerCustomerId` and drops `awaitResponse`. Android runs it on `awaitResponseExecutor` (F-004).

```
AppsFlyer.generateInviteLink(params)    [src/index.ts → AppsFlyerSDK singleton]
  → AppsFlyerSDK.call('generateInviteLink', params)          [@appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js]
    → resolveRpc(method, params, transport.platform)   [js-core-plugin dist/rpc-resolver.js + dist/generated/rpc-map.js]
        platform entry null → reject AppsFlyerError('UNSUPPORTED_ON_PLATFORM')   (F-005)
      → CapacitorTransport.call(wireMethod, wireParams)  [src/capacitor-transport.ts]
        → AppsFlyerNative.executeRpc({ requestJson })   (F-001)
          → Android: AppsFlyerPlugin.executeRpc → awaitResponseExecutor → AppsFlyerRpcHandler.execute   [android/.../AppsFlyerPlugin.kt]
          → iOS: AppsFlyerPlugin.executeRpc → AppsFlyerRPCBridge.shared.executeJson   [ios/Plugin/AppsFlyerPlugin.swift]
        ← normalized envelope → resolved data | AppsFlyerRpcError(code, message)   (F-002)
```

Wire mapping (from `RPC_MAP`; `to ← from` means the public param is renamed on the wire):

| Public method | Android wire | iOS wire |
|---|---|---|
| `generateInviteLink` | `generateInviteLink` { `channel ← parameters.channel`, `campaign ← parameters.campaign`, `referrerName ← parameters.referrerName`, `referrerImageUrl ← parameters.referrerImageUrl`, `customerId ← parameters.referrerCustomerId`, `baseDeepLink ← parameters.baseDeepLink`, `brandDomain ← parameters.brandDomain`, `userParams ← parameters.userParams`, `awaitResponse` } · `awaitResponseExecutor` | `generateInviteLink` { `channel ← parameters.channel`, `campaign ← parameters.campaign`, `referrerName ← parameters.referrerName`, `referrerImageUrl ← parameters.referrerImageUrl`, `referrerCustomerId ← parameters.referrerCustomerId`, `baseDeepLink ← parameters.baseDeepLink`, `brandDomain ← parameters.brandDomain`, `userParams ← parameters.userParams` } |

---

## Files
| File | Role |
|------|------|
| `src/index.ts` | Exports the `AppsFlyer` singleton (`AppsFlyerSDK` over `CapacitorTransport`) |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/appsflyer-sdk.js` | Public method(s): `generateInviteLink` |
| `@appsflyer-sdk/js-core-plugin@7.1.0` `dist/generated/rpc-map.js` | Per-platform wire name, param mappings, availability |
| `src/capacitor-transport.ts` | Serializes the call, decodes the envelope |
| `android/src/main/java/capacitor/plugin/appsflyer/sdk/AppsFlyerPlugin.kt` | Generic `executeRpc` → `AppsFlyerRpcHandler` (no per-method code) |
| `ios/Plugin/AppsFlyerPlugin.swift` | Generic `executeRpc` → `AppsFlyerRPCBridge` (no per-method code) |
| `docs/API.md` | Public reference for the method(s) |
| `docs/AdvancedAPI.md` | User invite attribution |

---

## Input / Output
| | |
|--|--|
| **Input** | `{ parameters?: { channel?, campaign?, referrerName?, referrerImageUrl?, referrerCustomerId?, baseDeepLink?, brandDomain?, userParams? }, awaitResponse? }`. |
| **Output** | `Promise<string>` — the generated link. |

---

## Tests
CapacitorReact demo.

---

## Known Limitations
- 6.x `addParameters` → `userParams`, `baseDeeplink` → `baseDeepLink`, `referrerImageURL` → `referrerImageUrl`.

---

## Dependencies
```mermaid
flowchart LR
    F055["F-055 · User Invite Link Generation"]:::oneLinkAndGrowth -->|"routes through"| F001["F-001 · Capacitor RPC Bridge (AppsFlyer entry point and transport)"]:::bridgeInfrastructure
    F055 -->|"base OneLink from"| F054["F-054 · App Invite OneLink ID"]:::oneLinkAndGrowth
    classDef bridgeInfrastructure fill:#495057,color:#fff
    classDef oneLinkAndGrowth fill:#1C7ED6,color:#fff
```
