# Solstice — current handoff

**Snapshot:** 2026-11-28  
**Scope:** Solstice Android application only.

## Current repository state

- `main` is at `58109ef7a739a37b2d9aa6b2c4852703cd60c21b` (PR #24 merge commit).
- PR #23, the privacy audit documentation follow-up, is merged. PR #24, the canvas notes and screenshots, is also merged. Both were documentation-only; neither changed app runtime behavior.
- PR #24's Build workflow completed successfully on its head commit. Formatting, selected module/app unit tests, and the `basicDebug` build passed. The test signing key was unavailable, so the profile build and testing pre-release were skipped.
- There are no open pull requests as of this handoff snapshot.

## Audit findings confirmed 2026-11-28

1. **MET Norway coordinates — confirmed terms mismatch.** The active `basic` source set includes MET Norway. Its four coordinate-bearing API operations receive raw `Location.latitude` / `longitude` values. The current-location store rounds to six decimals; saved locations retain their stored precision. MET's current terms require no more than four decimal places. Apply provider-specific truncation at the MET request boundary; do not globally reduce Solstice's stored precision.
2. **MET request caching — not yet verified.** The shared OkHttp cache is 50 MiB and standard HTTP caching is enabled, but no real MET response headers were captured. Verify `Expires`, `Last-Modified`, and actual request intervals against current MET requirements.
3. **`READ_PROVIDER` disclosure — confirmed defect.** The exported provider is protected by the app-specific dangerous read permission, but its label and description still identify Breezy Weather and describe the data imprecisely. The provider has no additional in-code package allowlist. Replace the copy only after owner approval, then test grant/denial with a separate app.
4. **Android backup — source-level behavior confirmed, device behavior open.** The main manifest omits explicit backup attributes/rules; `tools:ignore="AllowBackup"` only suppresses lint. SharedPreferences and the SQLDelight database are eligible under Android defaults. Merged-manifest and backup/restore tests remain open.
5. **Current-location deletion — incomplete.** `CurrentLocationStore` is separate from SQLDelight. The refresh path updates it, but all clear/reset call sites and the complete deletion lifecycle have not been exhaustively traced.
6. **License packaging — artifact gap identified.** The inspected `basicDebug` APK has a 201-entry AboutLibraries inventory and bundled `META-INF/COPYRIGHT` / `META-INF/NOTICE.md`, but no standalone root license files or embedded LGPL/GPL text. This needs artifact-level review and qualified legal assessment before release; do not claim compliance from the dependency inventory alone.
7. **Audit scope remains partial.** Provider-by-provider request payloads and policies, all permission-to-feature mappings, transitive diagnostics/analytics, app-to-app receiver behavior, and physical-device tests are still open.

Detailed evidence and remaining checklist: [PRIVACY_DATA_MAP.md](PRIVACY_DATA_MAP.md).

## Additional geocoding findings — 2026-11-28

- Correction to the initial interim note: GeoNames is not the only location-search source. Open-Meteo and Nominatim also implement `LocationSearchSource` and are included in `SourceManager.sourceList`. The build default is Open-Meteo (`DEFAULT_LOCATION_SEARCH_SOURCE`, unless overridden locally); GeoNames and Nominatim are alternate sources.
- Open-Meteo sends the query, result count, and locale language code. Nominatim sends the query, Accept-Language, result limit, and app User-Agent. GeoNames sends query, fuzzy threshold, result limit, configured username, and response style; the locale is used locally and is not sent to GeoNames.
- GeoNames' source stub has an empty privacy-policy URL, which excludes it from the in-app policy list. Its official service pages provide terms and attribution guidance, but the audit did not identify an authoritative privacy/retention statement.
- Reverse geocoding selects Android Geocoder where available in the non-freenet flavor, otherwise Nominatim, for the normal preset path. The build-level fallback source defaults to Natural Earth; on remote/device geocoder failure, Solstice uses Natural Earth's bundled country-boundary data locally. Android Geocoder may use a network backend depending on device/OS.
- The public notice currently describes GeoNames as the location-search source, implies GeoNames receives locale parameters, and omits Natural Earth as an offline reverse-geocoding fallback. It should also qualify Android Geocoder's potential network behavior. These public-copy corrections remain pending owner review.
- Findings are documented in the internal evidence map. No runtime behavior or public privacy copy was changed.

## Additional findings — provider policies, credentials, and permissions

- The in-app provider-policy list filters to HTTP(S) `privacyPolicyUrl` values. GeoNames, MET Norway, and IP.SB have no source policy URL; FPAS points to Terms of Service rather than a privacy notice. The root notice links IP.SB separately, but these omissions/mismatches need owner review.
- MET's API terms say direct requests expose IP addresses and requested coordinates in access logs stored in Oslo. NWS's published website privacy policy describes request metadata logging and says logs may be preserved indefinitely. OpenWeather's published privacy policy says it does not collect/store API request parameters or IP/User-Agent. IP.SB's policy describes IP and request-metadata processing with short-lived operational logs but no fixed retention period. These are provider statements, not independently verified server behavior.
- User-entered OpenWeather, Pirate Weather, and ECCC API keys are stored in source-specific SharedPreferences via `ConfigStore`; these are private app files but not encrypted by this code. Because SharedPreferences are eligible for Android Auto Backup under the current manifest defaults, these keys may be included in backup/device transfer. Actual restore behavior is untested; the backup/credential decision remains open.
- The manifest permission map is now documented. `SET_ALARM`, `EXPAND_STATUS_BAR`, and `ACCESS_WIFI_STATE` remain unmapped pending merged-manifest and transitive-library checks. Debug builds enable HTTP BODY logging; release/profile are non-debuggable and use no HTTP body logging. No direct analytics/crash SDK declaration was found in the version catalog, but transitive review remains open.
- No runtime behavior, permission declarations, backup policy, credentials, or public privacy copy were changed.

## Remaining work — priority order

1. Add and test MET-specific coordinate truncation for all four MET endpoints; capture actual MET response headers and verify cache behavior.
2. Trace all `CurrentLocationStore.clearCurrentLocation()` callers, saved-place removal, and full reset flows; verify whether location-specific cached responses need deletion.
3. Inspect merged manifests for every shipped flavor/build type and test cloud backup/device transfer, especially source-specific API-key preferences. Decide credential backup behavior before changing backup rules.
4. Resolve provider policy-link gaps and review every active provider's exact request payload, terms/privacy policy, retention, attribution, regional coverage, custom endpoints, and refresh behavior.
5. Map every Android permission and exported component to its actual UI, background worker, and data disclosure. Resolve the stale `READ_PROVIDER` prompt after owner-approved wording.
6. Complete the transitive dependency/runtime diagnostics audit, including release variants, error-log export, debug-only HTTP logging, analytics/crash SDKs, and automatic uploads.
7. Resolve license and source/relink obligations against actual release APK/AAB artifacts and the root modified LGPL terms.
8. Complete physical-device, TalkBack, visual, large-text, and performance checks. These remain **NOT TESTED** by repository inspection or CI.

## Known boundaries

- Meridian remains independent; Solstice must not introduce an unapproved Meridian integration.
- Motion-UI is independently maintained. Solstice documents only its pinned consumer contract.
- Root `PRIVACY.md` is Solstice-specific, but the evidence audit remains partial. Do not broaden public claims beyond verified behavior.
- No new provider, telemetry, analytics, monetization, or product behavior is authorized by this audit.
- Solstice is currently a non-commercial project; monetization remains outside the current product scope.

## Working method

Keep related documentation changes atomic, avoid small PRs and unnecessary CI runs, and do not alter runtime privacy/security behavior or publish releases without explicit authorization. Branch protection requires changes to `main` through pull requests.

---

Made by ChatGPT
