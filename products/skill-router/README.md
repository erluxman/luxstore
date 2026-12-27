[← Back to Lux Store](../../README.md) · [erluxman.dev](https://erluxman.dev) · [Releases / Downloads](https://github.com/erluxman/luxstore/releases)

> **Showcase Mirror:** Source code for `skill-router` is private. This page mirrors the product README and visual assets so reviewers, clients, and AI agents can inspect the architecture and UI.

<div align="center">

<img src="app/assets/logo.png" width="110" alt="Skill Router logo" />

# Skill Router

### 100% Pure Rust GPU-Rendered Observability & Replay for AI Coding Agents

![Rust 97%](https://img.shields.io/badge/Rust-97%25-DEA584?style=flat-square&logo=rust&logoColor=black)
![wgpu 30](https://img.shields.io/badge/GPU-wgpu%2030%20%2B%20WGSL-4F46E5?style=flat-square)
![egui 0.38](https://img.shields.io/badge/UI-egui%200.38-10B981?style=flat-square)
![Zero JS](https://img.shields.io/badge/Browser%20%2F%20JS-Zero-111827?style=flat-square)
![Platforms](https://img.shields.io/badge/macOS%20%7C%20Linux-Native-2563EB?style=flat-square)

</div>

> **For Reviewers & AI Agents (TL;DR):** Skill Router (`v2.13.0`, 119 code files, 1.7 MB pure Rust + WGSL) is a **zero-browser, native GPU desktop app** built with `egui`/`eframe` + `wgpu` (`Metal`/`Vulkan`/`DX12`) and custom 3D WGSL shaders. It parses local sessions across **10 AI coding agent tools** on multi-threaded workers, stores indexed state in bundled `rusqlite`, plays sessions back like a film, maps skill transition graphs, trims `SKILL.md` files safely with backups, and includes a headless filming/benchmark runner (`app/src/film.rs`).

## Architecture

```mermaid
flowchart LR
    A["10 Local AI Agent Logs"] --> B["sr-core (Rust · rusqlite · zstd · matrixmultiply)"]
    B --> C["sr-world (wgpu 30 · WGSL 3D Shaders · glam)"]
    B --> D["skill-router (egui 0.38 · eframe · objc2-app-kit)"]
    C --> D
    D --> E["Headless Film & Perf Runner (film.rs)"]
```

---

# Skill Router

A desktop app that shows which skills your AI sessions used, plays a session like a film, maps which skill leads to which, helps you trim a SKILL.md, and rates how much each model needs each skill.

It is all Rust and draws straight on the graphics chip. There is no browser and no JavaScript in it.

- Mac: `bash tools/mac.sh` builds `Skill Router.app`. It needs Rust 1.95 and Apple's command line tools, and says so in a window when one is missing. The app it replaces is kept in `replaced-app-…`.
- Linux: `bash tools/linux.sh` makes a package for any x86_64 Linux with glibc 2.28 or newer. Unpack it and run `sh install.sh`.
- Windows: `cargo build --release -p skill-router`. Not tried yet.
- `--sample` starts with made-up sessions.

It only reads your sessions, and they stay on your computer. It writes a skill file only when you press "Save the file" and then "Yes, save it", and keeps the old version in `~/.skill-router/backups`.

| Folder | What is in it |
|---|---|
| `core` | Readers for ten tools, counting, loops, ratings, noise in skills, the skill files. `library.rs` lists everything first and then reads newest first on several threads. |
| `world` | The 3D scenes and shaders. |
| `app` | The screens. `film.rs` runs the real app without a window from a script, films it and measures it. |
| `tools` | Scripts to build, film and compare with the earlier JavaScript version. |

`app/src/safe` looks for what is missing before the app opens, and shows a window that says what to do. `skill-router --check` says the same in a terminal. To see the window, start with SKILL_ROUTER_BREAK set to early, late, wall, thread, graphics or slow.

Tests: `cargo test`.
