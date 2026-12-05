# SOL-R0 component provenance register

**Status** · Initial repository evidence and dispositions. All proposed transfers remain uncleared.
Baseline · [Solstice main `58109ef`](https://github.com/INFORMATION89/Solstice/commit/58109ef7a739a37b2d9aa6b2c4852703cd60c21b).
[UPSTREAM_BASE](../UPSTREAM_BASE) identifies a Breezy snapshot at
[`5ec3b9bcb`](https://github.com/breezy-weather/breezy-weather/tree/5ec3b9bcb).
The pinned upstream LGPL v3 text and additional terms match the license family and additional terms
observed in this repository. Preserve [LICENSE](../LICENSE),
[LICENSE_ADDITIONAL](../LICENSE_ADDITIONAL), [third-party credits](../3RD_PARTY.md), file headers
and applicable notices, history, and license compliance for legacy distributions. The upstream
snapshot omits upstream Git history, so a first appearance in Solstice proves only local history.

The [earlier expressive audit](https://github.com/INFORMATION89/Solstice/blob/647561b42c447322e81072f09e85cd426aee5377/docs/audits/EXPRESSIVE_FILE_AUDIT.md)
is a useful index from a diverged branch. Its dispositions and file count describe that review.
The entries here use current-main spot checks and the listed references. Full file history,
similarity, asset rights and shipped artifact coverage are open.

| Candidate or area | Evidence found | Disposition / required evidence |
| --- | --- | --- |
| Search UI and city data | [SearchOverlay](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/search/SearchOverlay.kt) uses Motion and Breezy models/resources. [Cities](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/search/Cities.kt) maps bundled data to Breezy Location and keeps recents. | Reimplement from behavior. Check exact city dataset source/version, build pipeline, licenses and attribution or use new fixture data. |
| Moon dial, calculation and rendering | [MoonCard](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/shell/MoonCard.kt) imports Motion Dial and Breezy Location. [MoonRenderer](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/shell/MoonRenderer.kt) uses a shader and a [NASA-derived texture record](../third_party/nasa-moon/README.md). | Reimplement the interaction. Trace shader, phase vectors and data algorithm separately. Verify the precise NASA asset, any restrictions, credit, and transformed file. Verify chosen astronomy library/version and transitive licenses before use. |
| Toolbar and contextual button | [Toolbar](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/shell/Toolbar.kt) and [ToolbarMotion](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/shell/ToolbarMotion.kt) import Motion and use inherited resources. | Reimplement from recordings. Audit glyphs, text, material and sound/haptic references individually. |
| Page blur and glass | [ShellNavigation](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/shell/ShellNavigation.kt) applies a pager-position-dependent layer blur with an Android version guard. [Glass](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/components/Glass.kt) is a Haze adapter. | Reimplement with public APIs after testing fallbacks. A library's license does not cover the app adapter or its artwork. |
| Floating Places | [PlacesPage](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/shell/PlacesPage.kt) combines drag offsets, sinusoidal neighbor displacement and settling. [Postcard](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/shell/Postcard.kt) depends on Breezy Location and app resources. | Reimplement observable movement. Confirm exact behavior on-device. Audit card textures, graphics, resource IDs and text before any transfer. |
| Icon toasts | [Messages](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/shell/Messages.kt) uses Motion, app glass and Breezy `R`. Legacy message mappings include matches against localized text. | Reimplement using typed message kind and reviewed icons; trace all string and icon rights. |
| Outlook | [WeekPage](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/shell/WeekPage.kt) has day pills and a short summary built on Breezy Location. [Summary](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/app/src/main/kotlin/org/breezyweather/ui/expressive/shell/Summary.kt) references Breezy weather types. | Rebuild from written product scope and fixtures. Treat proactive recommendations and additional cards as proposals. |
| Providers, widgets, persistence, build/config, XML, tests and translations | [Legacy settings](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/settings.gradle.kts) still use Breezy project naming and inherited modules. | Exclude inherited implementation and derived resources. Review mixed/uncertain files, test fixtures and generated/AI-assisted inputs individually. |
| Icons, fonts, illustrations and other bundled materials | [Third-party folders](../third_party) include fonts, GeoNames, Material Symbols, NASA imagery and weather icons. | Review each exact file, source revision and generating input. Keep applicable OFL, Apache, data attribution or other terms and asset-specific notices as verified. A catalog entry alone provides no transfer clearance. |

## Evidence and approvals for each proposed import

Record path and exact blob/hash, upstream path/tag/commit, origin evidence and contributors,
modifications, license and applicable additional terms, source and dependency relationships,
redistribution conditions and notices, reviewer and dated decision. Record the disposition as
verified independent work, excluded Breezy-derived, uncertain/mixed (independent implementation),
compatible third-party use under its own terms, or behavior-only reference. Track nested and packaged
dependencies and retained assets as separate entries. A package path, local authorship or AI generation
alone does not establish ownership.

Use approved written behavior specs and recordings for independent implementation. Keep source
inspection evidence here and keep implementation references free of legacy source excerpts.
Any exception for Breezy-derived material requires a separate written legal/rights and compatibility
decision on the exact item and distribution structure. Apply [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)
to original rebuild work only. Review required notices for new packages and existing
[LGPL-3.0](https://www.gnu.org/licenses/lgpl-3.0.html) source, license and relinking obligations
where applicable to prior or future legacy distribution. The owner's licensing reviewer approves
these decisions before transfer or distribution.
