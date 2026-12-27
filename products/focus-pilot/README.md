[← Back to Lux Store](../../README.md) · [Hire the Builder](https://erluxman.dev)

<div align="center">

# Focus Pilot *(Captain Focus)*

### Put your phone face down and fly a real route. Pick it up mid-flight and hit turbulence — land cleanly to log hours and passport stamps.

[![Early Access](https://img.shields.io/badge/Early_Access-DM_%40erluxman-FF7E57?style=for-the-badge)](https://x.com/erluxman)
&nbsp;
[![Portfolio](https://img.shields.io/badge/Built_by-erluxman.dev-19191D?style=for-the-badge)](https://erluxman.dev)

![Flutter](https://img.shields.io/badge/Mobile-Flutter%20(iOS%20%2B%20Android)-02569B?style=flat-square&logo=flutter&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Backend-Hono%204.7%20%2B%20CF%20Durable%20Objects-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Screens](https://img.shields.io/badge/UI%20Craft-34%20Aviation%20Screens-19191D?style=flat-square)

</div>

<br/>

<img src="assets/architecture.svg" width="100%" alt="Focus Pilot Architecture" />

---

## Why People Stick With Focus Pilot

Boring countdown timers get ignored in 3 minutes. **Focus Pilot turns deep work into a tactile, high-stakes flight ritual:**

1. **Book a real route:** Tell Focus Pilot how long you want to focus — it matches real routes from your city (e.g., **Kathmandu → Dubai**), airline, aircraft, and cabin.
2. **Board & Takeoff:** Tear the boarding pass, lay your phone flat for a level check, hold thrust until *"Positive rate"*, and lock in.
3. **Cruise & Turbulence:** Live 3D views cycle while you work; moving your phone triggers vibration + an amber turbulence warning (5 seconds to settle, or the flight is lost!).
4. **Land & Logbook:** Tap **Flare** at 20–30 ft for a landing score, earn coins & passport stamps, and snap an arrival photo of what you shipped (with automatic privacy blur for screens/docs).

---

## Screen-by-Screen Visual Showcase

| Home | Route Finder | Boarding Pass | Takeoff |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/CF100-home.jpg" width="190" alt="Home"> | <img src="docs/screenshots/CF101-route.jpg" width="190" alt="Route finder"> | <img src="docs/screenshots/CF104-pass.jpg" width="190" alt="Boarding pass"> | <img src="docs/screenshots/CF200-takeoff.jpg" width="190" alt="Takeoff"> |

| Cruise · Chase | Cruise · Moving Map | Break | Turbulence Warning |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/CF201-chase.jpg" width="190" alt="Cruise chase"> | <img src="docs/screenshots/CF205-map.jpg" width="190" alt="Moving map"> | <img src="docs/screenshots/CF207-brk.jpg" width="190" alt="Break"> | <img src="docs/screenshots/CF209-turb.jpg" width="190" alt="Turbulence"> |

| Landing Flare | Arrival | World Map (Friends) | Pilot Logbook |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/CF210-landing.jpg" width="190" alt="Landing flare"> | <img src="docs/screenshots/CF300-arrival.jpg" width="190" alt="Arrival"> | <img src="docs/screenshots/CF305-world.jpg" width="190" alt="World map"> | <img src="docs/screenshots/CF400-logbook.jpg" width="190" alt="Logbook"> |

---

## Engineering Deep Dive *(For Recruiters & CTOs)*

- **Mobile Client (`lib/`, `android/`, `ios/`):** **510 KB Dart/Flutter** implementation with custom tear gestures, safe-area boarding pass layout, native Android sign-in task routing, and flight-fidelity scenes.
- **Realtime Edge Backend (`backend/`):** TypeScript on **Cloudflare Workers** using **Hono 4.7**, **Durable Objects (`RealtimeDocHub`)** for shared world-map presence, **D1 SQL migrations**, **`jose` JWT authentication**, tracing observability, and a **`bun test`** API test suite.

---

## Interested in This Product — or the Engineer Who Built It?

| Looking to Buy / License This Product? | Hiring a Senior Mobile & AI Systems Engineer? |
| :--- | :--- |
| Want early access, a team license, or a white-label build? Reach out on [**X (@erluxman)**](https://x.com/erluxman) or [**erluxman.dev**](https://erluxman.dev). | Available for **Senior / Lead Worldwide-Remote roles** and **fractional architecture & build sprints** (Flutter · Kotlin · Rust · Electron/MCP · Cloudflare). [**Hire on Upwork (Top Rated Plus · 100% JSS)**](https://www.upwork.com/freelancers/erluxman) · [**Portfolio**](https://erluxman.dev) |
