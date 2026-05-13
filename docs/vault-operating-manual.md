# YourVault — Claude Operating Manual

This is an Obsidian vault wired to a **two-layer LLM knowledge system**:

- **Layer 2 — the graph** (`graphify-out/`, owned by `/graphify`): compact, semantic graph over the vault. God nodes, communities, surprising connections. Claude's default entry point for any question.
- **Layer 1 — the wiki** (`wiki/` + `index.md` + `log.md`, owned by `/ingest`): LLM-authored prose pages for god-node entities and communities. Karpathy-style. The detailed layer Claude drills into when the graph is not enough.

The two layers plus `/knowledge` (user-synthesis diary) are wired together by the `/ingest` wrapper, which is the canonical way to add a new source to the vault.

## Folder map

| Folder | Purpose | Who writes here |
|---|---|---|
| `00_inbox/` | Zero-friction capture zone. Anything unprocessed lands here first. | User (clippings, screenshots, rough notes) |
| `01_thinking/notes/` | Your own synthesis, analysis, filed answers. | `/knowledge note` writes here; user edits freely |
| `02_reference/tools/` | Documentation for tools you use (CLIs, libraries, apps). | User or Claude on request |
| `02_reference/approaches/` | Methods, patterns, frameworks, mental models. | User or Claude on request |
| `02_reference/sources/` | External knowledge — papers, articles, transcripts, docs. | User, or `/ingest` on triage from inbox |
| `03_creating/drafts/` | Content being written, not yet done. | User primarily |
| `04_published/` | Finished work archive. | User |
| `05_archive/` | Inactive content — kept for record, not in active graph. | User; **excluded from graphify** |
| `06_system/` | Templates, scripts, vault meta. **Not knowledge content.** | User/Claude for tooling; **excluded from graphify** |
| `attachments/` | Images and binary files referenced by notes. | Obsidian auto-saves here |
| `wiki/entities/` | LLM-authored page per god-node entity. | `/ingest` only; **excluded from graphify** |
| `wiki/concepts/` | LLM-authored page per community (cluster). | `/ingest` only; **excluded from graphify** |
| `graphify-out/` | Graph outputs — created by `/graphify .`. Read but do not edit. | graphify only; **excluded from graphify re-runs** |

Root-level files:

| File | Purpose | Who writes here |
|---|---|---|
| `index.md` | Content map: one-line pointer to every entity, concept, source, and filed note. | `/ingest` only; **excluded from graphify** |
| `log.md` | Append-only chronological diary (ingests, queries, reviews, sessions). | `/ingest` and `/knowledge log` |
| `Welcome.md` | Human-facing onboarding — what Obsidian shows on open. | User |
| `CLAUDE.md` | This file. | User |

## Adding new sources — use `/ingest`

`/ingest` is the one-command wrapper that keeps both layers in sync.

```
/ingest                             # BATCH: process everything in 00_inbox/ (approval-gated)
/ingest <folder>                    # BATCH: process a specific folder
/ingest <file>                      # single file
/ingest <file> --to <folder>        # override destination for a single file
/ingest --auto                      # batch without approval — trust AI classification
/ingest --dry-run                   # show the plan, do not execute
/ingest --no-wiki                   # graph only, skip wiki step
/ingest --wiki-only                 # re-author wiki from current graph state
```

**Default (and recommended) usage is `/ingest` with no arguments** — it scans `00_inbox/`, classifies each file, shows you a proposed destination table, asks once for approval, then executes the whole batch in one pass: one graphify `--update` call + one wiki authoring pass across all touched entities.

The approval gate honors the "don't auto-categorize without asking" rule without making you approve file-by-file. Reply `yes` to execute, `no` to abort, or `edit` to correct specific rows.

Under the hood `/ingest` (a) moves files from inbox to destinations, (b) runs `/graphify . --update` once for the whole batch, (c) updates the bounded set of `wiki/entities/` and `wiki/concepts/` pages that were touched, (d) refreshes `index.md`, (e) appends one batch entry to `log.md`.

**For URLs**, fall back to `/graphify add <url>` for now (URL handling in `/ingest` is not yet implemented).

## Graphify directly (when you don't want the wiki step)

```
/graphify .              # full build — first time, or after many changes
/graphify . --update     # incremental — only re-process changed files (called by /ingest)
/graphify . --watch      # auto-rebuild on code file saves (leave running)
/graphify query "..."    # ask the graph a question
/graphify path A B       # shortest concept path
/graphify explain X      # plain-language node explanation
```

Output lands at `<your-vault-path>\graphify-out\`:
- `GRAPH_REPORT.md` — god nodes, communities, surprising connections (Obsidian-readable)
- `graph.html` — interactive visualization (open in browser)
- `graph.json` — machine-queryable graph

**Exclusions are configured in `.graphifyignore`** at the vault root. Current exclusions: `05_archive/`, `06_system/`, `.obsidian/`, `graphify-out/`, `.git/`, `attachments/.trash/`, **`wiki/`** (auto-generated; re-ingesting would cause the graph to eat its own tail), and **`index.md`** (derived summary).

**Do not use `/graphify . --obsidian`** in this vault. The `wiki/` folder already provides the entity/concept note layer; running `--obsidian` would create a third overlapping set of auto-notes.

## Three-tier routing rule — how Claude answers questions

When the user asks a question grounded in vault content, go through the layers in order. **Do not skip straight to grep.**

1. **Graph first** — read `graphify-out/GRAPH_REPORT.md`. Identify god nodes, communities, and bridge edges that scope the question. This tells you *which* parts of the vault matter.
2. **Wiki second** — read the relevant `wiki/entities/<slug>.md` and `wiki/concepts/<slug>.md` pages. This is where the substantive LLM-authored answer usually lives. Follow wiki-links across pages.
3. **Raw sources third** — only if the wiki doesn't cover it, open the originals in `02_reference/sources/`, `01_thinking/notes/`, etc.

Use `index.md` at the vault root as the content map across all three layers.

If you find a contradiction between layers, trust the raw source and flag the drift in the next `/ingest --wiki-only` run or `/knowledge review`.

## Knowledge skill integration (vault-specific paths)

The global `/knowledge` skill defaults to `knowledge/log.md` and `knowledge/notes/`. **Inside this vault, those defaults are overridden:**

| Command | Default location | In this vault |
|---|---|---|
| `/knowledge log` | `knowledge/log.md` | `<your-vault-path>\log.md` (vault root) |
| `/knowledge note` | `knowledge/notes/<slug>.md` | `<your-vault-path>\01_thinking\notes\<slug>.md` |
| `/knowledge review` save-to | `knowledge/notes/review-DATE.md` | `<your-vault-path>\01_thinking\notes\review-DATE.md` |

Everything else about the skill's behavior is unchanged — same format, same frontmatter, same append-only log.

## Workflow conventions

**Capture → Triage → Process.** New stuff lands in `00_inbox/`. When you want to process what's accumulated, run `/ingest` (no args) — it shows a proposed destination for each inbox file, waits for your `yes`, then executes the whole batch in one shot. Inbox should be periodically empty.

**File good answers.** When Claude gives you an explanation worth keeping in your own voice, use `/knowledge note "<title>"` to save it to `01_thinking/notes/`. These are **user synthesis**, distinct from the LLM-authored `wiki/` pages.

**Periodic review.** Once a month, run `/knowledge review`. It reads the graph report + log + notes folder + `wiki/`, and surfaces gaps, stale spots, contradictions, and suggested next questions.

## Two wiki folders — don't confuse them

| Folder | Owner | Voice | Purpose |
|---|---|---|---|
| `01_thinking/notes/` | `/knowledge note` + user | User's own | Synthesis, filed answers, analysis in your voice |
| `wiki/` | `/ingest` | LLM-authored | Auto-generated entity + concept pages from the graph |

Both are useful. They don't overlap because they answer different questions: `01_thinking/notes/` answers "what do I think?"; `wiki/` answers "what does the corpus contain and how does it cluster?"

## What Claude should NOT do in this vault

- Don't write to `graphify-out/` — it's derived output, not source.
- Don't hand-edit files in `wiki/` — `/ingest` owns them; changes will be overwritten.
- Don't bulk-rewrite notes in `01_thinking/notes/` — those are the user's voice. Append or create new notes instead.
- Don't auto-categorize inbox items without asking. Triage is user-driven (or `/ingest`-driven with explicit `--to`).
- Don't create new top-level folders. Stick to the structure above.
- Don't edit `.graphifyignore` or `.obsidian/` without asking.
- Don't run `/graphify . --obsidian` — it would create a third overlapping entity-note layer.

## Attachments

Obsidian is configured (or should be) to save attachments to `attachments/`. When you save an image, PDF, or file referenced by a note, that's where it goes. Graphify will read images from `attachments/` as part of the graph (via Claude vision) unless explicitly excluded.

## Drafting protocol — always apply

Before drafting anything (email, Slack message, note, BRD, TRD, meeting notes, or any other content), follow this protocol:

### 1. Identify channel and persona

- **Channel** — where does this go? Options: `email`, `slack`, `notes`. Infer from context; ask if ambiguous.
- **Persona** — whose voice? Options: `warm-professional` (default), `strategic-founder`, `technical-architect`. Infer from channel + topic; ask if ambiguous.

Default mapping if not specified:

| Channel / doc type | Default persona |
|---|---|
| email | warm-professional |
| slack | warm-professional |
| notes | (no persona — notes are raw capture) |
| BRD | strategic-founder or warm-professional |
| TRD / design doc | technical-architect |
| investor update / founder letter | strategic-founder |
| code review / architecture debate | technical-architect |

### 2. Read the relevant style files

Always:
- `02_reference/style/voice.md` — global principles

Then:
- `02_reference/style/channels/<channel>.md` — channel-specific rules
- `02_reference/personas/<persona>.md` — persona tone and vocabulary

### 3. Use the matching template if one exists

Templates live in `06_system/templates/`:
- `email.md`, `slack-message.md`, `meeting-notes.md`, `business-requirements-doc.md`, `technical-requirements-doc.md`

Copy the template's structure into a new file under `03_creating/drafts/` (or wherever the user specifies). Keep `[bracketed]` placeholders for fields needing user input.

### 4. Cite what was applied

At the end of any substantial draft, include a small footer:

```
---
_Applied: channel=<channel>, persona=<persona>, template=<template-name-if-any>_
```

This makes corrections easy — if the output feels off, you and the user know exactly which file(s) to edit.

### 5. When in doubt, ask

If channel or persona is ambiguous and the choice would meaningfully change the output, ask before drafting. One short question is cheaper than a full rewrite.

---

## TL;DR for Claude

1. **Three-tier lookup**: `graphify-out/GRAPH_REPORT.md` → `wiki/` pages → raw sources. Never skip to grep.
2. **Adding a source**: use `/ingest <file>` — one command, both layers stay in sync.
3. **Filed answers** (user synthesis) go to `01_thinking/notes/` via `/knowledge note`.
4. **Wiki pages** (LLM synthesis) in `wiki/` are owned by `/ingest` — don't hand-edit.
5. **Before drafting**: apply the drafting protocol above (voice + channel + persona + template).
6. **Folder map is canonical** — don't invent new folders.
7. The user owns sourcing and triage direction. Claude owns synthesis and bookkeeping.
