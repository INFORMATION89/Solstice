# Solstice selective rebuild roadmap

Start at SOL-R0. Each gate needs evidence and an explicit disposition before it is marked complete.
All exit gates below are open. The [previous cleanup roadmap](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/docs/ROADMAP.md) is historical.
Keep legacy compliance evidence available through [CONTINUE.md](CONTINUE.md).

| Gate | Work | Exit evidence |
| --- | --- | --- |
| SOL-R0 · Preparation | Land the legacy feature-freeze policy. Capture the legacy build and interactions. Triage provenance and approve reference material. Review dependency candidates, integration boundaries and outstanding legal and repository decisions. | Freeze policy visible on main and any administrative controls recorded separately. Owner accepts baseline captures, provenance dispositions for proposed imports, and the initial dependency approach. Block unresolved imports. |
| SOL-R1 · Foundation | Owner authorizes a separate repository with fresh history and original bootstrap. Establish Apache-2.0 for original work, applicable notices and attribution, approved toolchain and app metadata, design tokens, architecture, deterministic weather and local storage. | Verify initial Git ancestry, exact resolved dependencies and packaged notices, and a repeatable debug build and focused checks. Confirm local operation without any live provider, PSC, Breezy or Motion-UI. |
| SOL-R2 · Component Lab | In a debug-only Solstice Lab, implement and review the approved [catalog](BEHAVIOR_CATALOG.md) using fixtures. | Owner accepts recorded comparisons and behavior specs. Record device frame timing, interruption, minimum-SDK fallback, TalkBack, keyboard, RTL, font scaling and reduced motion. |
| SOL-R3 · Application shell | Wire Forecast, Places, search, Outlook and settings to app-owned state and fixture weather. Keep navigation, refresh and data ownership in the app. | Verify restoration, deep links as approved, back/predictive back, empty/loading/error/offline states and end-to-end fixture flows on Android. |
| SOL-R4 · Meridian | Evaluate a released Meridian Android artifact behind the weather interface. | Approve and pin its public contract, licenses and artifact. Verify forecast/search/location/alerts, cancellation, freshness, offline last-known weather, storage and privacy on the approved Android matrix. Keep fixtures for deterministic tests. |
| SOL-R5 · PSC (optional) | Evaluate a released Android PSC package for a minimal approved preference payload. | Approve schema, consent and supported providers. Verify opt-out, disconnect, offline operation, conflicts, deletion and rollback. Owner can explicitly defer PSC without preventing local operation or launch. |
| SOL-R6 · Release readiness | Review license and attribution in actual artifacts, privacy, accessibility, performance, signing, app coexistence or approved migration, and release rollback. | Owner records release and distribution approval, device results, notices/licensing review, tested release artifact and rollback plan. Confirm deferred integration and product scope explicitly. |

SOL-R0 can assess integrations in parallel. Production adoption waits for its own evidence. SOL-R6
requires a verified production weather path and a recorded decision on optional PSC.
