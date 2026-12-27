[← Back to Lux Store](../../README.md) · [Hire the Builder](https://erluxman.dev)

<div align="center">

# Life OS (`productive`)

### Habits, deep focus, calendar, encrypted journal, and close circles — in one calm, private-by-default daily system.

[![Join Waitlist / Early Access](https://img.shields.io/badge/Early_Access-DM_%40erluxman-FF7E57?style=for-the-badge)](https://x.com/erluxman)
&nbsp;
[![Portfolio](https://img.shields.io/badge/Built_by-erluxman.dev-19191D?style=for-the-badge)](https://erluxman.dev)

![Flutter](https://img.shields.io/badge/Client-Flutter%20(1.27MB%20Dart)-02569B?style=flat-square&logo=flutter&logoColor=white)
![Rust SQLCipher](https://img.shields.io/badge/Vault-Rust%20%2B%20SQLCipher%20(OpenSSL)-DEA584?style=flat-square&logo=rust&logoColor=black)
![Cloudflare DO](https://img.shields.io/badge/Edge-CF%20SQLite%20Durable%20Objects%20%2B%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Design](https://img.shields.io/badge/Design%20System-279%20Cross--Platform%20Boards-EFE6D2?style=flat-square)

</div>

<br/>

<img src="assets/architecture.svg" width="100%" alt="Life OS Architecture" />

---

## Why Life OS Feels Different From Every Bloated Productivity App

Most productivity apps feel like Jira for your personal life and monetize your private data. **Life OS is designed around calm restraint, offline encryption, and tactile craft:**

- **One calm daily rhythm:** Morning plan → deep-work focus blocks (slowing distracting apps automatically) → evening review & mood reflection.
- **Private by default:** Every habit, journal entry, and snap starts encrypted on your device (`SQLCipher`); incognito habits unlock behind biometric/hidden gestures; share selectively with close Circles.
- **Built for every surface:** 279 meticulously designed boards spanning **macOS/Linux/Windows desktop, Android, iOS, tablet, web, home-screen launcher, widgets, and notifications**.

---

## Visual Walkthrough (Desktop & Mobile)

**Desktop**

| Today · Calm Morning Horizon | Habits · 365-Day Rhythm Grid |
| :---: | :---: |
| ![Today on desktop](docs/design/screenshots/DskToday.png) | ![Habits on desktop](docs/design/screenshots/DskHabits.png) |

**Mobile, Widgets & Launcher**

| Today | Habits | Habit Detail | Deep Focus |
| :---: | :---: | :---: | :---: |
| ![Today](docs/design/screenshots/Today.png) | ![Habits](docs/design/screenshots/Habits.png) | ![Habit detail](docs/design/screenshots/HabitDetail.png) | ![Focus](docs/design/screenshots/Focus.png) |

| Calendar | Journal | Circles | Morning Plan |
| :---: | :---: | :---: | :---: |
| ![Calendar](docs/design/screenshots/Calendar.png) | ![Journal](docs/design/screenshots/Journal.png) | ![Circles](docs/design/screenshots/Circles.png) | ![Morning plan](docs/design/screenshots/MorningPlan.png) |

| iOS Today | Launcher Drawer | Evening Review | Mood Month |
| :---: | :---: | :---: | :---: |
| ![Today on iOS](docs/design/screenshots/IosToday.png) | ![Launcher drawer](docs/design/screenshots/LchDrawer.png) | ![Evening review](docs/design/screenshots/EveningReview.png) | ![Mood month](docs/design/screenshots/MoodMonth.png) |

---

## Engineering Deep Dive *(For Recruiters & CTOs)*

| Layer | Verified Implementation (`implementation-preview/`) |
| :--- | :--- |
| **Encrypted Rust Core** | `crates/lifeos_core` + `crates/lifeos_native` (`cdylib`/`rlib`) compiled with **`libsqlite3-sys` `bundled-sqlcipher-vendored-openssl`** for Android & cross-platform encrypted local storage. |
| **Flutter + Native Kotlin** | **1.27 MB Dart/Flutter** client paired with native Android Kotlin services & surfaces (`FocusService.kt`, `ProductiveWidget.kt`, `NativeSurfacePolicy.kt`). |
| **Cloudflare Edge Backend** | **Cloudflare Workers (`productive-api`)** featuring **SQLite-backed Durable Objects (`UserVault`)**, **D1 (`productive-social`)**, WorkOS auth, 3-code/Admin invite engine, **Stripe + Apple/Google IAP billing**, and hardened security migrations (`0001`–`0005`). |

---

## Interested in This Product — or the Engineer Who Built It?

| Looking to Buy / License This Product? | Hiring a Senior Mobile & AI Systems Engineer? |
| :--- | :--- |
| Want early access, a team license, or a white-label build? Reach out on [**X (@erluxman)**](https://x.com/erluxman) or [**erluxman.dev**](https://erluxman.dev). | Available for **Senior / Lead Worldwide-Remote roles** and **fractional architecture & build sprints** (Flutter · Kotlin · Rust · Electron/MCP · Cloudflare). [**Hire on Upwork (Top Rated Plus · 100% JSS)**](https://www.upwork.com/freelancers/erluxman) · [**Portfolio**](https://erluxman.dev) |
