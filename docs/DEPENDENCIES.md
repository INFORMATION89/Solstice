# SOL-R0 dependency research

Research snapshot · 2026-12-04. These are candidate versions and source-license findings.
No rebuild lockfile, downloaded artifact inventory or device proof exists yet.

| Capability | Exact candidate and evidence | Check before adoption |
| --- | --- | --- |
| Core UI, drawing, pager, gestures and animation | AndroidX `androidx.compose.ui:ui`, `androidx.compose.foundation:foundation`, `androidx.compose.runtime:runtime` and `androidx.compose.animation:animation` **1.13.1** on the [Compose stable release table](https://developer.android.com/jetpack/androidx/releases/compose). AndroidX source [Apache-2.0 license](https://github.com/androidx/androidx/blob/androidx-main/LICENSE.txt). | Resolve matching exact versions through a verified Compose BOM or explicit aligned versions. Prototype Pager, LazyColumn item placement, `Animatable`, shared bounds and gesture interruption. |
| Material 3 Expressive components and motion | `androidx.compose.material3:material3:1.5.0` stable per the [Material 3 release notes](https://developer.android.com/jetpack/androidx/releases/compose-material3), AndroidX Apache-2.0. | Evaluate SearchBar, sheet, app bar, MotionScheme and Snackbar APIs. Verify opt-in annotations for each exact API. A stable artifact can expose experimental APIs. |
| Navigation and predictive back | `androidx.navigation3:navigation3-runtime:1.2.2` and `androidx.navigation3:navigation3-ui:1.2.2`, [Navigation 3 release notes](https://developer.android.com/jetpack/androidx/releases/navigation3), AndroidX Apache-2.0. | Verify return, cancel, overlays, keyboard focus, restoration and supported SDKs using selected artifact versions. |
| Icons | [Official Material Symbols](https://developers.google.com/fonts/docs/material_symbols), Apache-2.0. | Pin the upstream commit and individual asset names, variants and checksums. Preserve applicable notices. Existing Solstice vectors require their own provenance review. |
| Page-layer and progressive blur | Compose UI **1.13.1** first. [Compose blur](https://developer.android.com/develop/ui/compose/graphics/blur/overview) documents progressive APIs from **1.13.0-beta01**, uniform layer blur on API 31+, and spatially varying blur on API 33+. | Start with dim, uniform or progressive treatment appropriate to the device. Verify blur of the page layer separately from blur sampled behind an overlay. Test API 29/31/33 and current Android if API 29 remains the approved minimum. |
| Optional source-backed backdrop blur | `dev.chrisbanes.haze:haze-blur:2.1.0` per [versioned maintainer docs](https://chrisbanes.github.io/haze/2.1.0/) and [changelog](https://github.com/chrisbanes/haze/blob/main/CHANGELOG.md). Versioned docs identify Apache-2.0 and describe the source-backed effect. | Recheck maintained releases and exact Maven Android variant, progressive API, fallback and dependency graph. Consider Haze only if native APIs fail an agreed visual or performance requirement and the Haze prototype meets it. |

Native API coverage comes first for the [catalog](BEHAVIOR_CATALOG.md). For optional effects,
compare the same scripted gestures and fixtures on the same devices. Record frame timing, input
continuity, output quality and fallback, Android/API support, maintenance history, and dependency
cost. A short app-owned component is acceptable for a distinct behavior that official and vetted
library APIs cannot express. Motion-UI is outside the rebuild baseline. No reorder or astronomy
library has been selected.

## Before locking the foundation

The [legacy catalog](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/gradle/libs.versions.toml) declares Compose BOM `2026.09.00`,
Material 3 `1.5.0-rc01`, Navigation 3 `1.2.2`, AGP `9.5.1`, and Kotlin `2.4.21`.
Legacy [Gradle Wrapper](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/gradle/wrapper/gradle-wrapper.properties) is `9.9.1` and its
[JDK](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/.github/.java-version) is 21. These pins describe the reference build.

For SOL-R1 verify the exact JDK, Gradle, AGP, Kotlin/Compose compiler, compile/target/min SDK and
each artifact together. Use the official [BOM mapping](https://developer.android.com/develop/ui/compose/bom/bom-mapping)
to check selected pairs. Review final dependency metadata, hashes, versioned upstream license and
notice files, and the resolved Android graph including transitives. Record each accepted artifact,
version, platform and source/license/notice evidence, then inspect packaged credits and run one
focused smoke build. The research here checked published documentation and source licenses.
Artifact-level metadata, resolved compatibility, package contents and runtime checks remain open.
