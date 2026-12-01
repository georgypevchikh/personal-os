# Personal OS

[![ci](https://github.com/georgypevchikh/personal-os/actions/workflows/ci.yml/badge.svg)](https://github.com/georgypevchikh/personal-os/actions/workflows/ci.yml) ![python](https://img.shields.io/badge/python-3.10%2B-3b5bdb) ![deps](https://img.shields.io/badge/dependencies-0-3b5bdb) ![license](https://img.shields.io/badge/license-MIT-3b5bdb)

**A local-first memory layer that lets AI agents work with one person across months, tools and devices — without forgetting context, repeating mistakes, or leaking anything private.**

Plain Markdown + git underneath, a small Python CLI (`pos`) on top. Every Claude Code session I start, in any project, begins with this memory — I have worked this way every day since May 2026. This repo is the public, generic version: the architecture, the tooling, an empty starter vault anyone can open, and the story of how each piece came to exist.

**[One-page overview →](https://georgypevchikh.github.io/personal-os/)** · **[Download the starter vault](https://github.com/georgypevchikh/personal-os/releases/latest/download/personal-os-starter.zip)** · **[Use the template](https://github.com/georgypevchikh/personal-os-starter/generate)**

<p align="center"><img src="docs/img/vault-graph.png" alt="The real vault in Obsidian's graph view: 233 notes, labels hidden" width="760"><br><sub>The real vault after six months, in Obsidian's graph view. Labels are hidden on purpose — the shape is public, the content is not.</sub></p>

## In two minutes

- **Problem.** Every AI chat starts from zero. Context lives in your head, decisions get re-litigated, and the assistant makes the same mistake twice.
- **Approach.** One source of truth per fact, loaded into every session automatically; the assistant's own mistakes logged as data; anything broken twice turned into a mechanism.
- **Evidence.** 201 commits since May 2026 · 14-block dependency graph validated on every commit · 11 decision logs · 15 catalogued assistant failure modes · cold start measured at ~10K tokens · 36 tests including end-to-end runs through real git hooks.
- **Judgment.** Some of the best decisions were *not* automating: no custom mobile bot when an existing client covered 90% for $0; no model in the loop where a script can decide.

## Why I built it

It started small: a learning vault and one instruction file, so that an AI assistant would remember what I was studying. I work only in Claude Code, and I wanted to open a new chat in any project and already be in context — what I am working on, what was decided and why, what went wrong last time.

It grew one problem at a time. When context went stale, I added a single current-state file and a hook that loads it into every session. When the assistant repeated a mistake, the mistake went into a catalog with a prevention rule. When parts of the system drifted apart, I added a health check that inspects the structure — what links to what, which owner is stale, what is broken — and later turned it into code.

Token cost was its own lesson. First I fought it: one big instruction file split into a thin entry point and focused files, cold start cut from ~5.8K to ~5.1K tokens, then a hard 8K ceiling. Then I went the other way on purpose: an agent that doesn't know a project exists costs more than a few thousand tokens of reading. The budget became 10–20K — and measured, not guessed (`pos budget`).

There are products that keep context for AI assistants. This one is mine because every rule in it answers a failure I actually had.

## What it looks like

| | |
|---|---|
| <img src="docs/img/vault-graph-context.png" alt="current-context at the centre of the graph" width="420"> | <img src="docs/img/vault-graph-decisions.png" alt="a decisions hub linking a project's notes" width="420"> |
| **`current-context` is the hub.** Everything that is true today links to it; every session starts from it. | **Decisions are first-class notes.** A project's decision hub links its hypotheses, evidence and conclusions. |

<p align="center"><img src="docs/img/architecture.svg" alt="Architecture" width="860"></p>

## Problems → mechanisms

| Problem | Mechanism |
|---|---|
| Every new chat starts from zero | `SessionStart` hook injects current state, the block graph and today's log |
| The assistant repeats mistakes | Failure-mode catalog with triggers and prevention rules, written in the same session |
| A change in one place doesn't reach the places that depend on it | Block registry + generated state + propagation contract; hook lists dependents to review |
| Backups silently stopped for 63 days | Guards may fix or fail loudly, never block silently |
| Monthly audit was a manual LLM checklist | `pos doctor`: deterministic checks, judgment left to the agent |
| Publishing a derived repo could leak private data | Allowlist build, private denylist, index-level pre-commit scan, canary-tested metrics |

Seven full stories with dates: [docs/case-studies.md](docs/case-studies.md).

<p align="center"><img src="docs/img/activity.svg" alt="Weekly commits with a 63-day outage" width="860"><br><sub>Commits record <i>changes</i> to the vault, not use: reading context at the start of a session leaves no commit. The orange gap is the silent backup outage from case study 4.</sub></p>

## Start in 5 minutes

**Without a terminal**

1. [Download the starter vault](https://github.com/georgypevchikh/personal-os/releases/latest/download/personal-os-starter.zip) and unzip it — or click [Use this template](https://github.com/georgypevchikh/personal-os-starter/generate) to get your own copy on GitHub.
2. In Obsidian: *Open folder as vault* → choose the folder.
3. Fill in `10-self/_home.md` (who you are) and `00-meta/current-context.md` (what is true right now).
4. Start Claude Code inside the folder. It reads `CLAUDE.md` and loads your context on every new session; Codex and Cursor read `AGENTS.md`.

**With the CLI** (adds validation, health checks and the commit guard)

```bash
pipx install git+https://github.com/georgypevchikh/personal-os
pos init ~/my-os --owner "Your Name"
cd ~/my-os && git add -A && git commit -m "init"   # runs the real pre-commit hook
pos doctor && pos budget
```

<p align="center"><img src="docs/img/guard-demo.svg" alt="A fresh vault commits cleanly; a leaked token is blocked" width="860"></p>

| Command | What it does |
|---|---|
| `pos init <dir>` | Scaffold a working vault: structure, rules, hooks, templates |
| `pos check --write` | Validate the block graph, refresh the generated state |
| `pos doctor` | Health check: graph integrity, stale owners, broken links, orphans, density, budget |
| `pos budget` | Token cost of a cold start, against target and ceiling |
| `pos metrics` | Aggregate-only numbers, safe to publish |
| `pos scan` | Privacy gate: secrets, e-mails, home paths, private denylist |

Python ≥ 3.10, standard library only.

## Documentation

- [Architecture](docs/architecture.md) — layers, the block graph, why plain files
- [Case studies](docs/case-studies.md) — problem → decision → mechanism, with dates
- [Evolution](docs/evolution.md) — every release and what triggered it
- [Metrics](docs/metrics.md) — measured on the real vault, with an honest reading
- [Privacy model](docs/privacy-model.md) — how this repo was built without leaking the vault
- [Roadmap](docs/roadmap.md) — dogfooding, an AI layer under a hard $5/month cap, making it usable for anyone

## Repository map

```
personal_os/        the pos CLI (graph, links, doctor, budget, metrics, privacy, init)
personal_os/kit/    starter vault that `pos init` installs (also shipped as a zip and a template repo)
tests/              unit + end-to-end tests (real git hooks in temp repos)
metrics/            aggregate snapshot of the private vault
docs/               architecture, case studies, evolution, metrics, privacy, roadmap
site/               one-page overview (published with GitHub Pages)
```

## Limitations

- One daily user so far; external users are the next milestone.
- The starter vault is empty by design. Most of the value — rules, calibration, failure modes — accumulates with use.
- Semantic propagation (does this change alter a public claim?) is still done by the agent following a contract, not verified by code.
- Token counts are local estimates, not provider-exact.

## Author

Designed, built and used daily by **Georgy Pevchikh** — [LinkedIn](https://www.linkedin.com/in/georgy-pevchikh-b84967406/) · [GitHub](https://github.com/georgypevchikh).

MIT License.
