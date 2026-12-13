# Solstice — legacy repository

> **Solstice is being rebuilt from the ground up.**
>
> Active development has moved to **[Solstice Rebuild](https://github.com/INFORMATION89/solstice-rebuild)**. This repository contains the original Breezy Weather-based application and is no longer receiving new features.

## The new Solstice

Solstice is becoming an independent, open-source weather app for Android, built with Jetpack Compose and Material You. The rebuild starts with a fresh codebase and preserves the design and interactions that defined the original app, while developing its own application architecture.

The new app is planned to use [Meridian](https://github.com/INFORMATION89/Meridian-Engine), an independent, open-source weather engine designed around on-device processing, transparent data sources and no required account or hosted backend.

The rebuild is currently in early development. Its [first development slice](https://github.com/INFORMATION89/solstice-rebuild/blob/main/docs/SLICE_01.md) focuses on the forecast, place search and saved locations using sample weather data. A public release is not yet available.

- **[Follow development of the new Solstice](https://github.com/INFORMATION89/solstice-rebuild)**
- [Explore Meridian](https://github.com/INFORMATION89/Meridian-Engine)

## About this repository

The original Solstice is an unofficial fork of [Breezy Weather](https://github.com/breezy-weather/breezy-weather), redesigned in Material You Expressive. It is not affiliated with or endorsed by Breezy Weather.

This repository remains available for historical reference and limited maintenance under the [feature-freeze policy](docs/RULES.md#legacy-maintenance-and-rebuild-scope). It is based on upstream Breezy Weather at `5ec3b9b` (2026-11-17), without its Git history.

The original application remains licensed under GNU LGPL-3.0 with the additional terms inherited from Breezy Weather. The independent rebuild uses Apache-2.0 for its original work. The rebuild does not change the licensing of this repository or its existing releases.

Historical documentation: [product plan](docs/PLAN.md) · [development handoff](docs/CONTINUE.md).

## Legacy testing builds

CI is configured to publish a rolling testing build to the **[testing pre-release](https://github.com/INFORMATION89/Solstice/releases/tag/testing)** after a successful push to `main`, provided the test-signing secrets are configured. Check GitHub Releases for the current availability of legacy testing builds. The profile signing and update path have not yet been verified end to end; treat future builds as experimental and back up important data.

1. On the phone, open the link above and download `solstice-testing-<commit>.apk`. You don't need to
   sign in.
2. The first time, Android asks you to allow your browser to install unknown apps. Allow it, then tap
   the downloaded file to install it.
3. It installs as **Solstice**.

To receive any future legacy testing builds automatically, add the repo to [Obtainium](https://github.com/ImranR98/Obtainium)
with "include pre-releases" on.
