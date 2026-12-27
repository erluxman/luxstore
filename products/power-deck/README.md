[← Back to Lux Store](../../README.md) · [Swift/Metal Edition](../power-deck-swift/README.md) · [Just Imagine](../imagine/README.md) · [Hire the Builder](https://erluxman.dev)

<div align="center">

<img src="electron/icon.png" width="110" alt="PowerDeck app icon" />

# PowerDeck

### The local-first presentation & video studio where you and your AI agents co-edit the same deck live over MCP.

[![Request Demo / Early Access](https://img.shields.io/badge/Request_Demo-DM_%40erluxman-FF7E57?style=for-the-badge)](https://x.com/erluxman)
&nbsp;
[![Portfolio](https://img.shields.io/badge/Built_by-erluxman.dev-19191D?style=for-the-badge)](https://erluxman.dev)

![TypeScript](https://img.shields.io/badge/Codebase-26.7MB%20TS%20(2100%2B%20files%20%C2%B7%20450%2B%20PRs)-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MCP Server](https://img.shields.io/badge/AI-Native%20MCP%20Server%20(Claude%20%2B%20Codex)-8B5CF6?style=flat-square)
![Android ML](https://img.shields.io/badge/Android%20Cam-CameraX%20%2B%20MediaPipe%20%2B%20TFLite-10B981?style=flat-square)
![ONNX](https://img.shields.io/badge/Local%20ML-onnxruntime--web%20%2B%20GLSL-F59E0B?style=flat-square)

</div>

<br/>

<img src="assets/architecture.svg" width="100%" alt="PowerDeck System Architecture" />

---

## Why Creators & Technical Founders Want PowerDeck

Slide tools fight version control; video editors fight automation. **PowerDeck treats every deck and video as a clean local JSON document in your Vault — editable simultaneously by you in a visual studio and by Claude Code / Codex over MCP:**

- **Real-time Human + AI co-editing:** Connect in one command (`claude mcp add powerdeck` / `codex mcp add powerdeck`) and watch your agent build slides, rewrite timelines, and adjust layouts live on screen.
- **From deck to crisp video:** Remotion-parity motion timelines, custom **GLSL shaders**, bundled **`ffmpeg`** export, and live screen/audio capture — zero cloud render queues.
- **Native Android companion camera (`com.powerdeck.cam`):** Turns your phone into a smart studio camera running **CameraX + Google MediaPipe Vision + on-device `.tflite`** segmentation locally.
- **Zero-dependency self-check:** Bundles its own `ffmpeg` & capture tools; exposes a `needs_check` MCP tool so agents detect missing dependencies cleanly.

---

## Engineering Deep Dive *(For Recruiters & CTOs)*

| Subsystem | Verified Implementation |
| :--- | :--- |
| **Editor & MCP Core** | **26.7 MB TypeScript (2,111 code files, 450+ merged PRs)**, Vite, Electron desktop launcher, Chrome extension (`extension/`), and a **native MCP server** (`npm run mcp`) exposing deck ops to external AI agents. |
| **Android On-Device ML** | Native Android companion (`android/app/build.gradle`, `compileSdk 35`) integrating **`androidx.camera:camera-camera2`**, **`com.google.mediapipe:tasks-vision`**, and uncompressed **`.tflite`** model assets. |
| **Local Browser ML & Shaders** | **`onnxruntime-web`** + `ufuzzy`/`minisearch` palette search (`docs/palette-search`) and a library of custom **GLSL motion/UI shaders** (`designs/motion/`, `designs/shaders/`). |
| **Automated Verification** | Full unit, guard, E2E, Electron live-bar, screen-recording, and capture integration suites (`test/e2e/`, `test/integration/`), plus Arch `pkgbuild` and macOS installers. |

> *Also see the native macOS [**PowerDeck Swift / Metal Edition**](../power-deck-swift/README.md) and [**Just Imagine**](../imagine/README.md) shader system.*

---

## Interested in This Product — or the Engineer Who Built It?

| Looking to Buy / License This Product? | Hiring a Senior Mobile & AI Systems Engineer? |
| :--- | :--- |
| Want early access, a team license, or a white-label build? Reach out on [**X (@erluxman)**](https://x.com/erluxman) or [**erluxman.dev**](https://erluxman.dev). | Available for **Senior / Lead Worldwide-Remote roles** and **fractional architecture & build sprints** (Flutter · Kotlin · Rust · Electron/MCP · Cloudflare). [**Hire on Upwork (Top Rated Plus · 100% JSS)**](https://www.upwork.com/freelancers/erluxman) · [**Portfolio**](https://erluxman.dev) |
