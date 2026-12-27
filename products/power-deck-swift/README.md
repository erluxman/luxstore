[← Back to Lux Store](../../README.md) · [PowerDeck Electron/MCP](../power-deck/README.md) · [Hire the Builder](https://erluxman.dev)

<div align="center">

# PowerDeck — Native Swift / Metal Edition

### Native macOS 15+ presentation & motion engine built in pure Swift 6, Core Animation & Metal — zero Electron overhead, built-in AI agent backend.

[![Request Demo](https://img.shields.io/badge/Request_Demo-DM_%40erluxman-FF7E57?style=for-the-badge)](https://x.com/erluxman)
&nbsp;
[![Portfolio](https://img.shields.io/badge/Built_by-erluxman.dev-19191D?style=for-the-badge)](https://erluxman.dev)

![Swift 6](https://img.shields.io/badge/Swift%206-99%25%20(3.8MB%20%C2%B7%20235%20files)-F05138?style=flat-square&logo=swift&logoColor=white)
![Metal](https://img.shields.io/badge/GPU-Metal%20%2B%20Core%20Animation-111827?style=flat-square)
![macOS 15+](https://img.shields.io/badge/Platform-macOS%2015%2B%20Native-2563EB?style=flat-square)

</div>

<br/>

<img src="assets/architecture.svg" width="100%" alt="PowerDeck Swift Architecture" />

---

## Screenshots

| Editor & Inspector | Stage & Present View |
| :---: | :---: |
| <img src="public/assets/Screenshot-2026-09-28-at-1-57-22-PM-42f0f0ff.png" width="420" alt="PowerDeck Swift editor"> | <img src="public/assets/Screenshot-2026-09-28-at-10-32-43-PM-05e43ecb.png" width="420" alt="PowerDeck Swift stage"> |

---

## Engineering Deep Dive *(For Recruiters & CTOs)*

- **Clean 3-target SwiftPM architecture (`Package.swift`, Swift 6.0):**
  - `PDCore` — Headless Foundation-only deck model, JSON serialization, ops, camera/easing math, and native AI agent integration (`AIBackend.swift`, `AIChat.swift`, `AIPrompt.swift`, `AgentCLI.swift`).
  - `PDRender` — Stage rendering engine powered by **Core Animation layers**, synchronized animation clock, **Metal** shader backgrounds, and particle systems.
  - `PowerDeck` — Native macOS 15+ executable with embedded `__TEXT/__info_plist` linker section so even raw `.build/` binaries can request camera/mic permissions cleanly.
- **Test Suites:** Dedicated `PDCoreTests` and `PDRenderTests` targets + Puppeteer visual reference harness (`scripts/ref/`).

---

## Interested in This Product — or the Engineer Who Built It?

| Looking to Buy / License This Product? | Hiring a Senior Mobile & AI Systems Engineer? |
| :--- | :--- |
| Want early access, a team license, or a white-label build? Reach out on [**X (@erluxman)**](https://x.com/erluxman) or [**erluxman.dev**](https://erluxman.dev). | Available for **Senior / Lead Worldwide-Remote roles** and **fractional architecture & build sprints** (Flutter · Kotlin · Rust · Electron/MCP · Cloudflare). [**Hire on Upwork (Top Rated Plus · 100% JSS)**](https://www.upwork.com/freelancers/erluxman) · [**Portfolio**](https://erluxman.dev) |
