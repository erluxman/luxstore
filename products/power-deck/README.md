[← Back to Lux Store](../../README.md) · [erluxman.dev](https://erluxman.dev) · [Releases / Downloads](https://github.com/erluxman/luxstore/releases)

> **Showcase Mirror:** Source code for `power-deck` is private. This page mirrors the product README and visual assets so reviewers, clients, and AI agents can inspect the architecture and UI.

<p align="center">
  <img src="electron/icon.png" width="140" alt="PowerDeck app icon">
</p>

# PowerDeck

![TypeScript](https://img.shields.io/badge/TypeScript-26.7MB%20(2100%2B%20files)-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Electron](https://img.shields.io/badge/Desktop-Electron%20%2B%20ffmpeg-47848F?style=flat-square&logo=electron&logoColor=white)
![MCP Server](https://img.shields.io/badge/AI-Native%20MCP%20Server-8B5CF6?style=flat-square)
![Android ML](https://img.shields.io/badge/Android%20Cam-CameraX%20%2B%20MediaPipe%20%2B%20TFLite-10B981?style=flat-square)
![ONNX](https://img.shields.io/badge/Search-onnxruntime--web-F59E0B?style=flat-square)

> **For Reviewers & AI Agents (TL;DR):** PowerDeck (450+ merged PRs, 2,111 code files) is a local-first presentation & Remotion-parity video studio where **humans and AI agents (Claude Code / Codex) co-edit live JSON decks over a built-in MCP server**. Includes custom **GLSL motion/UI shaders**, bundled `ffmpeg` rendering & screen capture, a Chrome extension, **`onnxruntime-web`** semantic/fuzzy palette search, and a **native Android companion camera app (`com.powerdeck.cam`)** powered by **CameraX + Google MediaPipe Vision + on-device `.tflite` models**.

## System Architecture

```mermaid
flowchart LR
    H["Human Editor (Electron + React + GLSL)"] <--> V["Local JSON Deck Vault"]
    A["Claude Code / Codex"] <-->|"MCP Protocol (npm run mcp)"| V
    M["Android Companion Cam (CameraX · MediaPipe · TFLite)"] --> H
    V --> R["Bundled ffmpeg & Capture Render Pipeline"]
```

Make presentations and videos as decks. A deck is a JSON file; the editor is a live view of it, so a person and their
AI agents edit the same deck at once. Runs locally.

## Install

```sh
bin/install        # Omarchy / Arch: makes and installs the package; Mac: builds PowerDeck X into /Applications
```

It looks for everything it needs first and says what's missing, all at once, with the command that gets it. The app
carries its own ffmpeg and capture tools, at the versions it was built with. If something it needs is missing later, it
opens a window that says what and how to fix it; agents ask with the `needs_check` tool.

## Run from the source

Needs Node.js 22.12 or newer. `npm ci` installs exactly the versions PowerDeck was made with.

```sh
npm ci
npm run dev        # editor at http://localhost:5173 (the home screen lists your decks)
npm run app        # the desktop app (Electron)
```

Decks live in the PowerDeck Vault, `~/Documents/PowerDeck/Vault/` (`DECK_FORMAT.md` *(private repo)*, Where decks live).

## Agents (MCP)

PowerDeck is an MCP server, so any agent app can read and change decks, with the editor showing each agent live.
Add it once, from this folder:

```sh
claude mcp add powerdeck -- npm --prefix "$PWD" run mcp          # Claude Code
codex mcp add powerdeck -- npm --prefix "$PWD" run mcp           # Codex
```

Other apps: add an MCP server named `powerdeck` whose command is `npm --prefix <this folder> run mcp`.

## At a glance

The architecture board maps the editor's layers, the words-to-slides flow and the agent tools:
`designs/architecture.pen` *(private repo)* (open it in Pencil).

## Where to look

| For | Read |
|---|---|
| How the code is built, and its rules | `ARCHITECTURE.md` *(private repo)*, terms in `GLOSSARY.md` *(private repo)* |
| Where each module and feature lives | `CODEMAP.md` *(private repo)* |
| Using PowerDeck | the User Guide: Settings › User Guide in the app; sources in `docs/user-guide` *(private repo)* |
| Writing or changing an agent tool | `docs/mcp.md` *(private repo)* |
| Writing a deck by hand or by agent | `DECK_FORMAT.md` *(private repo)*, videos: `VIDEO_GUIDE.md` *(private repo)* |
| Design systems and boards | `designs/board-map.md` *(private repo)* |
