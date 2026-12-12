# Solstice: plan

The decisions in force, the direction, and what's open. Short on purpose: if something here and
another doc disagree, this file wins, and the other doc gets fixed.

- **How we work:** [RULES.md](RULES.md) (read first, every session).
- **What Solstice is for and the design checks:** [DESIGN.md](DESIGN.md). Motion: [MOTION.md](MOTION.md).
  Writing: [WRITING.md](WRITING.md).
- **To-do list:** [ROADMAP.md](ROADMAP.md). **Where things stand right now:** [CONTINUE.md](CONTINUE.md).
- **External dependencies:** [INTEGRATIONS.md](INTEGRATIONS.md) (consumer-side contracts only; implementation plans remain in their own repositories).
- **History:** [LOG.md](LOG.md) (every dated entry, unchanged). The old, long PLAN.md is in
  [archive/PLAN_until_2026-11-22.md](archive/PLAN_until_2026-11-22.md) (reference only, not instructions).

Rule for this file: when a decision changes, edit it here and add a dated line to LOG.md. Don't append
logs, session notes or build reports here.

## Selective rebuild (approved direction, 2026-12-04)

1. **Freeze legacy feature development by policy.** This repository is the reference for the
   existing Breezy-derived Android app. Preserve its Git history, LGPL-3.0, additional terms,
   attribution, notices and applicable distribution obligations. Scope future legacy changes to
   documentation/evidence and separately approved critical fixes or compliance work.
   Administrative freeze and release controls must be verified separately.
2. **Build an independent app in a separate fresh repository.** Establish fresh history and
   Apache-2.0 for independently owned rebuild code. Exclude Breezy code by default. Any exception
   requires separate written rights and compatibility review for the exact material and use.
   Apache-2.0 for new work cannot change the license or obligations of legacy code or builds.
   Repository name, setup, signing, package ID and distribution require separate owner action.
3. **Use Compose and Material 3 first.** Solstice owns its screens, tokens, motion, accessibility,
   navigation, weather presentation and recommendation policy. Evaluate official public APIs first,
   then a maintained library for a measured gap, then a small app-owned implementation where
   justified. Motion-UI is neither a dependency nor a milestone for the rebuild.
4. **Preserve the distinctive interactions through evidence.** Use the
   [behavior catalog](BEHAVIOR_CATALOG.md) and [provenance register](PROVENANCE.md). Design
   against observable behavior and approved references. Implement in a debug-only Solstice Lab
   before wiring the app shell. Use fixture weather and local-only storage while integrations
   qualify. See [dependencies](DEPENDENCIES.md), [integration boundaries](INTEGRATIONS.md) and the
   [SOL-R0–R6 gates](ROADMAP.md).

## Product decisions to carry into the rebuild

These decisions guide design. Review exact defaults, gaps, implementation, and scope at the
relevant gate. The [previous plan](https://github.com/INFORMATION89/Solstice/blob/58109ef7a739a37b2d9aa6b2c4852703cd60c21b/docs/PLAN.md) preserves the legacy framework and fork history.

1. **Design ownership stays with Solstice.** Each interaction must have acceptance criteria, an
   accessible path, and a reduced-motion form where relevant.
2. **Forecast keeps today's layout** (Marco, 2026-11-22: "it's more unique"). The layout wireframes
   (design canvas "Solstice layout directions") are not the new Forecast; what stays from them:
   - **A2 is the pattern for cards that aren't full pages:** a partial sheet that grows out of the
     card you tapped, over a dimmed page, with the detail, a chart and that card's own settings (e.g.
     the rain countdown). Full-page windows (postcards) stay for whole places.
   - Checked against Apple's sheet guidance: open at a medium height and expand to full (detents);
     a grabber you can drag, tap and resize with TalkBack; swipe down to close; one sheet at a time
     (a sheet never opens another on top); no Done button when settings apply at once; ✕ at the end
     stays our decided exception (Apple: leading edge).
   - **Every card opens one sheet with two heights** (Marco, 2026-11-22; refined 2026-11-23 after
     Apple's guidelines): medium first (the answer and its timeline), drag, scroll or tap the grabber
     for large (details, explainer, sources). No separate full page; the map stays full screen. The
     grabber is tappable (cycles heights) and has a TalkBack action. Per-card contents: PROPOSALS.md.
   - **Optional, reorderable cards** (Marco, 2026-11-22): you add or remove cards (e.g. wind,
     pressure) and reorder them. **The most important card moves to the top when it matters**
     (today only rain does this, hardcoded in `ForecastPage.kt`; it becomes a general priority rule).
     **By default the important, relevant card moves to the top** while it matters, then goes back to its
     place in your order (Marco, 2026-11-22). "By default" means it can be switched off.
   - **Forecast keeps** the hero temperature with the sun/moon path and the time; it gets a **spacing
     pass** against Material's spacing guidance using Solstice tokens.
   - **Keep the moon dial interaction** and evaluate a Material sheet with a connected transition.
3. **Skeuomorphism moves into interaction, not looks** (Marco, 2026-11-22): physical feel (springs,
   drag, press, peel, haptics) stays; visuals follow a more standard design. The postcards go first.
4. **Proactive alerts the Gradient Weather way** (Marco, 2026-11-22: "should be used as well"):
   - Alerts are things **you choose to watch**, each with its own threshold: imminent rain or snow
     (a heads-up 10, 15 or 20 minutes before, with a **live countdown**), frost, UV above your level,
     pollen per allergen, air quality dropping, rapid pressure changes, official warnings, an evening
     summary of tomorrow, and what to wear.
   - **Cooldowns** so the same alert never repeats; the countdown ends by itself when the rain starts
     or the chance passes.
   - Because you switch it on, the rain countdown counts as something you started: that's what lets it
     be an Android Live Update under Google's rules (with a way to stop it), not just a notification.
   - Official warnings open in full inside Solstice, coloured by severity.
   - Which alerts, their wording, defaults and where you set them up: to propose and agree. Source:
     gradientweather.app and its Play Store listing (2026-11-22).
5. **This week becomes "Outlook"** (Marco, 2026-11-23): a proactive planning page, like Acme Weather's
   approach, not just a list of days. Examples: the best weekend day to be outside, notable days ahead
   (heat, a cold front, a rainy stretch), good evenings for the sky. The day list stays. What it answers,
   and how, to propose to Marco.

## Decisions in force

### Project
| Topic | Decision |
|---|---|
| What | Independent Android weather app in a separate repository with fresh history |
| Business model | Non-commercial project; no monetization through advertising, subscriptions, paid features, or in-app purchases is planned. Reassess provider terms if this decision changes |
| Name and ID | Solstice is the working product name. Decide rebuild application ID, signing and coexistence before setup |
| Minimum Android | 10 (API 29), since 2026-11-21 |
| Legacy flavor | `basic`; legacy reference builds must never use `-Pbreezy` |
| Source history | Start with fresh history and use the provenance rules for all imports |
| Weather | Fixtures initially. Confirm coverage and provider terms before adopting a production adapter |
| Widgets | Legacy widgets are reference only. Set scope separately before building a Solstice-owned version |
| Motion | Compose and Material APIs first. Legacy submodule details are recorded in [INTEGRATIONS.md](INTEGRATIONS.md) |

### Look and feel
| Topic | Decision |
|---|---|
| Colour | Material You (wallpaper) colour; sky-blue seed when it's off |
| Type | Google Sans Flex, Material type scale, named hero styles |
| Icons | Interface: Material Symbols, one catalog (`SolsticeIcons`), one weight (500), fill only for on/selected; **a setting for Rounded, Outlined or Sharp** (decided 2026-11-22; Rounded default). Weather conditions: **Material Symbols for now** (decided 2026-11-23: no animated icons); later option: **our own set built from Material Symbols' weather shapes** with a Solstice colour layer (two or three tones; Apache 2.0 allows it). Contrast checked on every sky. Moon phases stay the one exception. Coverage and gaps: docs/research/ICONS.md |
| Glass | `surfaceContainerHigh` at 40 % for the toolbar, buttons and sheets; cards get a thicker card material (decided 2026-11-22, values to pick) |
| Toolbar | One toolbar at shell level: a pages pill (navigation only) plus one accessory (home: Search; window: Pin); contexts are data. **Its current animation stays** (Marco, 2026-11-22) |
| Close button | ✕ at the **end** of the header by default (Marco, 2026-11-22: easier to reach). **Motion option** to swap it with the leading button (✕ at the start, Apple's and Material's placement); mirrored for right-to-left. Back, predictive back and pull-down still close |
| Handles | On the moon card and search, without tap actions (accessibility check pending) |
| Look of cards | Standard, readable design; physical feel through interaction (the interaction decision) |

### Design system

- Solstice owns its tokens and uses Material theme, layout and components where they fit.
- Preserve interruptible, responsive movement and an accessible reduced-motion form. Verify
  recognizability against approved captures before prescribing timing, spring values or effects.

### Places and travel (decided 2026-11-22)
- **Home is your current location** by default. Without location access, onboarding asks you to
  choose a place, which becomes home. Using a fixed place instead lives in Settings › Locations.
- **No star.** Places is a plain saved list (reorderable).
- **Travel swaps automatically:** away from home (e.g. home Mexico City, you're in Tijuana), Forecast
  shows where you are and your home place moves to the top of Places marked "Home" with its time;
  it swaps back when you return.
- **Search opens a preview** with Cancel and Add (Apple Weather's pattern). **"Visiting" only marks a
  preview** of a place you haven't added.
- **A place's local time** shows wherever its time differs from your phone's (saved or previewed),
  from one place-time component.

### Forecast card catalog (decided 2026-11-23; thresholds are tokens, tuned with real use)
Values follow the unit settings; a card is skipped when the source has no data for it.

| Card | Small view | Moves to the top when | Default |
|---|---|---|---|
| Alerts | Official warning title and severity | Always, while one is active | On, can't be turned off |
| Rain and snow | Start or stop time, chance, amount | It meets the rain rule within 2 hours | On, appears when it matters |
| Hourly | Next 6 hours: temperature and icon | Never (the anchor card) | On |
| UV | Index and "high until 4 PM" | Index 6 or above (WHO "high") | On, appears when it matters |
| Air quality | Index and level | **Anything worse than "good"** | On, appears when it matters |
| Wind | Speed, gusts, direction | Gusts of 50 km/h or more | On, appears when it matters |
| Feels like | Feels-like temperature and why | 4° or more from the real temperature, or 35° and above | Off |
| Humidity and dew point | Humidity, dew point, "muggy" or "dry" | Dew point 20° or above | Off |
| Pressure | Value and trend | 3 hPa or more change in 3 hours | Off |
| Visibility | Distance | Under 1 km | Off |
| Pollen | Main allergen and level | High for any allergen | Off |

- Default order: Alerts, Rain, Hourly, then your own order. "Appears when it matters" cards are hidden
  on normal days; any card can be set to always show.
- Several important at once: alerts, rain, wind, UV, air quality.
- **Sun and moon are not cards** (Marco, 2026-11-23): the sun gets its own button in the hero, like the
  moon's, opening a sun sheet (sunrise, sunset, daylight, UV through the day).
- **What to wear** (Marco, 2026-11-23): a Forecast card that **always shows**; what it covers depends on the
  time (today by day, tomorrow morning from the evening switch). Can also be one of the alerts you choose
  (the alerts decision).
- **UV** (Marco, 2026-11-23): the UV card opens the sun sheet with UV first. The card (and the sun button)
  **turns red when UV is very high** (WHO 8 and above), with an icon or word too, never colour alone. The UV
  part of the sheet: today's index as a number, a **timeline of the next hours**, and **what to do** for
  the current level (e.g. sunscreen, shade at midday), following WHO's guidance per level.
- **What to wear suggests sunscreen** from the same UV rule (one shared rule, like rain).

### Messages (decided 2026-11-22)
- Several at once: two design options, queue-and-merge (priority order, repeats merge, one
  morphs into the next) or stacked above the toolbar.
- Up to **two lines** (the action moves below when it doesn't fit); always an icon, chosen by the
  message's kind (never matched from its text).
- **Accessibility:** follows Android's "Time to take action" timeout; a message with an action waits
  until dismissed when TalkBack is on.

### Cross-device preferences and personalization (future; research pending)

- **Shared foundation:** [Personal Systems Coordinator](https://github.com/INFORMATION89/Personal-Systems-Coordinator) is the planned provider-neutral foundation for optional, user-controlled synchronization across the application family.
- **Solstice use case:** when designing and integrating recommendations, account for carrying explicit recommendation preferences and any approved, portable personalization state between the user's devices.
- **Local-first:** recommendations and local weather learning work without a connected provider. Use [INTEGRATIONS.md](INTEGRATIONS.md) for current PSC readiness and the outstanding Solstice decisions.
- Keep explicit preferences, derived personalization, Meridian's local forecast-learning records and optional public weather-data contribution as separate data categories. Linking a storage provider must not enable telemetry or public weather-data contribution.
- Integration checkpoint and ownership boundaries: [docs/research/PERSONAL_SYSTEMS_COORDINATOR.md](research/PERSONAL_SYSTEMS_COORDINATOR.md). Do not implement a provider integration until the PSC research and contracts are reviewed.

### Rain and alerts (decided 2026-11-22)
- **One "precipitation is likely" rule** for the rain card, notifications and Live Updates: hourly at
  least 40 % chance and 0.2 mm; minute by minute at least 0.1 mm/h for two steps in a row; snow counts;
  at most one alert per 3 hours for the same rain. Tokens, tuned with real use. Replaces upstream's
  "any radar trace" notification rule.

### Professional feel (decided 2026-11-22)
- In the app: Data sharing, Gadgetbridge and Debug move under "Advanced"; Settings shaped like Apple's
  and Google's weather apps.
- Docs and README written as a product's (no plugin side plans or hobby wording).
- Store-facing text (name, description, About) written like a real product.
- Keep the legacy provider path for reference. The separate rebuild starts with deterministic weather fixtures and evaluates a production Meridian adapter at SOL-R4.

### Motion

Follow [MOTION.md](MOTION.md) and the [behavior catalog](BEHAVIOR_CATALOG.md). Use app tokens,
keep input responsive during transitions, and test interruption, system back and reduced motion.

### Content
- **Summaries:** one question per summary, the top 1–2 facts from a priority list, nothing extra when
  nothing is useful. Forecast: "What do I need to know about today?" (alert; precipitation start/stop;
  high and when, compared with yesterday if the source has it; extremes only). From 6 PM (adjustable)
  it answers "tonight and tomorrow". This week: rain days, warmest day, coldest night, plus the trend
  and the weekend when useful. Legacy summary experiments are reference material; every new sentence goes
  to Marco before it ships. Details: archive, "Summaries: what they say".
- **"Rain", "snow" or "precipitation":** rain-only says rain, snow-only says snow, either says
  precipitation; everywhere, This week included.
- **Last updated line** at the bottom of Forecast ("Updated 12 min ago · Open-Meteo", "Couldn't
  update · Try again" only on a real failure).
- **Refresh on a cold start:** the main place, whatever its age (API cost checked: no floor needed).
- **Moon card (F5):** tonight line, three tiles, accessible dial and close button.
- Writing: WRITING.md (future tense, natural, "The moon…", never "it"; 12-hour times follow the system).

### Settings and navigation
- Evaluate Navigation 3 for settings and the shell at SOL-R1/R3.
- Prove accessible reorder behavior using Compose first. Review a maintained library only for an identified gap.

## Open questions (to settle with Marco)

1. **Card catalog leftovers:** where to put the setting for forecast card priority.
2. **Outlook's content:** which proactive answers it gives (the Outlook decision); proposal in PROPOSALS.md.
3. **The card material's values** (opacity, blur), to evaluate in Solstice Lab.
4. **Proactive alerts (Direction 4):** which alerts at first, their defaults and wording, and where you
   switch them on. Proposal and wording: PROPOSALS.md section 4, WRITING.md section 9 (2026-11-23).
5. **Optional sources** (Marco, 2026-11-23: with very local sources, don't bundle everything). Facts:
   cutting 40 source packages saved 1.36 MB on the debug APK and less after R8 (release is 15.1 MB
   total, mostly libraries), so code size isn't the problem. Sources are never contacted unless
   picked, and settings already hide sources that don't cover a location. Ways to make them
   downloadable: separate plugin apps (each its own install, versioning and signing), or Play
   Feature Delivery (works only through Google Play, not GitHub or Obtainium). Proposal: keep them
   built in, but "off until relevant": a local source (SMN, CDMX network, SGIRPC) appears only for
   places it covers, starts off, and is offered once ("Mexico City has a local network, use it?").
   Revisit plugins only if the source list grows a lot. **Decided 2026-11-23:** all built in, off
   until relevant where needed (COVERAGE.md).
6. Launcher icon drawing; distribution (GitHub only, or Obtainium/IzzyOnDroid too); twinkling stars.

## Research queue

These are Solstice-owned experience questions.
They remain proposals until reviewed and approved:

1. Gradient Weather's rain countdown on screen: how it looks and how it disappears.
2. The page receding behind a sheet, done cheaply (plan in LOG.md, 2026-11-22: dim + recede).
3. Long press alongside drag to reorder (iOS context menu as reference).
4. Proactive channels: Live Updates, daily brief, clothing.
5. Card explainers: short Solstice texts, with "Read more" from Wikipedia (CC BY-SA: credit and link,
   never silently edited).
