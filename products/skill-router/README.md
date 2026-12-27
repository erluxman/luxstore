[← Back to Lux Store](../../README.md) · [Companion OSS Hooks](https://github.com/erluxman/skills_router) · [Hire the Builder](https://erluxman.dev)

<div align="center">

<img src="app/assets/logo.png" width="96" alt="Skill Router logo" />

# Skill Router Desktop (`v2.13`)

### X-ray vision for AI coding agents — replay sessions like a film, see which skills actually earned their tokens, and cut prompt bloat. Built in 100% pure Rust on the GPU.

[![Request Early Access](https://img.shields.io/badge/Early_Access-DM_%40erluxman-FF7E57?style=for-the-badge)](https://x.com/erluxman)
&nbsp;
[![Portfolio](https://img.shields.io/badge/Built_by-erluxman.dev-19191D?style=for-the-badge)](https://erluxman.dev)

![Rust 97%](https://img.shields.io/badge/Rust-97%25%20(1.7MB%20%C2%B7%20119%20files)-DEA584?style=flat-square&logo=rust&logoColor=black)
![GPU](https://img.shields.io/badge/GPU-wgpu%2030%20%2B%20WGSL%203D%20Shaders-4F46E5?style=flat-square)
![UI](https://img.shields.io/badge/UI-egui%200.38%20(Zero%20Browser%2FJS)-10B981?style=flat-square)
![DB](https://img.shields.io/badge/Index-Bundled%20rusqlite%20%2B%20zstd-2563EB?style=flat-square)

</div>

<br/>

<img src="assets/architecture.svg" width="100%" alt="Skill Router Architecture Diagram" />

---

## The Product Pitch: Stop Flying Blind With Agent Skills

Teams using Claude Code, Codex, and multi-agent skills pack thousands of tokens into `SKILL.md` files without knowing which instructions fire, which loop endlessly, or which models ignore them. **Skill Router fixes agent observability locally:**

- **Replay any AI session like a film:** Step through skill activations, tool calls, and handoff transitions across **10 AI coding agent tools**.
- **Cut dead skill weight:** Spot noisy or unused instructions, trim `SKILL.md` in-app with explicit confirmation and automatic `~/.skill-router/backups` snapshots.
- **Model-vs-Skill ratings:** Measure which models actually depend on which skills so you optimize context cost without breaking quality.
- **Zero-Electron speed:** No Chromium, no Node, no JavaScript — draws straight to Metal/Vulkan/DX12 at native frame rates.

---

## Engineering Deep Dive *(For Recruiters & CTOs)*

| Crate / Layer | Verified Technical Stack & Engineering Decisions |
| :--- | :--- |
| **`core` (`sr-core`)** | Rust 2024 edition: parallel newest-first log ingestion (`library.rs`), parsers for 10 agent tools, bundled **`rusqlite 0.37`**, **`zstd`**, **`fancy-regex`**, **`sha2`**, and **`matrixmultiply`** for scoring/ranking. |
| **`world` (`sr-world`)** | Custom **3D WGSL shaders** rendered via **`wgpu 30`** (`Metal`, `Vulkan`, `DX12`), **`glam 0.30`**, and **`bytemuck`**. |
| **`app` (`skill-router`)** | **`egui 0.38` + `eframe` + `egui-wgpu`** with native macOS integration (`objc2`, `objc2-app-kit`, `winit`, `raw-window-handle`), startup fault-injection & doctor (`app/src/safe`), and a **headless filming & performance harness (`app/src/film.rs`)** that renders & benchmarks real app frames scriptably without a window. |
| **Packaging** | Native `Skill Router.app` bundle (`tools/mac.sh`) and portable x86_64 glibc 2.28+ Linux installer (`tools/linux.sh`). |

> *Source code is private (`v2.13.0`). See the public companion hook router at [erluxman/skills_router](https://github.com/erluxman/skills_router).*

---

## Interested in This Product — or the Engineer Who Built It?

| Looking to Buy / License This Product? | Hiring a Senior Mobile & AI Systems Engineer? |
| :--- | :--- |
| Want early access, a team license, or a white-label build? Reach out on [**X (@erluxman)**](https://x.com/erluxman) or [**erluxman.dev**](https://erluxman.dev). | Available for **Senior / Lead Worldwide-Remote roles** and **fractional architecture & build sprints** (Flutter · Kotlin · Rust · Electron/MCP · Cloudflare). [**Hire on Upwork (Top Rated Plus · 100% JSS)**](https://www.upwork.com/freelancers/erluxman) · [**Portfolio**](https://erluxman.dev) |
