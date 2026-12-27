[← Back to Lux Store](../../README.md) · [erluxman.dev](https://erluxman.dev) · [Releases / Downloads](https://github.com/erluxman/luxstore/releases)

> **Showcase Mirror:** Source code for `system-visualizer` is private. This page mirrors the product README and visual assets so reviewers, clients, and AI agents can inspect the architecture and UI.

<div align="center">

<img src="app/window/icon.svg" width="96" alt="System Visualizer icon" />

# System Visualizer

### Local-Only Multi-Language Static Code Analyzer & Interactive System Flow Player

![Rust 69%](https://img.shields.io/badge/Core-Rust%20Static%20Analyzer-DEA584?style=flat-square&logo=rust&logoColor=black)
![Electron 45](https://img.shields.io/badge/Desktop-Electron%2045%20%2B%20React%2019-47848F?style=flat-square&logo=electron&logoColor=white)
![Privacy](https://img.shields.io/badge/Cloud%20Calls-Zero%20(100%25%20Local)-10B981?style=flat-square)
![Downloads](https://img.shields.io/badge/Binaries-erluxman%2Fluxstore-6366F1?style=flat-square)

</div>

> **For Reviewers & AI Agents (TL;DR):** System Visualizer (335 code files — 2.56 MB Rust + 776 KB TypeScript) statically analyzes **Dart/Flutter, React/Next.js, Cloudflare Workers, Node, Firebase Functions, Native Android/iOS, Java, and Python** projects with **zero execution and zero cloud egress**. It outputs `.system-visualizer/map.json` mapping every UI screen, action, and backend/data round-trip, simulates offline/failure modes (`play <action> --off network`), and ships as signed macOS (Apple Silicon via `rcodesign`) and Arch/Omarchy (`pacman`) packages with GitHub-release auto-updates via `erluxman/luxstore`.

## Architecture

```mermaid
flowchart LR
    A["Local Repo (Flutter / React / CF Workers / Android / iOS / Python)"] --> B["Rust Static Analyzer (crates/*)"]
    B --> C[".system-visualizer/map.json"]
    C --> D["CLI (system-visualizer)"]
    C --> E["Desktop UI (Electron 45 · React 19 · Vite 8)"]
    E --> F["Auto-Updater (erluxman/luxstore Releases)"]
```

---

# System Visualizer

Run `system-visualizer init` in a project. It reads the code and writes a map of every screen, every action on it, and the path each action takes to the data and back. Nothing in the project is run, no model is used, and nothing of it leaves the computer.

It reads Dart and Flutter apps, React and Next.js apps, and backends on Cloudflare Workers, Node and Firebase Functions. The Rust core also reads native Android and iOS apps, and Java and Python backends.

```
system-visualizer init               write .system-visualizer/map.json and show it
system-visualizer open               show the map again
system-visualizer projects           list the projects you have read, the last one first
system-visualizer doctor             check Git, gh, Flutter and your projects, and say what won't work without them
system-visualizer screens            list screens and their actions
system-visualizer play <action id> --off network
system-visualizer scan --check       fail when the saved map is out of date
```

## Install it

One file for each system. Nothing has to be there first but Git.

- **Omarchy, Arch Linux**: `sudo pacman -U system-visualizer-*.pkg.tar.zst`. It is in the launcher then, and `system-visualizer` works in every terminal. To take it away: `sudo pacman -R system-visualizer`.
- **Mac with an Apple chip**, macOS 13 or newer: unpack `System-Visualizer-*-mac-arm64.zip` and open the app. It offers to move itself to Applications and to add the `system-visualizer` command.

What it needs comes along, always in the version it was made with: Electron, the reader, GitHub's own `gh`, and on Linux the libraries of the system that Electron leans on. The system's own libraries are used first. When one is missing or no longer fits, such as after an update, the app starts with those that came along.

When something is missing all the same, a window says what, what won't work without it, and how to mend it:

- before the app opens, on Linux: `system-visualizer app`, which the launcher starts, stands before the app. It needs nothing but a screen, looks whether the app is whole, and stays until it ends. The last start is written down in `~/.cache/system-visualizer/last-start.log`.
- once it is open: Git, Flutter when one of your projects needs it, a folder that can't be written to. Each is told once; the doctor always shows them.

## Make the downloads

Both are made on Linux with Rust, Node, Go, Docker, `zstd`, `zip` and `rcodesign` (`cargo install apple-codesign`), after `npm run build` in `app/web`:

```
crates/build-linux.sh && crates/build-mac.sh               # see the first lines of each for what they need
app/package/gh.sh linux amd64 app/package/out/linux/gh && app/package/gh.sh darwin arm64 app/package/out/darwin/gh
app/package/libraries.sh app/window/node_modules/electron/dist app/package/out/libraries
app/package/licenses.py                                    # the licenses of everything that comes along
cd app/window && npm run app -- --package linux && npm run app -- --package darwin   # into app/package/out
```

Without a paid Apple developer account a Mac warns about the app and wants a yes in System Settings, Privacy & Security. With one, name its certificate in `SV_APPLE_P12`, the file with the password in `SV_APPLE_P12_PASSWORD_FILE` and the key for Apple's check in `SV_APPLE_API_KEY`, and the zip opens without a warning.

The app looks for a newer version once a day, and from the Help menu, among the releases of the GitHub repo that `updates` in `app/window/package.json` names, such as `"updates": "owner/repo"`. That one line is the only setting. The repo can hold the releases of other apps too: ours have a tag such as `system-visualizer-v0.1.0-261`, and only those are looked at. A private repo is asked with the person's own GitHub sign-in. It is `erluxman/luxstore`, which is public and holds only downloads, no code. `app/package/publish.sh` puts the two downloads there as a release.

`app/package/stress.py` breaks an Arch Linux machine in some forty ways, starts the app on it, and checks what a person sees.

## Run it from here

Making the app needs Node 22.12 or newer (the app itself doesn't), and a build of the Rust program: on a Mac in `app/window/bin/system-visualizer`, or made with `cargo build --release -p sv-cli` after the page (see below). A Flutter project also needs its own Flutter version.

```
cd app/web && npm install && npm run build                 # the pages, before the Rust program
cd ../window && npm install && npm run app -- --install    # puts System Visualizer.app with the other apps of the Mac
```

Without `-- --install` the app is made at the top of this folder.

The app opens on your projects, the last one first, also those that were read in a terminal. Press one to open it, press its round arrow to read it again with your latest changes, or add a folder. While a project is read, the app and the terminal show how many files and screens are done.

While a project is open, the page notices saved files. A project that takes up to three seconds to read is read again by itself, and you stay at the same action and step; a slower one says how many files changed and waits for a press. Press a file name to open that line in your editor: VS Code, or Neovim (else Vim) in a new terminal window when VS Code is not there. The settings, beside Doctor, choose another one, Cursor and Android Studio too; so does `system-visualizer editor`. The actions you pinned and the ones you played last stand on the first page.

**Doctor**, at the top of the home screen, shows what the tool needs, what is not working and how to mend it. The “i” beside each says what won't work without it. It asks GitHub, through your own `gh`, whether you are signed in and can see your repos; nothing else in it uses the network. On Linux it also says what would keep the app from opening.

From a terminal, `init` reads the project and opens the same window:

```
cd ~/path/to/your/app
flutter pub get                                            # Flutter apps only
~/Desktop/system-viz/app/window/bin/system-visualizer init # with --entry lib/main.dart when there are several start files
```

Link that program into a folder on your `PATH` to type only `system-visualizer init`. With `--no-open`, or when its output goes to a file or a program, `init` only writes the map. Without the window it uses the browser.

`init` adds a `.system-visualizer` folder to that project and changes nothing else in it. The list of projects is kept in your computer's folder for app data (on a Mac `~/Library/Application Support/System Visualizer/projects`): names, folders and counts, no code. After you change the tool, build it again.

## Parts

- `readers/dart`: follows a Dart app from `main()`. It builds the widget tree with sets of possible values, so a shared button keeps the callback of each place that uses it. Writes facts.
- `readers/typescript`: follows React and Next.js pages and backend code, with TypeScript's own type checker. Writes the same facts. The Rust program has its own reader for these, checked against this one.
  - `tracer.ts` follows code and keeps the exact callbacks and values of each call. It knows no package.
  - `looks.ts` describes a page from its JSX and class names, and `checks.ts` reads what a form asks about its fields: HTML attributes, react-hook-form and zod.
  - `rules/` says what packages do: React, routers, databases, queues, servers. Add a package here.
  - `pages.ts` draws each page to find its controls. `entries.ts` finds routes, schedules and messages.
  - `infra.ts` reads DNS, CDN, gateways and load balancers from config files.
- `cli/src/join.ts`: connects a call to the code that answers it, across languages and repos. Both sides must have the same key.
- `cli/src/map.ts`: turns facts into the map. The map's types are in `cli/src/format.ts`.
- `cli/view`: the view, with no libraries. `stand.js` shows the screens as devices, one by one or in a grid, and `draw.js` draws each from its description in the map. `play.js` plays an action and `lanes.js` draws its path, with one lane for each part it passes. `overview.js` sums up a long path on one page. `whole.js` shows every part of the system and what it talks to. `art.js` holds the icons. Text typed into a drawn field goes through the app's own check (`cli/src/check.ts`), and the path stops where the app would. With the network off, a call fails and the path goes through the code that catches the error. `adapt.js` turns the map into what it draws. `cli/src/serve.ts` serves it to this computer only.
- `cli/src/core`: answers everything a page asks: the screens, the path of an action for the given switches and values, a field's own check, and the code of a part. `api.ts` holds the types. `system-visualizer serve` serves these answers. The Rust program (`crates/`) gives the same answers, and the window uses it when it is built. This one stays as the reference to check it against.
- `app/web`: the new page, in React and TypeScript. It has everything that `cli/view` has, and will replace it once the Rust core is there. It computes nothing: it asks `cli/src/core` and draws. `src/draw` holds the animated drawings, which are plain JavaScript, and `src/paths.ts` turns an answer into what they draw. `Changes.tsx` and `Sides.tsx` show what a pull request changes: one input played through both versions. The requests for it are in `cli/src/core/compare.ts`. Only the Rust core answers them, so the page shows this only when the core says `compares`.
- `app/window`: the desktop window, in Electron. It starts the core for a project, shows the page the core serves, and stops the core when it closes. It works nothing out by itself and lets the page go nowhere else. It uses the Rust core when there is a build of it, in `app/window/bin` or `target/release`; `SV_CORE=<program>` names another one.
  When something is missing, `needs.js` opens a window that says so; `first.js` has the offers of the first start.
- `crates/sv-needs`: the same window without Electron, for Linux, where the app can't open without some libraries. It draws itself and speaks Wayland and X11 without any library.
- `crates`: the tool in Rust. `sv-core` reads Dart and makes the map, `sv-web` reads web projects and their backends, `sv-langs` reads Python, Java, Kotlin and Swift, `sv-compare` finds paths and compares two versions, `sv-map` holds the map's types, `sv-progress` counts how far the reading is, and `sv-cli` is the program: `init`, `serve` and the page in one file.
- `cli/src/route.ts`: picks the ordered path of one action for the given switches. It has no dependencies, so the view uses the same file.

A new language needs a reader that writes the same facts.

## Work on it

Needs Node 22, and Flutter for the Dart tests. `node --test test/web.test.js` runs the web tests alone.

```
cd cli && npm install && npm test
```

The new page needs its own install. Its tests click through the built page, so they also need Playwright with a Chromium.

```
cd app/web && npm install && npm run build && npm test
cd ../../cli && node dist/cli.js serve --project ~/path/to/your/app   # prints an address and a token: open <url>/?token=<token>
```

The window needs the page's build and a core: `cargo build --release -p sv-cli` after the page's build, since the page goes into the program. A Mac program can be built on Linux with `crates/build-mac.sh`; put it in `app/window/bin/system-visualizer`. Its tests open the real window; on a server without a screen, use `xvfb-run -a npm test`.

```
cd app/window && npm install
npm start -- ~/path/to/your/app              # reads the project the first time; without a folder, it asks for one
```

The first `init` compiles the Dart reader and keeps it in `~/.cache/system-visualizer`. While changing the reader, compile it yourself and point `SV_DART_READER` at the result. `SV_DEBUG=1` prints its progress.

## What is recognised

| | |
| --- | --- |
| Pages | Next.js app and pages folders, React Router, TanStack Router |
| Calls | fetch, axios, ky, ofetch, server actions, tRPC, TanStack Query, SWR |
| Backends | Next.js routes and middleware, Hono, Express, Fastify, Koa, plain Workers and Node servers, Firebase Functions (both generations) |
| Data | D1, KV, R2, Queues, Durable Objects, Firestore, Realtime Database, PostgreSQL, MySQL, SQLite, Prisma, Drizzle, MongoDB, Supabase, Redis, S3, browser storage |
| On the way | wrangler, `vercel.json`, `firebase.json`, `next.config` rewrites, Docker Compose, nginx, Kubernetes, Terraform |

A backend in its own repo is read with `--with ../backend`, or with "Add its backend" in the window. It is remembered and read together with the project from then on, until `--without ../backend` or "Leave out" takes it off. Addresses that come from settings are looked up in `.env.example`; real `.env` files are never opened.

## Known limits

- Typed text: the checks of form fields (`validator`) and questions about a `TextEditingController` are worked out in the browser, never by running the app. A check that asks the server, saved data or a package stays open, or becomes a yes/no you choose.
- Screens show the words, controls and order from the code, in a plain style. Colours and exact sizes are not read.
- Not followed yet: Redux, GraphQL servers, NestJS, Next.js parallel routes, the React Router `app/routes` folder, plain pages without React. Rust is not read.
- A backend known only from a web dashboard, such as a DNS record nobody wrote down in the repo, can't be shown.
- When an address is a setting nobody wrote down and exactly one route in the repo fits, that route is shown as a candidate.

- When no switch answers a condition, `play` takes the side that does more and marks it as a guess.
- A button whose words are only known while the app runs is named after what it calls and the widget that holds it.
- `{}` in a data path is a value only known while the app runs.
- A path is cut at 500 steps.
- One route per function and set of values: past 250 different ways to call a function, the rest are merged.
