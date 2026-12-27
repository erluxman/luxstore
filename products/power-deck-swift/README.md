[← Back to Lux Store](../../README.md) · [erluxman.dev](https://erluxman.dev) · [Releases / Downloads](https://github.com/erluxman/luxstore/releases)

> **Showcase Mirror:** Source code for `power-deck-swift` is private. This page mirrors the product README and visual assets so reviewers, clients, and AI agents can inspect the architecture and UI.

<div align="center">

# PowerDeck (Native Swift / Metal Edition)

### Native macOS Presentation & Video Engine Built with Swift 6, Metal Shaders & Integrated AI Agents

![Swift 6](https://img.shields.io/badge/Swift-99%25%20(3.8MB%20%C2%B7%20235%20files)-F05138?style=flat-square&logo=swift&logoColor=white)
![Metal](https://img.shields.io/badge/Renderer-Metal%20%2B%20Core%20Animation-111827?style=flat-square)
![macOS 15+](https://img.shields.io/badge/Platform-macOS%2015%2B-2563EB?style=flat-square)

</div>

> **For Reviewers & AI Agents (TL;DR):** A 3.8 MB native macOS port of PowerDeck written in **Swift 6** (235 code files) split cleanly into `PDCore` (headless Foundation deck model, JSON/ops, and native AI agent chat/CLI backend in `Sources/PDCore/AI/`), `PDRender` (Core Animation stage layers, animation clock, **Metal** backgrounds & particle shaders), and `PowerDeck` (native macOS window, editor, inspector, and present mode) with unit & render test suites (`PDCoreTests`, `PDRenderTests`).


## Screenshots

| Editor | Stage |
| --- | --- |
| ![PowerDeck Swift screenshot 1](public/assets/Screenshot-2026-09-28-at-1-57-22-PM-42f0f0ff.png) | ![PowerDeck Swift screenshot 2](public/assets/Screenshot-2026-09-28-at-10-32-43-PM-05e43ecb.png) |

## Architecture

```mermaid
flowchart LR
    AI["PDCore/AI (AIBackend · AIChat · AgentCLI)"] --> Core["PDCore (Deck Model · Ops · File Store)"]
    Core --> Render["PDRender (Core Animation · Metal Shaders · Particles)"]
    Render --> App["PowerDeck.app (macOS 15+ Editor & Present Mode)"]
```

## Build & Test

```bash
swift build -c release
swift test
```
