[← Back to Lux Store](../../README.md) · [Download Binaries](https://github.com/erluxman/luxstore/releases) · [Hire the Builder](https://erluxman.dev)

<div align="center">

<img src="app/window/icon.svg" width="88" alt="System Visualizer icon" />

# System Visualizer

### See every screen, every user action, and every data path in your codebase — without running a line of code or sending anything to the cloud.

[![Download macOS & Linux](https://img.shields.io/badge/⬇_Download-macOS_%26_Arch_Linux-FF7E57?style=for-the-badge)](https://github.com/erluxman/luxstore/releases)
&nbsp;
[![Portfolio](https://img.shields.io/badge/Built_by-erluxman.dev-19191D?style=for-the-badge)](https://erluxman.dev)

![Rust 69%](https://img.shields.io/badge/Core-Rust%20Static%20Analyzer-DEA584?style=flat-square&logo=rust&logoColor=black)
![Electron 45](https://img.shields.io/badge/Desktop-Electron%2045%20%2B%20React%2019-47848F?style=flat-square&logo=electron&logoColor=white)
![Zero Cloud](https://img.shields.io/badge/Privacy-100%25%20Local%20(Zero%20Cloud)-10B981?style=flat-square)
![Multi-Language](https://img.shields.io/badge/Reads-Flutter%20%C2%B7%20React%20%C2%B7%20CF%20Workers%20%C2%B7%20Android%2FiOS%20%C2%B7%20Python-2563EB?style=flat-square)

</div>

<br/>

<img src="assets/architecture.svg" width="100%" alt="System Visualizer Architecture Diagram" />

---

## Why Teams & Developers Use It

Onboarding onto an unfamiliar mobile + backend codebase takes weeks of grepping across screens, state stores, API routes, and database handlers. **System Visualizer turns any repo into an interactive system map in seconds:**

- **Instant end-to-end traceability:** Run `system-visualizer init` and see every UI screen, button/action, network hop, and storage touchpoint in one graph.
- **Simulate failure modes before prod:** Run `system-visualizer play <action-id> --off network` to see how a flow behaves when offline or when a service degrades.
- **Air-gap & enterprise safe:** Zero LLM tokens required, zero code execution, zero telemetry — **nothing leaves your machine**.
- **CI drift detection:** Add `system-visualizer scan --check` to catch stale architecture maps in pull requests.

---

## Try It Now (Public Binaries)

- **macOS (Apple Silicon, macOS 13+):** Download `System-Visualizer-*-mac-arm64.zip` from [**Lux Store Releases**](https://github.com/erluxman/luxstore/releases), unpack, and open — offers to move to `/Applications` and install the `system-visualizer` CLI.
- **Arch / Omarchy Linux:** `sudo pacman -U system-visualizer-*.pkg.tar.zst`

```bash
system-visualizer init                  # scan repo & write .system-visualizer/map.json
system-visualizer open                  # explore screens & action flows visually
system-visualizer play <id> --off net   # simulate offline / degraded behavior
system-visualizer scan --check          # fail CI when saved architecture map drifts
```

---

## Engineering Deep Dive *(For Recruiters & CTOs)*

| Dimension | Implementation Details *(Code-Verified)* |
| :--- | :--- |
| **Static Analysis Core** | **2.56 MB Rust workspace (`crates/*`, 69% of codebase)** parsing Dart/Flutter, React/Next.js, Cloudflare Workers, Node, Firebase Functions, Native Android/iOS, Java, and Python. |
| **Desktop & Web UI** | **Electron 45 + React 19 + Vite 8 + TypeScript 7** (`app/web`, `app/window`) + Node CLI (`cli/`). |
| **Self-Healing Runtime** | Bundles its own Electron, Rust reader, `gh`, and Linux shared-library fallbacks; pre-flight startup guard logs diagnostics to `~/.cache/system-visualizer/last-start.log` if system libs break after OS updates. |
| **Release Engineering** | Cross-built on Linux with `rcodesign` Apple signing/notarization support, `pacman` `.pkg.tar.zst` packaging, license bundling (`licenses.py`), and automatic GitHub Release update checks against `erluxman/luxstore`. |

> *Source code is private. Public binaries are live in Releases; walkthroughs and team licensing available on request.*

---

## Interested in This Product — or the Engineer Who Built It?

| Looking to Buy / License This Product? | Hiring a Senior Mobile & AI Systems Engineer? |
| :--- | :--- |
| Want early access, a team license, or a white-label build? Reach out on [**X (@erluxman)**](https://x.com/erluxman) or [**erluxman.dev**](https://erluxman.dev). | Available for **Senior / Lead Worldwide-Remote roles** and **fractional architecture & build sprints** (Flutter · Kotlin · Rust · Electron/MCP · Cloudflare). [**Hire on Upwork (Top Rated Plus · 100% JSS)**](https://www.upwork.com/freelancers/erluxman) · [**Portfolio**](https://erluxman.dev) |
