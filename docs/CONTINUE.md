# Solstice current handoff

**Snapshot** · 2026-12-04  
**Current task** · SOL-R0 selective rebuild preparation.

- Legacy evidence is pinned to [main at `58109ef`](https://github.com/INFORMATION89/Solstice/commit/58109ef7a739a37b2d9aa6b2c4852703cd60c21b).
  Its [Build run](https://github.com/INFORMATION89/Solstice/actions/runs/46161154490) succeeded for
  that commit. It does not verify this documentation change or a physical device.
- GitHub reports `main` protected and the repository unarchived. Exact protection settings were
  inaccessible to the integration. The published release list was empty when checked. The configured
  workflow can publish a testing build on `main` when the signing secrets are available. Secret
  availability and administrative enforcement of the freeze are unverified.
- The [policy](RULES.md#legacy-maintenance-and-rebuild-scope) takes effect when adopted on main.
  The audited runtime still uses its pinned Motion-UI build. Production integrations, recordings,
  license clearance and creation of the separate rebuild repository remain open.
- [PR #25](https://github.com/INFORMATION89/Solstice/pull/25) was open with legacy privacy findings.
  Keep those findings, the [privacy data map](PRIVACY_DATA_MAP.md) and the
  [previous handoff](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/docs/CONTINUE.md) as compliance evidence. Do not resume the former
  cleanup backlog as feature work.

## Next bounded task

Prepare a SOL-R0 evidence packet from one identified legacy build. Record the device, build and
interaction states in the [catalog](BEHAVIOR_CATALOG.md), then classify any proposed imports using
[PROVENANCE.md](PROVENANCE.md). Update the gate evidence in [ROADMAP.md](ROADMAP.md).

| Owner | Action still open |
| --- | --- |
| Product owner or device tester | Capture the seven catalog flows using sample places and masked personal data. Attach clips and stills with build SHA, device/API, theme and accessibility settings. Approve storyboard and reduced-motion behavior. |
| Repository administrator | Review the freeze PR. Verify protections and decide how legacy issues, critical fixes and conditional testing builds will be handled. Decide name/visibility for the separate repository, then authorize bootstrap, branch controls and signing. Keep this repository and reference history available. |
| Owner and legal/licensing reviewer | Check applicable terms and legacy distribution obligations against actual artifacts and prior releases. Decide whether any exact legacy material is eligible for transfer and record evidence, rights and notice requirements. Unresolved material stays excluded. |
| Solstice maintainer | Identify all requested asset candidates, complete provenance and approved reference specs, and record exact dependency resolution and license evidence during the foundation gate. Use fixture weather and local settings while their respective integrations qualify. |
