[← Back to Lux Store](../../README.md) · [erluxman.dev](https://erluxman.dev) · [Releases / Downloads](https://github.com/erluxman/luxstore/releases)

> **Showcase Mirror:** Source code for `productive` is private. This page mirrors the product README and visual assets so reviewers, clients, and AI agents can inspect the architecture and UI.

# Life OS

Proposed design for Life OS: habits, focus, calendar, journal and people in one calm daily view.
Includes a **279-board cross-platform design system** (`docs/`) AND an active **local-first implementation** (`implementation-preview/`) spanning Flutter, an encrypted Rust core, native Android Kotlin services, and Cloudflare Workers. Start with `docs/README.md` *(private repo)*.

### Implementation Architecture (`implementation-preview/`)

- **Flutter App (`flutter_app/`) + Native Android Kotlin:** Cross-platform UI with native Kotlin background focus service (`FocusService.kt`), home-screen widgets (`ProductiveWidget.kt`), and surface policies (`NativeSurfacePolicy.kt`).
- **Encrypted Rust Core (`crates/lifeos_core`, `crates/lifeos_native`):** Shared `cdylib`/`rlib` compiled with **bundled SQLCipher** (`bundled-sqlcipher-vendored-openssl` on Android) for encrypted local-first storage.
- **Cloudflare Edge Backend (`cloudflare/`):** Cloudflare Workers (`productive-api`) with **SQLite-backed Durable Objects (`UserVault`)**, **D1 (`productive-social`)**, WorkOS auth, invite engine, and Stripe + Apple/Google IAP billing migrations.

## A look inside

**Desktop**

| Today | Habits |
| --- | --- |
| ![Today on desktop](docs/design/screenshots/DskToday.png) | ![Habits on desktop](docs/design/screenshots/DskHabits.png) |

**Phone**

| Today | Habits | Habit detail | Focus |
| --- | --- | --- | --- |
| ![Today](docs/design/screenshots/Today.png) | ![Habits](docs/design/screenshots/Habits.png) | ![Habit detail](docs/design/screenshots/HabitDetail.png) | ![Focus](docs/design/screenshots/Focus.png) |

| Calendar | Journal | Circles | Morning plan |
| --- | --- | --- | --- |
| ![Calendar](docs/design/screenshots/Calendar.png) | ![Journal](docs/design/screenshots/Journal.png) | ![Circles](docs/design/screenshots/Circles.png) | ![Morning plan](docs/design/screenshots/MorningPlan.png) |

| iOS Today | Launcher drawer | Evening review | Mood month |
| --- | --- | --- | --- |
| ![Today on iOS](docs/design/screenshots/IosToday.png) | ![Launcher drawer](docs/design/screenshots/LchDrawer.png) | ![Evening review](docs/design/screenshots/EveningReview.png) | ![Mood month](docs/design/screenshots/MoodMonth.png) |

Every board: `docs/design/BOARDS.md` *(private repo)* · all screenshots: [docs/design/screenshots](docs/design/screenshots).
