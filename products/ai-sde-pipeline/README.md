[← Back to Lux Store](../../README.md) · [erluxman.dev](https://erluxman.dev) · [Releases / Downloads](https://github.com/erluxman/luxstore/releases)

> **Showcase Mirror:** Source code for `ai_sde_pipeline` is private. This page mirrors the product README and visual assets so reviewers, clients, and AI agents can inspect the architecture and UI.

<div align="center">

# AI SDE Pipeline (`sdlc`)

### Observable AI-Assisted Software Engineering TUI with Local Ollama Auto-Fallback & Stage Quality Scoring

![Python 100%](https://img.shields.io/badge/Python-100%25%20(106%20files)-3776AB?style=flat-square&logo=python&logoColor=white)
![Local AI](https://img.shields.io/badge/Models-Anthropic%20%2B%20Local%20Ollama-10B981?style=flat-square)
![TUI](https://img.shields.io/badge/UI-Textual%20%2B%20Rich%20%2B%20Typer-8B5CF6?style=flat-square)
![Structured](https://img.shields.io/badge/Outputs-Pydantic%20%2B%20Instructor-F59E0B?style=flat-square)

</div>

> **For Reviewers & AI Agents (TL;DR):** Observable multi-stage AI software engineering pipeline (429 KB Python, 106 code files) built with `Textual`, `Pydantic`, `Instructor`, **Anthropic SDK**, and **local `Ollama` with automatic fallback**. Evaluates and scores every stage output for **vagueness, ambiguity, and inconsistency** before advancing from spec → test stubs → scaffold → code generation.

```mermaid
flowchart LR
    S["Spec Input"] --> Q["Stage Quality Scorer (Vagueness / Ambiguity / Consistency)"]
    Q --> T["Test Stubs"] --> SC["Scaffold"] --> C["Code Generation"]
    LLM["Anthropic API ↔ Local Ollama Auto-Fallback"] -.-> Q
```

---

# sdlc — AI Software Development Pipeline

A terminal pipeline that brings quality and consistency to software engineering — every stage of a task (feature, bug fix, refactor) is visible, editable, and resumable. The TUI is the product; the AI is just one of the tools the pipeline uses.

## Design Principles

- **Jupyter Notebook for software engineering** — every stage's output is visible and debuggable
- **The pipeline is the product** — not the LLM
- **Filesystem artifact store** — every artifact, prompt, and attempt preserved
- **TUI-first** — SSH-accessible from any device via Textual
- **Three modes** — `feature` / `bugfix` / `refactor`
- **Local + frontier model split** — low-stakes stages use Ollama, high-stakes stages use Claude

## Quick Start

```bash
# Install
uv pip install -e ".[dev]"

# Run all tests
pytest

# >>> See it without any LLM at all — fully-populated demo run + TUI <<<
sdlc demo
# (j/k to navigate, q to quit)

# >>> Launch interactively — opens a launcher TUI for new-vs-existing project <<<
sdlc

# Inspect the per-stage provider routing
sdlc settings

# Write a starter sdlc.yaml so you can pin per-stage providers
sdlc init

# Headless mock run (no network, no `claude` CLI needed)
sdlc run "Add JWT auth to /api/users" --mock --no-tui --auto

# Real interactive run (uses local `claude` CLI by default)
sdlc run "Add JWT auth to /api/users"

# With codebase context injection
sdlc run "Fix the login timeout bug" --mode bugfix --project /path/to/project

# Resume an existing run
sdlc resume run_003

# Inspect runs
sdlc list
sdlc show run_003
```

## Providers

sdlc supports five providers and picks per stage:

| Provider | Source | Cost | When to use |
|---|---|---|---|
| **`claude_cli`** *(default if installed)* | Local `claude` binary (Claude Code) | Subscription | Frontier-quality, uses your Claude Code subscription, no API key needed |
| **`opencode`** *(fallback default)* | Local `opencode` binary | Whatever you've authed | Open-source alternative — same frontier-quality, your choice of provider |
| `anthropic` | Anthropic SDK | Per-token | When you want the API directly (no subscription) |
| `ollama` | Local Ollama (`qwen2.5-coder:7b`) | Free | Low-stakes stages — test stubs, scaffold, deploy prep |
| `mock` | In-memory canned responses | Free | Testing, demos, dry runs |

Auto-detection order: `claude_cli` → `opencode` → `anthropic`. Override in `sdlc.yaml`.

By default sdlc auto-detects: if `claude` is on your PATH, frontier stages use it; otherwise it falls back to the Anthropic API.

Override per-stage in `sdlc.yaml`:

```yaml
default_provider: claude_cli   # or "" to auto-detect
local_provider: ollama

stage_providers:
  # mix and match — sdlc.yaml > defaults
  requirements: claude_cli
  design: claude_cli
  test_stubs: ollama
  code_gen: anthropic         # use API for the highest-stakes stage
  review: claude_cli
```

Run `sdlc settings` to see exactly which provider each stage will use. Run `sdlc settings --edit` to open a TUI where you can change them.

## The full closed loop

```bash
# 1) Open the launcher; pick task + mode + project path
$ sdlc

# 2) For each stage:
#    - stage runs (using the per-stage provider from sdlc.yaml)
#    - output is shown in the right pane (markdown rendered)
#    - press `e` to open $EDITOR on output.md
#    - edits, diff, and change log are persisted to the stage dir
#    - press `n` to advance
#    - press `r` to retry (re-run the stage)
#    - press `s` to skip
#    - press `a` to abort
#
# 3) On completion, generated source files (code_gen / scaffold / test_stubs /
#    deploy_prep extra_artifacts) are materialized into --target.
#
# 4) Audit trail per stage:
#    .pipeline/run_NNN/stage_K_*/
#      output.md             ← current artifact (may include user edits)
#      output.original.md    ← preserved LLM output before any edits
#      prompt.txt            ← exact prompt that produced this
#      status.json           ← model, tokens, cost, duration
#      edits.diff            ← unified diff of every user edit
#      change_log.json       ← structured per-edit log
#      attempts/             ← previous retry attempts
```

The target directory gets a `.sdlc-materialize.json` manifest listing every file written and which stage produced it.

## The Demo

`sdlc demo` materialises a finished feature-mode run for the task
"Add JWT authentication to /api/users" and opens the TUI so you can
navigate the result. Every stage has real markdown content; the
test-stubs, scaffold, code-gen, and deploy-prep stages also extract
real source files into their stage directories. Try:

```bash
sdlc demo --no-tui                       # just create the run on disk
ls .pipeline-demo/run_001/               # all 7 stage dirs
cat .pipeline-demo/run_001/stage_5_code_gen/src/auth/tokens.py
sdlc show run_001 --dir .pipeline-demo   # status table
```

## Pipeline Modes

### `feature` — 7 stages
```
Requirements → Design → Test Stubs → Scaffold → Code Gen → Review → Deploy Prep
```

### `bugfix` — 6 stages
```
Reproduce → Root Cause → Fix Plan → Code Fix → Regression Tests → Review
```

### `refactor` — 5 stages
```
Audit → Plan → Code Changes → Test Coverage → Review
```

## Artifact Store Layout

```
.pipeline/
  run_001/
    metadata.json            ← Human-readable run snapshot
    run.json                 ← Full Pydantic dump (resume source of truth)
    stage_1_requirements/
      output.md              ← Primary artifact
      status.json            ← Status, model, tokens, cost, duration
      prompt.txt             ← Exact prompt sent (editable for retry)
      attempts/              ← Previous attempts preserved, never deleted
        attempt_1.md
        attempt_2.md
    stage_2_design/
      ...
```

## TUI Controls

| Key | Action |
|-----|--------|
| `n` | Advance / Next |
| `r` | Retry current stage |
| `e` | Edit (mark artifact as user-edited and advance) |
| `s` | Skip current stage |
| `a` | Abort the pipeline |
| `j` / `k` | Move between stages in the list |
| `q` | Quit |

The status bar at the bottom shows the running totals (stages complete, tokens, cost) and the current gate prompt.

## Architecture

```
src/sdlc/
├── models/        Pydantic models — Stage, Run, Artifact, Status
├── store/         Filesystem artifact store
├── context/       Codebase context — file tree, related files, git diff
├── llm/           Provider abstraction (Anthropic, Ollama, Mock)
├── runner/        Stage execution engine
├── stages/        Concrete stage implementations per mode
│   ├── feature/
│   ├── bugfix/
│   └── refactor/
├── pipeline/      Pipeline orchestration (async generator + gates)
├── tui/           Textual TUI app
│   ├── app.py
│   ├── driver.py     Pipeline driver as Textual worker
│   ├── messages.py   Inter-component messages
│   └── widgets/
├── config.py      sdlc.yaml loader
├── cli.py         Typer CLI entry point
└── __main__.py    python -m sdlc
```

## Codebase Context Injection

When you pass `--project /path/to/code`, the pipeline gathers:

- **File tree** — flat list of all source files (with sensible ignores)
- **Related files** — keyword-scored matches against the task description, with snippet extracts of the matching lines
- **Existing tests summary** — `path::function` listings for `test_*.py` files
- **Recent git diff** — `git diff HEAD` output if the project is a git repo

This context is automatically injected into stages that benefit from it: `design`, `code_gen`, `review`, `root_cause`, `fix_plan`, `code_fix`, `audit`, `refactor_plan`, `code_changes`. Low-stakes stages (test stubs, scaffold, deploy prep) do not receive it, keeping their prompts focused.

## Backend Choice: Python

- Textual gives us a reactive, async, SSH-compatible TUI
- Pydantic v2 gives us schema-validated artifacts at every stage
- Anthropic SDK + Ollama clients are both first-class
- Typer + Rich give us a polished CLI in <200 LOC
- `uv pip install -e ".[dev]"` then `pytest` runs the full suite in ~6 seconds

## License

MIT
