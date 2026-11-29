# Solstice privacy and data-flow map

**Status:** Internal technical audit; partial code-backed findings  
**Reviewed:** 2026-11-28  
**Internal evidence map; not a public notice or legal opinion.** This document records implementation paths inspected so far. The public Solstice notice is in the repository root `PRIVACY.md`; this internal map does not establish that provider behavior, dependency instrumentation, retention, build variants, or legal obligations have been fully reviewed.

## 1. Relationship to the public notice

The root `PRIVACY.md` is now a Solstice-owned notice based on the findings below. This map remains the technical evidence record and is intentionally more cautious and detailed. It is not a legal opinion or proof that every dependency, build variant, device service, and retention path has been audited.

Do not broaden public claims beyond the code paths and provider behavior actually verified. In particular, do not claim that no personal data is processed or that all data stays on-device.

## 2. Location acquisition and geocoding

### Android native location

- Code: `app/src/main/kotlin/org/breezyweather/sources/android/AndroidLocationService.kt`.
- Uses Android `LocationManager`, preferring Fused Location Provider where available, then network/GPS/passive providers as appropriate.
- Requires coarse or fine Android location permission. Uses a balanced-accuracy location request and can fall back to the last known location.
- The app receives latitude/longitude from Android. The app code does not itself send a network request in this service; Android's chosen location provider or device services may have their own data handling, which varies by device/vendor and is not controlled by Solstice.
- The manifest declares coarse, fine, and `ACCESS_BACKGROUND_LOCATION`. `AndroidLocationService.permissions` exposes only coarse/fine for the location source. The separate background permission is user-controlled in **Settings → Location**: the screen shows a distinct background-access row after foreground location permission is granted and requests `ACCESS_BACKGROUND_LOCATION` only when the person selects it. Its rationale says this allows scheduled refresh to use the most recent location known by Android; without it, background refresh uses the most recent coordinates obtained in the foreground, which may be outdated.
- `WeatherUpdateJob` calls `RefreshHelper.updateCurrentCoordinates(context, true)` when its update set includes the current-position location. `RefreshHelper` refuses to acquire a new background location unless `ACCESS_BACKGROUND_LOCATION` is granted. The inspected `AndroidLocationService` requests balanced-accuracy updates and removes the listener after the first result; if no new fix arrives in its request window, it falls back to the last known location. This is a scheduled refresh path, not evidence of continuous location tracking.

### IP.SB IP-derived location

- Code: `app/src/src_nonfreenet/org/breezyweather/sources/ipsb/IpSbLocationService.kt` and `IpSbLocationApi.kt`.
- Endpoint: `https://api.ip.sb/geoip`; provider privacy link in code: [IP.SB Privacy Policy](https://ip.sb/privacy-policy/).
- If a person selects this location source, the HTTP request exposes the network's public IP address to IP.SB. The service returns an approximate IP-derived location, which Solstice converts to latitude/longitude.
- This is an alternative location source, not evidence that Solstice uploads GPS coordinates to IP.SB. Keep the distinction explicit in the public notice.
- Verify whether IP.SB appears in every distributed flavor and how it is presented in the location-source chooser before publishing final wording.

### Location search

- `SourceManager.sourceList` aggregates the dedicated location-search list, reverse-geocoding list, and weather-source lists. Since Open-Meteo and Nominatim also implement `LocationSearchSource`, they are included alongside GeoNames in `getLocationSearchSources()`.
- The build default is `BuildConfig.DEFAULT_LOCATION_SEARCH_SOURCE`, set from `breezy.source.default_location_search` when provided and otherwise defaulting to `openmeteo` in `app/build.gradle.kts`. The user can change the search source; the last selection is stored locally.
- Open-Meteo search code: `app/src/main/kotlin/org/breezyweather/sources/openmeteo/OpenMeteoService.kt`. It sends the entered place name, a 20-result limit, and the device locale language code to the configured Open-Meteo geocoding instance. Its source stub links to [Open-Meteo Terms & Privacy](https://open-meteo.com/en/terms#privacy).
- Nominatim search code: `app/src/main/kotlin/org/breezyweather/sources/nominatim/NominatimService.kt`. It sends the entered query, a 20-result limit, Accept-Language, and the app User-Agent to the configured Nominatim instance. Its source stub links to the [OpenStreetMap Foundation Privacy Policy](https://osmfoundation.org/wiki/Privacy_Policy/).
- GeoNames search code: `app/src/src_nonfreenet/org/breezyweather/sources/geonames/GeoNamesService.kt`. It sends the query, fuzzy threshold, result limit, configured username, and response style. The locale-derived language code is used locally when converting results and is not sent as a GeoNames request parameter in the inspected implementation. Its source stub has an empty `privacyPolicyUrl`, so the in-app provider-policy list omits it.
- The root public notice currently says location search uses GeoNames. That is not the default supported by the checked build configuration: Open-Meteo is the default, with GeoNames and Nominatim available as alternate search sources in builds where configured/available. The notice also incorrectly suggests locale parameters are sent to GeoNames. Correct the public notice only after owner review.
- GeoNames official terms document CC BY attribution and service-credit limits (10,000/day per application and 1,000/hour). No authoritative privacy/retention statement was identified in the inspected provider documentation. Do not substitute the unrelated `geonames.com` domain for the GeoNames web service at `geonames.org`. References: [GeoNames web services](https://www.geonames.org/export/web-services.html) and [GeoNames terms](https://www.geonames.org/export/).

### Reverse geocoding

- Candidate services registered by `SourceManager`: Natural Earth, Android Geocoder, and Nominatim.
- `BuildConfig.DEFAULT_GEOCODING_SOURCE` is configured from `breezy.source.default_geocoding`, defaulting to `naturalearth` in `app/build.gradle.kts` when no local override is provided.
- For a location that needs a fresh geocode, `SourceManager.getDefaultSourceForFeature(REVERSE_GEOCODING)` prefers Android Geocoder in the non-freenet flavor when `Geocoder.isPresent()`; otherwise it selects Nominatim. This is assigned to current-position/newly preset locations when the default preset path applies.
- `RefreshHelper` uses the location's selected `reverseGeocodingSource` or falls back to `BuildConfig.DEFAULT_GEOCODING_SOURCE`. If the selected remote/device geocoder fails, it attempts the configured default source as an offline fallback. With the repository's default configuration, that fallback is Natural Earth.
- Natural Earth code: `app/src/main/kotlin/org/breezyweather/sources/naturalearth/NaturalEarthService.kt`. It tests coordinates against bundled country-boundary GeoJSON and returns country-level information locally; it does not make an HTTP request. Natural Earth data is public domain: [Natural Earth terms](https://www.naturalearthdata.com/about/terms-of-use/).
- Android's official `Geocoder` API documentation explicitly warns that its implementation may hit the network. The actual backend is supplied by the device/OS implementation and is not identified or controlled by Solstice. Do not describe this path as guaranteed on-device/offline. Reference: [Android Geocoder API](https://developer.android.com/reference/android/location/Geocoder).
- Nominatim reverse lookup sends latitude, longitude, locale/language, and a User-Agent to the configured Nominatim instance. Privacy link in code: [OpenStreetMap Foundation Privacy Policy](https://osmfoundation.org/wiki/Privacy_Policy/).
- The root public notice correctly names Android Geocoder and Nominatim as possible reverse-geocoding services but omits the Natural Earth offline fallback and should clarify that Android Geocoder may use a network backend. Correct public copy only after owner review.

### Geocoding source selection and disclosure — verified 2026-11-28

- The initial 2026-11-28 interim note that GeoNames alone was the location-search source was incomplete. `SourceManager.sourceList` aggregates the location-search, reverse-geocoding, and weather-source lists; Open-Meteo and Nominatim also implement `LocationSearchSource`. The default search source is Open-Meteo unless overridden by local build configuration; GeoNames and Nominatim are alternatives.
- Open-Meteo search sends the entered query, count, and locale language code. Nominatim search sends the entered query, Accept-Language, limit, and app User-Agent. GeoNames sends query, fuzzy threshold, max rows, configured username, and style; locale is used only for local result conversion. The root privacy notice's current GeoNames-only description and claim that GeoNames receives language/locale parameters need correction after owner review.
- GeoNames has an empty `privacyPolicyUrl` in its source stub, so the in-app policy list omits it. The official GeoNames service pages document attribution and usage limits, but the reviewed provider documentation did not establish a privacy-policy/retention statement. Do not use the unrelated `geonames.com` site as the provider's privacy source.
- Reverse-geocoding behavior is more nuanced than a single default. `SourceManager.getDefaultSourceForFeature(REVERSE_GEOCODING)` selects Android Geocoder where available in the non-freenet flavor, otherwise Nominatim. The build-level `DEFAULT_GEOCODING_SOURCE` defaults to Natural Earth and is used as an offline fallback when the selected geocoder fails; local build configuration may override it.
- Natural Earth is genuinely local in the inspected code: it checks coordinates against bundled GeoJSON and returns country-level data. Android's Geocoder API warns that its implementation may hit the network, and the backend is device/OS-dependent. The public notice should include the Natural Earth fallback and qualify Android Geocoder's potential network behavior after owner review.
- Official references: [GeoNames web services](https://www.geonames.org/export/web-services.html), [GeoNames terms](https://www.geonames.org/export/), [Open-Meteo Terms & Privacy](https://open-meteo.com/en/terms#privacy), [Android Geocoder API](https://developer.android.com/reference/android/location/Geocoder), and [Natural Earth terms](https://www.naturalearthdata.com/about/terms-of-use/).
- These are source-level findings. No live requests were sent, and no device-specific Geocoder backend was tested.

## 3. Weather, air-quality, pollen, and alert providers

The current `SourceManager` source lists include:

- Worldwide/configurable feature sources: Open-Meteo, FOSS Public Alert Server (FPAS), MET Norway, NCEI, OpenWeather, Pirate Weather, and WMO Severe Weather.
- Regional/national sources: Environment and Climate Change Canada (ECCC) and the US National Weather Service (NWS).
- AccuWeather is injected in the source manager but explicitly excluded from the active worldwide and national chooser lists by a Solstice comment. Do not describe it as an active available source without rechecking the actual shipped build and settings.
- Defaults in the inspected Solstice code use Open-Meteo for ordinary weather features where supported and WMO Severe Weather for official alerts. Source selection can vary by feature, region, user configuration, and flavor.

For external weather requests, providers receive the request fields needed for the selected feature. This generally includes place coordinates or provider-specific location identifiers and requested forecast variables/time windows. Each HTTP request also exposes normal network metadata such as the request IP. Exact request fields, provider-side retention, logs, and onward sharing have not yet been audited endpoint by endpoint. The public notice must link to the relevant provider policies and must not imply Solstice controls provider retention.

Do not infer that all providers run for every refresh. The app uses per-feature source selection and availability/coverage checks.

### Provider privacy links and server-side logging — source/policy review 2026-11-28

- `PrivacyPolicyActivity` lists only HTTP sources whose `privacyPolicyUrl` begins with `http`. Its visible list varies by flavor and active source configuration; a link in this screen is not proof that the linked document governs the exact API endpoint used by Solstice.
- **Confirmed link gaps/mismatches:** GeoNames sets an empty `privacyPolicyUrl` and is omitted from the in-app list. FPAS sets its `privacyPolicyUrl` to a page titled Terms of Service, so the screen titled “Privacy policy” presents terms rather than a privacy notice. In the `basic`/non-freenet flavor, MET Norway and IP.SB set privacy URLs and can appear in the list; their freenet stubs leave those URLs empty. The earlier interim note that MET and IP.SB had no links in all builds was incorrect.
- **Scope caveats:** ECCC's source link points to the WeatherCAN mobile-app privacy statement, not a clearly API-specific notice for third-party clients. NCEI and NWS link website privacy statements; WMO links the WMO website notice while its severe-weather API host is `severeweather.wmo.int`. These links are useful starting points but do not clearly establish API-specific retention or processing for Solstice's requests. Pirate Weather's linked APIable privacy page rendered as a JavaScript shell in this review, so its current policy content could not be verified from the retrieved page.
- **Open-Meteo:** its API privacy statement says webserver logs can include IP addresses and request URLs, may contain geographic coordinates, and are deleted after 90 days; it states IP addresses are not linked to an individual's identity. The free API is for non-commercial use, consistent with the current Solstice notice; recheck the license/plan before any commercial distribution. Reference: [Open-Meteo Terms & Privacy](https://open-meteo.com/en/terms#privacy).
- **MET Norway:** its API Terms say direct API requests expose the caller IP and any requested geocoordinates to MET logs, and that API access logs are stored in MET's Oslo data center. MET's privacy statement describes traffic logs, including IP addresses, and possible anonymized sharing with Norwegian authorities for security. Do not infer a 90-day API-log retention period from general website wording unless MET explicitly applies it to API logs. References: [API Terms](https://docs.api.met.no/doc/TermsOfService.html) and [MET privacy statement](https://www.met.no/en/About-us/Privacy).
- **NWS:** the published NWS privacy statement says web requests can log originating IP, browser/OS, referrer, requested object, completion status, and timestamps; it says logs may be preserved indefinitely for operational/security purposes. The statement describes NWS websites, so retain that scope caveat when describing `api.weather.gov` traffic. Reference: [NWS Privacy Policy](https://www.weather.gov/privacy).
- **OpenWeather:** its published privacy policy states it does not collect or store API request parameters (including locations), IP addresses, User-Agent, or other API request parameters. The app still sends coordinates and an API key in its request; distinguish transmission to the service from the provider's stated storage practice. Reference: [OpenWeather Privacy Policy](https://openweather.co.uk/privacy-policy).
- **IP.SB:** its current privacy policy says it receives the caller IP and standard request metadata, including User-Agent and requested URL, and keeps short-lived operational logs without specifying a fixed retention period. Its `/geoip` endpoint derives an approximate location from the caller's public IP; this is not a GPS upload. Reference: [IP.SB Privacy Policy](https://ip.sb/privacy-policy/).
- **Nominatim:** the in-app privacy URL points to the OSM Foundation privacy policy. The public Nominatim usage policy additionally requires a valid identifying User-Agent/Referer, visible attribution, a maximum of one request per second per application, caching where applicable, and no autocomplete; it asks clients not to submit personal or confidential material. Solstice's search UI calls the service on explicit search submission (not each keystroke), supplies a Solstice User-Agent and locale, and displays source attribution. No explicit per-app rate limiter or response-cache verification was found; the shared OkHttp cache exists, but actual response headers were not captured. Solstice permits changing the Nominatim instance without an app update, which supports the policy's service-switch requirement. References: [Nominatim Usage Policy](https://operations.osmfoundation.org/policies/nominatim/) and [OSMF Privacy Policy](https://osmfoundation.org/wiki/Privacy_Policy).
- **GeoNames and FPAS:** the official GeoNames service pages document attribution and usage limits but did not establish a privacy/retention statement in this review. FPAS's linked page is its Terms of Service, not a privacy notice.
- **Custom instances:** Open-Meteo, Nominatim, FPAS, and Pirate Weather allow the user to configure an instance URL. The shared URL validator requires HTTPS, but the in-app privacy link remains the default provider's link; when a custom host is configured, that host receives the request and its own policy may apply. The privacy UI and public notice should make that distinction clear.
- **Pirate Weather credentials:** its official API documentation describes the key as secret and supports sending it in an `apikey` request header with a dummy path key. Solstice currently puts the actual user key in the URL path. Prefer the documented header form to reduce key exposure in URLs and debug logs, subject to a tested implementation. Reference: [Pirate Weather API request documentation](https://docs.pirateweather.net/en/latest/API/).
- The AccuWeather service implementation remains in the source tree but is explicitly not added to `SourceManager.sourceList`; it is dormant and is not an active recipient in the reviewed build. Re-review its policy/key handling before re-enabling it.
- No live provider request was sent. These are source and published-policy checks, not independent verification of server behavior.

### MET Norway request conformance — verified 2026-11-28

- The `basic` build includes `app/src/src_nonfreenet/.../MetNoService.kt`; the `freenet` build substitutes a non-network stub. `SourceManager` registers MET Norway among the worldwide weather sources in the active non-free source set.
- `MetNoApi` defines four coordinate-bearing operations: Locationforecast, Nowcast, Air Quality, and MetAlerts. `MetNoService.requestWeather()` passes `location.latitude` and `location.longitude` directly to all four operations without provider-specific truncation.
- `RefreshHelper.updateCurrentCoordinates()` rounds the current-location fix to six decimal places before storing it. Saved-place coordinates are persisted separately in SQLDelight. Neither path enforces MET Norway's maximum of four decimal places at the MET request boundary. This is a confirmed source-level terms mismatch whenever a selected location has more than four decimal places.
- Required remediation is source-specific: truncate coordinates to at most four decimals for every MET Norway request. Do not reduce the precision of Solstice's stored coordinates globally; other providers may need different precision.
- The MET User-Agent is built as app brand/version plus `BuildConfig.REPORT_ISSUE`. Solstice config points that field to its GitHub Issues page. The request is identifiable, but the current Terms require contact information; the project owner should confirm that the issue-tracker URL is an adequate contact route or supply a dedicated contact address. No request was sent during this audit.
- The shared OkHttp client has a 50 MiB cache and no MET-specific request policy. OkHttp's standard cache can honor response freshness and validators, but actual MET response headers and observed request intervals were not captured. Compliance with MET's current `Expires` / `If-Modified-Since` rules therefore remains unverified. The app's default background refresh interval is 90 minutes; actual MET network traffic depends on the server cache headers and cache behavior.
- Current official requirements: [MET Weather API Terms of Service](https://docs.api.met.no/doc/TermsOfService.html) (revised 2026-11-05), [Locationforecast FAQ](https://api.met.no/doc/locationforecast/FAQ), and [Locationforecast documentation](https://api.met.no/weatherapi/locationforecast/2.0/documentation). The terms require no more than four decimal places, require honoring `Expires` and `Last-Modified` caching information, and prohibit repeating identical Locationforecast requests more frequently than 30 minutes in the Nordic area or three hours elsewhere.

## 4. Optional app update check

- User preference: `SettingsManager.isAppUpdateCheckEnabled` defaults to `false`.
- Code: `SettingsManager.kt`, `AppUpdateChecker.kt`, `GetApplicationRelease.kt`, and `ReleaseService.kt`.
- When enabled in a supported build, the app requests the latest release from the configured GitHub repository through `https://api.github.com/`. The request exposes ordinary HTTP metadata (including the network IP and request headers) to GitHub.
- The installed version name is passed into the local comparison logic after the latest release is fetched. The reviewed request endpoint is the latest-release endpoint; the exact User-Agent/headers need a separate network-client configuration check before claiming precisely what version/device information is or is not transmitted.
- The background `WeatherUpdateJob` invokes the checker after a weather-update attempt when the feature is supported and the user has enabled the setting. `GetApplicationRelease` throttles successful checks to at most once every 24 hours unless `forceCheck` is true; the timestamp is stored locally after the GitHub request succeeds. Other forced/manual caller paths and per-flavor feature availability still need a complete call-site review.
- The request is a GET to `https://api.github.com/repos/{org}/{repository}/releases/latest`. The reviewed request code does not put the installed app version, device model, or location in the URL or request body; ordinary network metadata and standard HTTP headers still reach GitHub. The update check uses the shared OkHttp client.

## 5. Local app-to-app data sharing

These features are distinct from remote telemetry and are enabled only for configured receiving applications.

### Gadgetbridge weather broadcast

- Code: `app/src/main/kotlin/org/breezyweather/sources/gadgetbridge/GadgetbridgeService.kt`.
- Action: `nodomain.freeyourgadget.gadgetbridge.ACTION_GENERIC_WEATHER`.
- The receiver packages selected in **Settings → Modules → Data sharing** can receive a weather payload. The inspected payload includes saved place names, latitude/longitude, current weather, forecast data, and related available weather fields such as air quality.
- Only choose a receiving app that the person trusts. The receiver controls its own subsequent processing, synchronization, and retention.

### Location update notifier

- Code: `app/src/main/kotlin/org/breezyweather/sources/breezyupdatenotifier/BreezyUpdateNotifierService.kt`.
- Action: `${applicationId}.ACTION_UPDATE_NOTIFIER`.
- Configured receiver packages can receive updated and all saved location IDs. This notifier payload is not the full weather payload.

### Read-only weather ContentProvider

- Code: `app/src/main/kotlin/org/breezyweather/background/provider/WeatherContentProvider.kt`.
- Manifest declares the provider `android:exported="true"`, protected by `android:readPermission="${applicationId}.READ_PROVIDER"`. The corresponding custom permission is `protectionLevel="dangerous"`.
- The provider can return saved places including precise latitude/longitude, current-place indicator, timezone and place labels, and weather data (including current/hourly/daily/minutely weather and other available features).
- The inspected provider's `isAllowedPackage()` method currently returns `true`; the access boundary is therefore the manifest's Android read permission, not a second in-code package allowlist. Keep the permission intact and make its Android permission prompt accurately disclose the data exposed.
- The permission label and description strings still say "Breezy Weather". They need a separate Solstice-specific copy/security review before users are asked to grant the permission.
- Verified resource values in `app/src/main/res/values/strings.xml`: label is "Read Breezy Weather data"; description says "get weather information from Breezy Weather" and explicitly mentions location coordinates. The manifest declares the permission as `dangerous` and the provider as exported with that `readPermission`. `WeatherContentProvider.isAllowedPackage()` currently returns `true`, so there is no second in-code package allowlist; Android's permission grant is the effective access boundary.
- Treat the stale wording as a privacy disclosure defect, not cosmetic rebranding. The replacement must clearly say that another app can read saved locations (including precise coordinates) and weather data. Copy changes remain subject to the project's owner-approval rule; no runtime strings were changed in this audit.
- This mechanism is local Android app-to-app access, not a Solstice-hosted cloud API.
- `PrivacyPolicyActivity.kt` dynamically lists privacy-policy URLs for HTTP weather sources returned by `SourceManager.getHttpSources()` and can show the configured app privacy URL. This provider-link list does not by itself validate every statement in the Solstice-owned root `PRIVACY.md`; public wording must remain limited to reviewed behavior.

## 6. Local storage, cache, backup, and deletion

### Saved locations and dependent weather data

- `CurrentLocationStore` stores the last known latitude, longitude, and successful-refresh timestamp in a private `SharedPreferences` store named `current_location`. `clearCurrentLocation()` resets those values. The store is separate from SQLDelight, so deleting a location row does not itself clear these preferences; all call sites and reset flows that should clear them still need a complete trace.
- The SQLDelight database is opened as `breezyweather.db` through `AndroidSqliteDriver`. Its `locations` table contains coordinates, place labels, and source selections.
- All seven location-dependent tables inspected declare foreign keys to `locations(formatted_id)` with `ON DELETE CASCADE`: `weathers`, `location_parameters`, `alerts`, `dailys`, `hourlys`, `minutelys`, and `normals`. `DbModule` explicitly enables SQLite foreign-key enforcement on open. Therefore a location-row deletion cascades to these seven tables when the database is opened through the configured driver.
- `LocationRepository.delete()` deletes one location row; `deleteAll()` deletes all location rows; and `addAll()` removes rows absent from the supplied location list inside a transaction. These database operations cover the seven dependent tables through the cascades. They do not prove that the separate `current_location` preferences or HTTP cache are cleared.
- A full app reset path and every caller of `CurrentLocationStore.clearCurrentLocation()` have not yet been exhaustively traced. Do not describe user deletion/reset as complete until those paths are verified.
- **Permission revocation behavior:** `RefreshHelper.updateCurrentCoordinates()` returns permission errors without clearing `CurrentLocationStore`. Both the foreground refresh path in `MainActivityViewModel` and `WeatherUpdateJob` then call `getLocation()`; if the stored current coordinates remain usable, they continue to request weather for those last-known coordinates. The background worker reports the permission error only when the location is no longer usable. Thus revoking foreground/background location permission stops fresh location acquisition but does not erase the stored coordinate or necessarily stop forecast requests for it. The last current-position row's explicit deletion clears the separate store. The public notice should explain this, or the product owner should decide whether revocation should clear the current-location record.
- `MainActivityViewModel.deleteAllLocations()` deletes database rows but does not clear `CurrentLocationStore`; no caller was found in the main UI/settings files inspected, so treat this as a latent helper issue rather than a confirmed user-accessible deletion defect. `emptyLocationListFake()` is used to hide the list for license-compliance UI and does not delete saved data.
- Individual location deletion does not evict the shared HTTP cache. Cacheable responses may remain until normal HTTP expiry or cache eviction; the cache is private app cache storage and excluded from Android Auto Backup.

### HTTP cache

- The singleton OkHttp client stores its HTTP cache at `cacheDir/http_cache`, with a 50 MiB maximum. OkHttp's HTTP cache follows HTTP cacheability and freshness directives from responses; the configured size is an upper bound, not a fixed retention period.
- Android's app-specific cache directory is private to the app, excluded from Auto Backup, removed on uninstall, and may be evicted by Android when storage is low. These system behaviors do not replace app-managed cleanup.
- The reviewed client setup does not attach the cache to a location-deletion lifecycle or define a location-specific eviction policy. Deleting a saved place from SQLDelight therefore does not, by itself, prove that related cached responses are purged. Only responses eligible for HTTP caching are affected; actual provider response headers and cache contents still need endpoint-level verification.
- No fixed application-level retention duration has been established for this cache. Do not describe 50 MiB as a time-based retention limit.

### Android backup and restore

- The app targets Android API 37. Its merged source manifest does not set `android:allowBackup`, `android:fullBackupContent`, or `android:dataExtractionRules`, and no backup-rules XML was found in the app resource tree.
- For apps targeting API 23 or higher, Android Auto Backup is enabled by default when `android:allowBackup` is omitted. Its default included data classes cover private SharedPreferences and databases; cache directories are excluded. On the inspected configuration, `current_location` preferences and `breezyweather.db` are therefore eligible for Auto Backup unless overridden by a manifest overlay, device policy, or platform behavior.
- This is a source/configuration finding, not a successful backup-and-restore test. Cloud backup and device-to-device transfer behavior can differ by Android version and device manufacturer. Verify the merged manifests for every shipped variant and test backup/restore before making stronger claims.
- The main manifest also contains `tools:ignore="AllowBackup"`; this suppresses the lint warning and does not disable Android backup. No explicit backup policy was found in the main, debug, or profile source manifests, and no backup-rule XML was present in the repository tree reviewed.
- Android references: [Auto Backup](https://developer.android.com/identity/data/autobackup) and [app-specific storage](https://developer.android.com/training/data-storage/app-specific).

### User-configured provider credentials — verified source/configuration finding

- `SourceConfigStore` delegates to `ConfigStore`, which stores values in ordinary Android `SharedPreferences` using `Context.MODE_PRIVATE`. The inspected OpenWeather, Pirate Weather, and ECCC settings save user-entered API keys as the `apikey` string in those source-specific preferences. No encrypted-preferences or Android Keystore layer was identified in these code paths or the direct version catalog.
- These are private app files under Android's app sandbox, but `MODE_PRIVATE` is access control, not encryption. Because the app has no explicit backup exclusion/rules and Android Auto Backup defaults include SharedPreferences, user-entered provider keys are eligible for Android backup/device transfer under the platform's applicable behavior. Actual restore behavior has not been tested.
- Build-time provider key values are read from untracked `local.properties` and emitted as `BuildConfig` constants when supplied. The committed root `gradle.properties` does not contain provider API key values. Any non-empty build-time key should be checked in the actual distributed APK/AAB because compiled constants can be extracted from an artifact.
- This creates a product/privacy decision: determine whether user-entered API credentials should be backed up/transferred, excluded from backup, or moved to a deliberate secure-storage design. Do not change backup rules or credential behavior without owner approval; consider migration and restore semantics before choosing encryption.

## 7. Android permissions and exported components

### Manifest permission map — source-level review 2026-11-28

- `INTERNET` supports provider, geocoding, and update-check HTTP requests; `ACCESS_NETWORK_STATE` supports connectivity checks. `ACCESS_WIFI_STATE` is declared but no direct source call site was identified in the reviewed app code.
- `ACCESS_COARSE_LOCATION` and `ACCESS_FINE_LOCATION` support Android location acquisition. `ACCESS_BACKGROUND_LOCATION` is separately requested through the Location settings screen only after the person chooses the background-access row; the worker uses it to obtain a fresh background location fix.
- `POST_NOTIFICATIONS` gates notification features on supported Android versions and is requested through the notification settings flow.
- `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_DATA_SYNC` support the WorkManager weather-update foreground notification. The manifest also declares `FOREGROUND_SERVICE_SPECIAL_USE` for the Quick Settings tile service, whose manifest entry is protected by `android.permission.BIND_QUICK_SETTINGS_TILE` and declares the `tile` special-use subtype.
- `RECEIVE_BOOT_COMPLETED` starts the exported `BootReceiver` on system boot; the inspected receiver only queries WorkManager's enqueued work to help scheduled work survive OEM behavior. It does not read or transmit location data in that receiver.
- `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` is used only when a person taps the battery-optimization troubleshooting row; the app opens Android's system request screen. It is not silently granted by the app.
- `READ_EXTERNAL_STORAGE` is capped at API 32 and is requested by widget configuration code when reading the current wallpaper for a preview. No upload of that wallpaper was found in the inspected path.
- `com.android.alarm.permission.SET_ALARM` and `android.permission.EXPAND_STATUS_BAR` are declared, but no direct in-repository call sites were identified in the reviewed code. Keep them as **unmapped**, not confirmed vulnerabilities; verify merged manifests and transitive library needs before considering removal.
- The main activity is exported for launcher, app-specific navigation, and `geo:` intents; SettingsActivity is exported for Android's application-preferences action. Widget configuration activities and AppWidget receivers are exported for Android's widget framework. The Quick Settings tile is exported but guarded by the system's `BIND_QUICK_SETTINGS_TILE` permission. BootReceiver is exported for the system boot action. `NotificationReceiver` and FileProvider are non-exported; FileProvider uses URI grants. AndroidX Startup provider is non-exported.
- The WeatherContentProvider is the notable user-data surface: it is exported and protected by the app-specific dangerous `READ_PROVIDER` permission. Its stale permission label/description and payload are documented in section 5; retain the access permission and fix the disclosure only after owner review.
- This is a source-manifest mapping, not a merged-manifest or device permission test. Reconcile every shipped flavor/build-type manifest and check library manifest merges before release.

## 8. Notifications and local diagnostic artifacts

- `WeatherUpdateNotifier.showProgressNotification()` explicitly sets `NotificationCompat.VISIBILITY_PUBLIC` and includes the city names of locations currently being updated in the expanded notification text. Android defines `VISIBILITY_PUBLIC` as showing the full notification on all lockscreens and during screen sharing. This can disclose saved/current place names to people viewing the lock screen or a shared screen when the notification is visible. Consider a private notification with a generic public version; no runtime change was made.
- `Notifications.getNotificationBuilder()` also marks alert and precipitation notifications public. The precipitation notification's subtext includes `location.getPlace()`, so it can disclose a saved place name on the lock screen. The forecast notifier also marks its notification public, but its inspected content contains forecast text rather than an explicit city name.
- Android reference: [Notification visibility and public versions](https://developer.android.com/reference/android/app/Notification#VISIBILITY_PUBLIC).
- On background refresh failures, `WeatherUpdateJob.writeErrorFile()` automatically creates `breezyweather_update_errors.txt` in app cache. The file contains place display names and error messages, not coordinates. The error notification opens the file in an external viewer using `ACTION_VIEW` and a read URI grant only after the person taps it; no automatic upload was found. This is distinct from the manual crash-log export described in section 9.
- These notification and file-sharing paths need user-facing disclosure review. No notification visibility or file behavior was changed.

## 9. Diagnostics and logs

The inspected `CrashLogUtils.dumpLogs()` path is user-initiated: it runs `logcat *:E -d -f` into a cache file, appends app version/flavor/commit, Android build, and device brand/manufacturer/name/model details, then exposes the file through a notification for the person to open/share. This is a local export path, not an automatic upload in the inspected implementation. Error-level logs may contain additional sensitive context if other code logs it; the person should be told to inspect the file before sharing.

The shared OkHttp logging interceptor is configured to log request/response bodies only when `BreezyWeather.instance.debugMode` is true, and to `NONE` otherwise. `debugMode` is true only when Android marks the application debuggable (`ApplicationInfo.FLAG_DEBUGGABLE`); configured `release` and `profile` builds are non-debuggable. Debug builds can therefore write full request/response details to local logcat. No sensitive-header or URL-key redaction is configured: ECCC sends its API key in an `x-api-key` header, OpenWeather sends `appid` in the query string, and Pirate Weather sends its actual API key in the URL path. The Pirate Weather docs support moving the key to an `apikey` header with a dummy path key; the current implementation does not. This is not an automatic upload, but real credentials should not be used in debuggable builds or shared logs. `CrashLogUtils` exports `logcat *:E`, not debug-level HTTP logs, though error-level stack traces may still contain sensitive context. The shared 50 MiB OkHttp disk cache may also persist URL metadata for cacheable requests; because some keys are in URLs, inspect actual response cacheability/cache metadata before making a stronger claim. A version-catalog scan found no obvious Firebase Analytics, Crashlytics, Sentry, Amplitude, Mixpanel, Segment, or Adjust direct dependency declarations; this is not a complete transitive dependency or runtime SDK audit.

Before making an absolute statement, scan the complete dependency graph, build variants, manifests, network interceptors, logging wrappers, and CI/release tooling for crash-reporting, analytics, telemetry, attribution, and automatic upload SDKs.

### CI artifact inspection — 2026-11-28

- The successful Build workflow for PR #24 ran on commit `9bd743d` and produced the `basicDebug` APK artifact. The workflow's test-signing key was unavailable, so the profile APK and testing pre-release were skipped. The workflow runs formatting, selected module/app unit tests, and `assembleBasicDebug`; it does not build the `release` variant or the `freenet` flavor.
- A downloaded `basicDebug` APK from the immediately preceding runtime baseline (`e55a638`) was inspected. PR #23 and PR #24 changed documentation only, so this artifact represents the same app source as the current main branch. Its generated `res/raw/aboutlibraries.json` contains 201 library records; every referenced license identifier has a matching license entry in that JSON. The APK also contains `META-INF/COPYRIGHT` and `META-INF/NOTICE.md`.
- The inspected APK contains no standalone `LICENSE`, `LICENSE_ADDITIONAL`, LGPL, or GPL license-text file. The AboutLibraries JSON contains license identifiers and URLs but no embedded license text. This does not by itself establish a legal violation, because obligations depend on the exact covered works and distribution model; it is a concrete packaging/compliance gap that needs a documented legal review and an artifact-level remediation decision before public release.
- The repository's root `LICENSE` is a modified LGPL-3.0 text with additional permissions, and `LICENSE_ADDITIONAL` adds trademark/origin conditions. The `DependenciesActivity` renders the generated dependency inventory, not the root license text. The `LicenseComplianceDialog` is an upstream-fork identity warning, not a license-copy delivery mechanism.
- This was a debug APK, not a signed release artifact. Recheck the actual `basicRelease` and `freenetRelease` APKs/AABs and their merged manifests before making release claims.

## 10. Consent, telemetry, and data contribution

Solstice's project rules require analytics/tracking/ads/social features to remain absent unless explicitly approved. Any future weather-error contribution or remote data sharing must be off by default, described separately from core operation, opt-in, revocable, and disclose the exact payload, purpose, recipient, retention, and data path before activation.

The code inspected in this pass did not establish an active remote forecast-error telemetry pipeline. Do not imply that the future opt-in contribution design is already implemented. Equally, do not use that absence as proof of "no data leaves the device": weather/geocoding/provider requests and local app-to-app sharing are active functionality.

## 11. Remaining evidence to complete the privacy review

- [x] Trace the background-location permission's user-facing request and scheduled-refresh call path: it is a separate, user-controlled permission in Settings → Location; the background worker requires it to acquire a fresh current-location fix.
- [x] Trace periodic refresh scheduling: WorkManager uses the configured interval (90 minutes by default in non-debug builds), requires network connectivity, and by default skips work when the battery is low. Android may defer execution.
- [x] Trace the optional update check's default, worker trigger, daily throttle, and GitHub endpoint. Complete enumeration of forced/manual callers and build-flavor support remains open.
- [x] Confirm that saved-location deletion cascades to all seven inspected dependent tables: weather, source parameters, alerts, daily, hourly, minutely, and normals.
- [x] Inspect source backup configuration: API 37 target, no explicit backup attributes/rules, and Android Auto Backup defaults make SharedPreferences and the SQLDelight database eligible while cacheDir is excluded.
- [ ] Verify merged manifests and backup/restore behavior for every shipped variant and supported device, including whether source-specific API-key preferences are backed up/restored.
- [ ] Decide whether revoking location permission should clear stored current coordinates or whether the UI/privacy notice should explicitly preserve and reuse last-known coordinates.
- [ ] Review public lock-screen visibility of background progress and precipitation notifications; decide whether sensitive location labels should be redacted.
- [ ] Trace every call site that clears the separate current-location preference store and verify deletion/reset behavior.
- [x] Inspect the shared OkHttp cache location, 50 MiB cap, HTTP cache semantics, Android cache-directory lifecycle, and absence of a location-deletion hook in the reviewed client setup.
- [ ] Inspect provider response headers/cache entries and trace all cache eviction/clear call sites.
- [x] Map declared manifest permissions to their apparent user-facing/background purpose; `SET_ALARM`, `EXPAND_STATUS_BAR`, and `ACCESS_WIFI_STATE` remain unmapped pending merged-manifest/transitive-library verification.
- [ ] Verify default location, search, reverse-geocoding, and weather-source choices by build flavor and region.
- [ ] Capture representative sanitized requests for each active external provider and identify which fields (coordinates, place IDs, query text, locale, API key, headers) are transmitted.
- [x] Review provider privacy-link wiring and selected official policies: MET, NWS, OpenWeather, and IP.SB disclosures checked; GeoNames/MET/IP.SB links are absent from the in-app provider list and FPAS links to Terms of Service rather than a privacy notice.
- [ ] Resolve missing/incorrect provider privacy links and clarify custom provider-instance endpoints.
- [ ] Verify Nominatim public-server request rate and caching behavior against its current usage policy.
- [ ] Continue provider-by-provider review of current terms, attribution, retention, onward sharing, and regional limitations; validate website/app policy links against API-specific processing.
- [x] Inspect the HTTP client/interceptor configuration: update checks use the shared OkHttp client, and no app/device/version fields are added in the reviewed GitHub release request. Exact runtime headers/User-Agent still need capture.
- [x] Trace the background update-check trigger and 24-hour successful-check throttle; forced/manual callers and per-flavor support remain open.
- [x] Inspect the crash-log export path, background refresh error file, notification visibility, and OkHttp logging mode: user-triggered error-only log export, automatic local error file with place names, public notifications containing place names, and BODY logging only in debuggable builds. No obvious direct analytics/crash SDK declaration was found in the version catalog; transitive SDK review remains open.
- [x] Trace OpenWeather, Pirate Weather, and ECCC user-entered API keys into source-specific SharedPreferences; these are eligible for Android Auto Backup under the current source-level configuration.
- [ ] Decide whether provider API keys should be included in Android backup/device transfer, excluded, or migrated to a secure-storage design.
- [ ] Complete the remaining local-storage audit: exhaustively trace current-location preference clearing, full reset paths, cache call sites/provider response headers, and real backup/restore behavior.
- [ ] Verify the Android permission grant flow and third-party client behavior for `READ_PROVIDER`; correct the stale Breezy label/description after copy approval.
- [ ] Document every configured app-to-app receiver and its payload; confirm the UI clearly explains the selected packages.
- [x] Publish a Solstice-specific notice distinguishing device location, IP-derived location, weather/geocoding providers, GitHub update checks, local app-to-app sharing, user-triggered logs, and future optional contributions.
- [ ] Review the public notice against all shipped build variants, current provider policies, Android backup/deletion behavior, dependency diagnostics, and applicable legal requirements.
- [ ] Review user-visible permission and consent wording before changing it.

- [x] Inspect MET Norway request construction for the active `basic` flavor: four API methods pass raw coordinates; provider-specific four-decimal truncation is missing.
- [ ] Add and test MET-specific coordinate truncation for Locationforecast, Nowcast, Air Quality, and MetAlerts; verify all selected-place paths.
- [ ] Capture real MET response cache headers and verify OkHttp freshness/conditional-request behavior against current MET terms for Nordic and non-Nordic locations.
- [x] Inspect the actual `basicDebug` APK dependency inventory: 201 library records and no unresolved license identifiers in the generated JSON.
- [ ] Resolve license-text and notice delivery for all shipped artifacts, including the root modified LGPL text, GPL text required by its terms where applicable, and `LICENSE_ADDITIONAL` conditions; obtain qualified legal review.
- [x] Confirm the `READ_PROVIDER` permission label and description still say Breezy Weather and that the exported provider relies on the dangerous permission without a second package allowlist.
- [ ] Approve and implement accurate Solstice-specific `READ_PROVIDER` disclosure copy, then test the grant/denial path with a separate client app.
- [ ] Inspect release and freenet build artifacts; the current CI run only verifies `basicDebug` and skipped the profile artifact because the test signing key was unavailable.

## 12. Reviewed code entry points

- `app/src/main/AndroidManifest.xml` — permissions, custom `READ_PROVIDER`, provider export/read permission.
- `app/src/main/kotlin/org/breezyweather/sources/SourceManager.kt` — registered sources and default source selection.
- `app/src/main/kotlin/org/breezyweather/domain/settings/ConfigStore.kt` and `SourceConfigStore.kt` — source preference/credential storage.
- `app/src/main/kotlin/org/breezyweather/common/di/HttpModule.kt` — shared OkHttp cache and debug logging configuration.
- `app/src/main/kotlin/org/breezyweather/common/utils/CrashLogUtils.kt` and `LogHelper.kt` — user-triggered error-log export and local logging.
- `app/src/main/kotlin/org/breezyweather/ui/settings/compose/BackgroundUpdatesSettingsScreen.kt` and `NotificationsSettingsScreen.kt` — battery and notification permission flows.
- `app/src/main/kotlin/org/breezyweather/remoteviews/config/AbstractWidgetConfigActivity.kt` — wallpaper preview and legacy storage permission.
- `app/src/src_nonfreenet/org/breezyweather/sources/metno/MetNoApi.kt` and `MetNoService.kt` — MET Norway coordinate requests and User-Agent.
- `app/src/main/res/values/strings.xml` — current `READ_PROVIDER` permission disclosure strings.
- `app/src/main/kotlin/org/breezyweather/sources/android/AndroidLocationService.kt` — Android location request/fallback.
- `app/src/src_nonfreenet/org/breezyweather/sources/ipsb/IpSbLocationService.kt` and `IpSbLocationApi.kt` — IP.SB location.
- `app/src/src_nonfreenet/org/breezyweather/sources/geonames/GeoNamesService.kt` — location search.
- `app/src/main/kotlin/org/breezyweather/sources/nominatim/NominatimService.kt` — reverse geocoding.
- `app/src/main/kotlin/org/breezyweather/domain/settings/SettingsManager.kt` — app-update default and refresh preferences.
- `app/src/main/kotlin/org/breezyweather/background/updater/AppUpdateChecker.kt`, `GetApplicationRelease.kt`, and `ReleaseService.kt` — optional GitHub update check.
- `app/src/main/kotlin/org/breezyweather/sources/gadgetbridge/GadgetbridgeService.kt` and `breezyupdatenotifier/BreezyUpdateNotifierService.kt` — local app broadcasts.
- `app/src/main/kotlin/org/breezyweather/background/provider/WeatherContentProvider.kt` — local exported data provider.

## 13. Licensing and third-party attribution evidence

- The root `LICENSE` is an LGPL version 3 text with additional permissions/definitions; `LICENSE_ADDITIONAL` separately prohibits implying contributor trademark rights, misrepresenting material origin, and leaving modified versions unmarked. The README identifies Solstice as an unofficial Breezy Weather fork and links the repository source.
- The app uses the AboutLibraries Gradle plugin with `offlineMode = true` and the fork-specific `config-fork` metadata directory. `DependenciesActivity` renders the generated `R.raw.aboutlibraries` inventory in the in-app Dependencies screen.
- The fork-specific metadata currently includes custom records for Breezy Weather (LGPL-3.0-only), Geometric Weather (LGPL-3.0-only), KNMI iOS (EUPL-1.2), Mihon (Apache-2.0), Asap fonts (OFL-1.1), and Google Maps Android utility library (Apache-2.0). Gradle dependency collection supplements these custom records; this file list is not a complete dependency inventory.
- The code-backed existence of an in-app dependency inventory and custom license metadata is confirmed. Completeness of the generated inventory against each shipped variant, exact notices/source offers in distributed APKs, and compliance with the inherited LGPL additional permissions have not been verified against built artifacts. Do not treat the current inventory as a completed legal review.

---

Made by ChatGPT
