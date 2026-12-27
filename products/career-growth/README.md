[← Back to Lux Store](../../README.md) · [erluxman.dev](https://erluxman.dev) · [Releases / Downloads](https://github.com/erluxman/luxstore/releases)

> **Showcase Mirror:** Source code for `career-growth` is private. This page mirrors the product README and visual assets so reviewers, clients, and AI agents can inspect the architecture and UI.

# Career Growth (Job Journey)

A career and job-search companion: pick a target role, see the roads to it, send good applications, learn from every
reply, and keep the numbers you can move. Built as a local-first cross-platform system combining a **Flutter UI** (`app/`), a threaded **Rust core engine** (`core/`), native **Kotlin Jetpack Compose home-screen widgets**, and a **Rust-compiled Cloudflare Workers gateway** (`gateway/`).

### Architecture & Implementation Status

| Layer | Stack | Highlights |
| :--- | :--- | :--- |
| **Client UI (`app/`)** | Flutter / Dart 3 (`flutter_riverpod 3.5`, `go_router 18`, `freezed`) + **Kotlin Jetpack Compose** | Cross-platform UI bridged via `flutter_rust_bridge 2.13` & `native_toolchain_rust`, plus native Android Compose home widgets (`WidgetChannel.kt`) and integration tests. |
| **Local Core (`core/`)** | **Rust workspace (`#![forbid(unsafe_code)]`)** + bundled `rusqlite` | Threaded local `Vault` & `Engine` (`cg-core`, `cg-app`, `cg-api`, `cg-connector`) with a permissioned **`AgentDoor`** (`query` / `propose` with user consent & budget guardrails). |
| **Edge Gateway (`gateway/`)** | **Rust Cloudflare Worker (`worker-build`)** + **R2** + **D1** + **WorkOS** | Edge sync payloads (`PAYLOADS` R2 bucket), subscription/plan storage (`PLANS` D1 SQLite migrations), and WorkOS auth. |

- Prototype: open ``docs/design/prototype/index.html`` *(private repo)* in a browser (no build step).
- Architecture and data model: ``docs/ARCHITECTURE.md`` *(private repo)*, ``docs/DATA-MODEL.md`` *(private repo)*.
- Decisions: ``docs/decisions/REV-S.md`` *(private repo)*. Owner rules: ``learning.md`` *(private repo)*.

## A look inside

| | |
|---|---|
| **Today**: the day's tasks, week plan and your own to-dos ![Today](docs/design/gallery/today-desktop.png) | **Radar › Careers**: every role you could aim for, by its gap ![Careers radar](docs/design/gallery/radar-careers-desktop.png) |
| **Radar › People**: who can help, by how deep you've gone ![People radar](docs/design/gallery/radar-people-desktop.png) | **Apply › To send**: ready jobs and the roads in (referral, founder, apply) ![To send](docs/design/gallery/apply-send-desktop.png) |
| **After a no**: your own numbers, the jobs it unlocks, when an offer is likely ![Rejection sheet](docs/design/gallery/rejection-curve-desktop.png) | **Island map**: 2–3 roads to a target, marked as estimates ![Island roads](docs/design/gallery/island-roads-desktop.png) |

On a phone:

| Today | Radar › Jobs | People | Your career skill |
|---|---|---|---|
| ![Today on a phone](docs/design/gallery/today-phone.png) | ![Jobs radar on a phone](docs/design/gallery/radar-jobs-phone.png) | ![People on a phone](docs/design/gallery/people-phone.png) | ![Skill page on a phone](docs/design/gallery/skill-phone.png) |
