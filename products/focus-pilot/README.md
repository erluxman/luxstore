[← Back to Lux Store](../../README.md) · [erluxman.dev](https://erluxman.dev) · [Releases / Downloads](https://github.com/erluxman/luxstore/releases)

> **Showcase Mirror:** Source code for `focus-pilot` is private. This page mirrors the product README and visual assets so reviewers, clients, and AI agents can inspect the architecture and UI.

# Focus Pilot

A focus timer where every session is a flight. You pick how long you can focus, book a real route that fits that window, and fly it with your phone face down. Move the phone and you hit turbulence; move it again and the flight is lost. Land, and the hours go in your logbook.

Design codename: **Captain Focus**. Active implementation spanning a **Flutter mobile client** (`lib/`, `android/`, `ios/`) and a **Cloudflare Workers realtime backend** (`backend/`).

### Tech Stack

- **Mobile Client:** Flutter / Dart (iOS & Android, custom safe-area boarding pass & gesture interactions, flight-fidelity scenes, native sign-in callbacks).
- **Realtime Edge Backend (`backend/`):** TypeScript on **Cloudflare Workers** with **Hono 4.7**, **Durable Objects (`RealtimeDocHub`)**, **D1 SQLite migrations**, **`jose` JWT auth**, observability tracing, and `bun test` API suite.

**Interactive design:** [Captain Focus on claude.ai](https://claude.ai/artifact/Lfc1KcbqLYrLJt1jQ9ii63) (private; open it signed in to the owner's account). See `issue #1` *(private repo)* for the screen-by-screen walkthrough.

## Screenshots

From the interactive design (iOS skin, dark theme). All 34 screens are in [`docs/screenshots`](docs/screenshots).

| Home | Route finder | Boarding pass | Takeoff |
| --- | --- | --- | --- |
| <img src="docs/screenshots/CF100-home.jpg" width="200" alt="Home: rank, weekly streak, how long can you focus"> | <img src="docs/screenshots/CF101-route.jpg" width="200" alt="Route finder from Kathmandu"> | <img src="docs/screenshots/CF104-pass.jpg" width="200" alt="Boarding pass KTM to DXB with gate countdown"> | <img src="docs/screenshots/CF200-takeoff.jpg" width="200" alt="Takeoff: hold thrust"> |

| Cruise · behind the plane | Cruise · moving map | Break | Turbulence |
| --- | --- | --- | --- |
| <img src="docs/screenshots/CF201-chase.jpg" width="200" alt="Cruise view behind the plane"> | <img src="docs/screenshots/CF205-map.jpg" width="200" alt="Cruise moving map"> | <img src="docs/screenshots/CF207-brk.jpg" width="200" alt="Break: phone is free, countdown"> | <img src="docs/screenshots/CF209-turb.jpg" width="200" alt="Turbulence warning, 4 seconds to settle"> |

| Landing · flare | Arrival | World | Logbook |
| --- | --- | --- | --- |
| <img src="docs/screenshots/CF210-landing.jpg" width="200" alt="Landing flare at 14 ft"> | <img src="docs/screenshots/CF300-arrival.jpg" width="200" alt="Arrival in Dubai: hours and coins"> | <img src="docs/screenshots/CF305-world.jpg" width="200" alt="World map with friends"> | <img src="docs/screenshots/CF400-logbook.jpg" width="200" alt="Logbook passport stamps and flights"> |

## How a flight works

1. **Book.** Say how long you can focus. The route finder lists real routes from your city that fit that window (e.g. Kathmandu → Dubai). Pick an airline, aircraft and cabin, then buy the ticket with coins. The fare screen shows your break plan.
2. **Board.** A boarding pass with a gate countdown. Use the wait to get ready: water, charger, the work you'll do on autopilot.
3. **Pre-flight.** Lay the phone flat. A level check confirms it's still.
4. **Takeoff.** Hold thrust until "Positive rate", then put the phone down. You fly from the captain's seat for takeoff and landing; in cruise you're in seat 14A.
5. **Cruise.** Live 3D scenes while you work: behind the plane, belly camera, cockpit, window seat, moving map, sunset. The view switches by itself every 12 s.
6. **Breaks.** Press and hold Break for 10 s without moving to free the phone. To come back, put it down and hold still for 5 s.
7. **Turbulence.** If the phone moves, it vibrates and shows an amber warning. Put it back flat within 5 s. Move it again, or don't settle in time, and the flight is lost: the ticket is gone and no rank hours are logged. Your focus minutes still count in private stats.
8. **Landing.** Autopilot disconnects at 1,000 ft. Tap Flare at 30–20 ft for a flare score, or let autoland do it.
9. **Arrival.** Hours logged and coins earned. Take an arrival selfie with the background swapped to the destination, plus an "on autopilot" photo of what you got done, with blur for screens and documents.

**Divert:** an emergency exit at the nearest airport that keeps 90% of the hours.

## Break rules

The rules are modelled on flight-deck practice (FAA Part 117 / EASA controlled rest).

| Flight length | Breaks |
| --- | --- |
| under 45 min | none |
| 45 min – 3 h | 1 × 5 min |
| 3 – 6 h | 10 min + 5 min |
| 6 – 12 h | 15 + 15 + 5 min |
| 12 h + | 15 + 15 + 40 min bunk rest |

There are no breaks in the first 10 minutes or after top of descent (the last 15 minutes). If you miss the 5 s settle on return, you get a 30 s holding pattern, then the flight crashes.

## Flying with friends

- **Crew mode:** fly with a co-pilot using an invite code. Every phone on the crew must stay still, and only one of you can be on break at a time. If one phone moves too much, only that seat loses its ticket. A cruise relief pilot unlocks 20-min bunk rest on long-haul.
- **Arrivals feed:** post your arrival photos with a caption and choose who sees them.
- **World map:** see friends' cities, wave at them, and send a "selfie together" request when you're in the same city. Nothing is posted until both approve.

## Progress and money

- **Logbook:** a passport with a stamp for every new city.
- **Leaderboard:** ranked on real, completed flight hours only. Coins never count.
- **Levels:** earned with focus hours. They're app levels, not pilot licences.
- **Wallet:** coins buy tickets and cosmetics. Flight hours can't be bought.
- **Crew Pass** ($2.99/month, 7-day free trial): unlimited crew lobbies, cabin liveries and lounge themes. It's cosmetic only.

## Platforms and design

One Flutter codebase for Android, iOS, web, Linux, macOS and Windows.

The design has one layout with two platform skins, each in light and dark:

- **Android:** Material 3 Expressive (Google Sans Flex, Material Symbols, ripple and shape-morph press, shared-axis transitions).
- **iOS:** Liquid Glass (iOS 26 system type, glass controls, parallax push, modal sheets).

Light and dark differ only in tokens.

## Data and credits

- Routes and aircraft: [OpenFlights](https://openflights.org/data) (ODbL)
- Airports: [OurAirports](https://ourairports.com/data/) (public domain)
- Illustrations: [Microsoft Fluent Emoji 3D](https://github.com/microsoft/fluentui-emoji) (MIT)

A "Charter" is a route that isn't in the dataset, flown as a one-off. Airline liveries are generic.

## Run

```sh
flutter pub get
flutter run -d macos   # or: chrome, linux, windows, an Android/iOS device
flutter test
```
