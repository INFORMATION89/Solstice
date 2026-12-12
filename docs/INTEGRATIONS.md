# Solstice integration boundaries

Readiness snapshot · 2026-12-04. Each project owns its implementation and releases. Solstice owns
its UI, saved places, permissions, settings, refresh lifecycle, notifications, recommendations,
privacy and integration acceptance. Review exact public APIs and published Android packages before
adoption. Both upstream projects' root licenses are Apache-2.0. Verify notices and the actual
packaged dependency graph independently.

## Meridian weather

The [pinned Meridian handoff](https://github.com/INFORMATION89/Meridian-Engine/blob/44aa6d0ee840592c2000a6d8acfd0e9475926e0a/continue.md)
reports S2 place search and S3 optional offline forecast storage merged, with the Mexico alerts
specification, Android distribution and standalone sample still ahead. The MER-0.1 platform probe and
experimental M1 desktop CLI supply earlier evidence. The S3 review reproduced retention/deletion
edge cases on desktop and did not cover Android. The [GitHub release list](https://github.com/INFORMATION89/Meridian-Engine/releases)
was empty. This review did not establish a supported production Android package or Solstice
integration. The current legacy app still uses inherited weather providers.

Before SOL-R4, use a deterministic fixture implementation of an app-owned weather interface with
current/hourly/daily forecasts, place search, alerts, freshness, provenance, and empty, stale, partial,
offline and failure cases. Keep fixture tests offline. The release adapter maps approved Meridian
facts, units, timestamps, uncertainty and sources into app-owned models. Solstice supplies locations
under its own permission controls and owns advice, notification thresholds and wording.
SOL-R4 requires an exact artifact, public Android API, Android sample and physical-device evidence,
cancellation/error mapping, offline and deletion/backup behavior, coverage, provider terms and
distribution notices. Keep raw learning records and any contribution consent outside the UI contract.

## Personal Systems Coordinator (PSC)

The [pinned PSC handoff](https://github.com/INFORMATION89/Personal-Systems-Coordinator/blob/7bc37443905f93411a6bee55e6bf0691d968b0c6/continue.md)
records the Phase B sync implementation, public host API and an Android AAR and host sample from
[PR #52](https://github.com/INFORMATION89/Personal-Systems-Coordinator/pull/52). The reported arm64
API 36 emulator tests cover Keystore, file coordination and local-folder sync via WorkManager.
Physical arm64 and live GitHub sign-in/validation are open. Commonplace is the lead client. The
[pinned Solstice use case](https://github.com/INFORMATION89/Personal-Systems-Coordinator/blob/7bc37443905f93411a6bee55e6bf0691d968b0c6/docs/INTEGRATION_SOLSTICE.md)
is a candidate, and the [GitHub release list](https://github.com/INFORMATION89/Personal-Systems-Coordinator/releases)
was empty. No approved production Solstice package, sync schema or integration was verified.

Default to app-owned, local-only preferences without accounts, provider calls or sync setup.
For SOL-R5, begin with a minimal versioned payload of explicitly chosen recommendation preferences
if approved. Saved-place sync, derived personalization, forecasts and Meridian learning require
separate decisions. Exclude precise location/history, logs, raw observations, credentials and device
identifiers from the initial payload. Keep sync consent separate from optional weather-data
contribution. Solstice owns field semantics, migrations and which records can leave the device.
PSC owns provider access, portable sync mechanics and status. Verify exact artifact/API, Android
support, provider terms, account/storage controls, conflicts, deletion recovery and disconnect before
enabling sync. A disconnected, paused or failed provider must leave the app usable.

## Motion-UI and Haze on the legacy build

The legacy [settings](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/settings.gradle.kts) use `includeBuild("motion")` for the
[Motion-UI submodule](https://github.com/INFORMATION89/Motion-UI/tree/25ffa862f503b482ed98671cd5eab66040f0d75f)
and the [catalog](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/gradle/libs.versions.toml) declares Haze 2.1.0. Reproduce the
legacy reference from its existing pins. The fresh rebuild has no Motion-UI prerequisite.
See [DEPENDENCIES.md](DEPENDENCIES.md) for Compose-first research and the optional Haze evaluation.
