# AppsFlyer Cordova Plugin — Feature Diagrams

> **Verification status:** Dependency metadata and workflow edges were checked on **2026-12-14** against the Cordova plugin sources, js-core-plugin 7.1.0, the test app (`test-app/www/js/index.js`) and the E2E plan (`.af-e2e/test-plan.json`).

## Section 1 — Declared Feature Dependencies

`A --> B` means **feature A declares B in `depends_on`**. Only features with at least one edge are drawn.

**Implicit transport edge.** Every feature that calls a public `AppsFlyerSDK` method rides on F-063 (Cordova RPC transport and response envelope). Those edges are true for all RPC features and are omitted from `depends_on` and from this diagram for readability. F-035's F-037 / F-038 edges are platform-conditional (iOS / Android).

```mermaid
flowchart TD
    subgraph sdkCore ["sdkCore"]
        F001["F-001<br/>SDK Initialization"]:::sdkCore
        F002["F-002<br/>Session-Ready Listener"]:::sdkCore
        F003["F-003<br/>SDK Start (session launch)"]:::sdkCore
        F009["F-009<br/>Plugin Identity Reporting"]:::sdkCore
    end

    subgraph deepLinking ["deepLinking"]
        F034["F-034<br/>Conversion Data Listener (GCD)"]:::deepLinking
        F035["F-035<br/>Unified Deep Linking (UDL) Listener"]:::deepLinking
        F036["F-036<br/>Manual Deep-Link Resolution (performDeepLinking)"]:::deepLinking
        F037["F-037<br/>iOS AppDelegate Deep-Link Entry Points"]:::deepLinking
        F038["F-038<br/>Android New-Intent Deep-Link Forwarding"]:::deepLinking
    end

    subgraph growthAndPartners ["growthAndPartners"]
        F052["F-052<br/>User Invite Link Generation (OneLink)"]:::growthAndPartners
        F053["F-053<br/>App Invite OneLink ID Configuration"]:::growthAndPartners
        F062["F-062<br/>Android Launcher-Activity Data Collection"]:::growthAndPartners
    end

    subgraph bridgeInfra ["bridgeInfra"]
        F063["F-063<br/>Cordova RPC Transport and Response Envelope"]:::bridgeInfra
        F064["F-064<br/>Native Event Subscription and Listener Fan-out"]:::bridgeInfra
        F065["F-065<br/>JS Bundle and window.plugins.appsFlyer Export"]:::bridgeInfra
    end

    F002 --> F001
    F002 --> F064
    F003 --> F001
    F003 --> F002
    F009 --> F001
    F034 --> F001
    F034 --> F003
    F034 --> F064
    F035 --> F064
    F035 --> F037
    F035 --> F038
    F036 --> F035
    F037 --> F001
    F052 --> F053
    F062 --> F001
    F065 --> F063

    classDef sdkCore fill:#4C6EF5,color:#fff
    classDef privacyConsent fill:#12B886,color:#fff
    classDef deepLinking fill:#E64980,color:#fff
    classDef measurement fill:#F59F00,color:#fff
    classDef growthAndPartners fill:#7048E8,color:#fff
    classDef bridgeInfra fill:#495057,color:#fff
```

---

## Section 2 — First-Launch Workflow

Chronological, not a `depends_on` graph. Order follows the repo's own test app (`test-app/www/js/index.js`) and README. `registerDeepLinkListener` is called before `init()` there; native UDL delivery itself only starts once the SDK is initialized.

```mermaid
flowchart LR
    DR["deviceready"]:::event
    PRE["Pre-init configuration<br/>F-041 timeout, F-043 push path,<br/>F-040 resolve URLs, F-005 debug"]:::config
    UDL["F-035 · registerDeepLinkListener()<br/>opens event slot (F-064)"]:::listeners
    F001["F-001 · init()<br/>+ F-009 setPluginInfo"]:::sdkCore
    GATE["iOS: bridgeReady = true<br/>drains F-037 buffer"]:::event
    CONFIG["Launch configuration<br/>consent F-021/F-022, CUID F-012,<br/>privacy F-023..F-032"]:::config
    GCD["F-034 · registerConversionListener()"]:::listeners
    SR["F-002 · registerSessionReadyListener()"]:::listeners
    READY["onSessionReady<br/>(each foreground cycle)"]:::event
    F003["F-003 · start()"]:::sdkCore
    OUT["onConversionDataSuccess / onDeepLinkReceived"]:::event

    DR --> PRE --> UDL --> F001 --> CONFIG --> GCD --> SR --> READY --> F003 --> OUT
    F001 -.-> GATE

    classDef sdkCore fill:#4C6EF5,color:#fff
    classDef config fill:#495057,color:#fff
    classDef listeners fill:#7048E8,color:#fff
    classDef event fill:#E64980,color:#fff
```

Configuration held as native SDK state survives background/foreground cycles in the same process but must be reapplied after a cold start. Android warm deep links arrive via `onNewIntent` → `performDeepLinking` (F-038) at any point after this flow; iOS URL / Universal Link callbacks are forwarded by the AppDelegate swizzle (F-037). Registering the conversion listener does not send a request by itself; the Launch from `start()` triggers it.

---

## Section 3 — Dependency Table

| Feature | Depends On | Verified reason |
|---------|------------|-----------------|
| F-002 | F-001 | The native session-ready signal is only emitted by an initialized SDK |
| F-002 | F-064 | The callback is delivered through the single `subscribeRpcEvents` slot and `ListenerRegistry` |
| F-003 | F-001 | Native session launch requires initialization |
| F-003 | F-002 | SDK 7 manual startup: `start()` is called from the session-ready callback |
| F-009 | F-001 | `AppsFlyerSDK.init` sends `setPluginInfo` as part of init orchestration |
| F-034 | F-001 | Conversion listener is registered on an initialized SDK |
| F-034 | F-003 | The Launch sent by `start()` triggers conversion-data retrieval |
| F-034 | F-064 | `onConversionDataSuccess`/`Fail` arrive through the native event slot and fan-out |
| F-035 | F-064 | `onDeepLinkReceived` (and legacy `onDeepLinking`) arrive through the native event slot |
| F-035 | F-037 | On iOS, URL/Universal Link entry points from the AppDelegate swizzle feed native resolution |
| F-035 | F-038 | On Android, warm `ACTION_VIEW` intents are forwarded as `performDeepLinking` from `onNewIntent` |
| F-036 | F-035 | The resolution result is delivered only through the UDL listener |
| F-037 | F-001 | Buffered URL/user-activity calls are drained only after `initialize` succeeds (`bridgeReady`) |
| F-052 | F-053 | Invite generation requires a base app-invite OneLink ID |
| F-062 | F-001 | Called after `init()` and before the first `start()` so the launcher data reaches the first Launch |
| F-065 | F-063 | The exported singleton is `AppsFlyerSDK` wired to `CordovaTransport` |

Optional relationships are intentionally excluded: F-050 is an optional sandbox switch for F-049; F-043 is optional push-path configuration for F-044; F-033 (strict mode) changes which native pod is linked but is not a runtime prerequisite of any feature; F-039 is a manual alternative to F-037, not a requirement of it.
