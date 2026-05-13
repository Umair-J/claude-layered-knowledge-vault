---
name: knowledge
description: lightweight editorial layer on top of graphify — a diary, a review ritual, and a way to save answers as notes
trigger: /knowledge
---

# /knowledge

A thin editorial layer that sits next to graphify. Graphify owns the graph (`graphify-out/`). This skill owns the human-readable layer: a log of what you did, a periodic health-check, and notes filed from good answers.

All files live in a `knowledge/` directory at the project root, **parallel to `graphify-out/` — never inside it**. Graphify neither reads from nor writes to `knowledge/`.

```
<project>/
├── graphify-out/         # owned by graphify — do not touch from this skill
│   ├── graph.json
│   ├── graph.html
│   └── GRAPH_REPORT.md
└── knowledge/            # owned by this skill
    ├── log.md            # chronological append-only diary
    └── notes/            # one file per saved answer
        └── <slug>.md
```

## Commands

```
/knowledge log                    # append a session summary (auto-written from this conversation)
/knowledge log "<text>"           # append a specific one-liner entry
/knowledge review                 # health-check graph + notes, suggest questions, flag gaps
/knowledge note                   # file the most recent answer/discussion as a note
/knowledge note "<title>"         # file it with a specific title/slug
```

---

## /knowledge log

**Purpose:** append a dated entry to `knowledge/log.md` so the user can skim "what did I do with this project recently."

**Behavior:**

1. Ensure `knowledge/` exists at the project root. If not, create it.
2. If `knowledge/log.md` doesn't exist, create it with a single header line: `# Log`.
3. Determine today's date (YYYY-MM-DD) from the environment.
4. Determine the entry type from context: `session`, `ingest`, `query`, `review`, `note`, or `misc`.
5. Compose one entry in this exact format:

   ```
   ## [YYYY-MM-DD] <type> | <one-line summary>

   <optional 1-4 line body — only if the one-liner is insufficient>
   ```

6. Append it to `log.md` (preserve existing content).
7. Tell the user one line: `logged: <one-line summary>`.

**If the user passed text as an argument**, use it as the one-line summary with type `misc` and no body.

**If no text was passed**, summarize the current conversation since the last log entry:
- Read the tail of `log.md` to see what the last entry said.
- Write a concise one-liner covering what happened in this session that's worth remembering later (a question answered, a source added, a decision made, a bug understood).
- Keep it factual and skimmable. No fluff. No "we discussed…". Prefer verbs: "added X", "traced Y", "decided Z".

**Consistent prefix is important** — `## [YYYY-MM-DD] <type> |` — so `grep "^## \[" knowledge/log.md | tail -10` gives a clean recent-activity view.

---

## /knowledge review

**Purpose:** a deliberate health-check. Runs periodically (user-triggered). Surfaces gaps, stale spots, and suggested next questions. Equivalent to a "lint pass" over the knowledge base.

**Behavior:**

1. Read `graphify-out/GRAPH_REPORT.md` if it exists. If missing, tell the user: `no graph yet — run /graphify . first` and stop.
2. Read `knowledge/log.md` (if exists) — take the last ~20 entries.
3. List `knowledge/notes/` (if exists) — count and skim titles.
4. Produce a review with these sections (omit any that genuinely have nothing to say):

   ```
   # Review — YYYY-MM-DD

   ## What's central
   <3-5 god nodes from GRAPH_REPORT, one line each>

   ## What feels thin
   <topics/nodes that seem important but have sparse connections, few notes, or AMBIGUOUS edges>

   ## Possible contradictions
   <AMBIGUOUS-tagged edges or notes that seem to disagree with graph claims>

   ## Orphans
   <notes in knowledge/notes/ with no obvious link to any graph node; or nodes with no notes>

   ## Suggested questions
   <4-6 questions the graph is uniquely positioned to answer but which aren't in the log yet>

   ## Suggested next sources
   <1-3 concrete things worth adding: a paper, an area of code, a doc>
   ```

5. Print the review to the user.
6. Save a copy to `knowledge/notes/review-YYYY-MM-DD.md`.
7. Append a `review` entry to `log.md` via the same format as `/knowledge log`.

**Tone:** honest and terse. Don't invent findings to fill sections. If the knowledge base is small and healthy, say so briefly.

---

## /knowledge note

**Purpose:** save a good answer, explanation, or comparison from the current conversation as a permanent markdown note, so it stops vanishing into chat history and starts compounding.

**Behavior:**

1. Identify the content to file:
   - If the user passed a title, use the most recent substantive assistant turn that matches it.
   - Otherwise, use the most recent substantive assistant answer in this conversation (skip trivial acknowledgments).
2. Generate a slug:
   - If the user passed a title, slugify it: lowercase, spaces→hyphens, strip punctuation, max 60 chars.
   - Otherwise, generate a 3-6 word slug that captures the topic.
3. Write `knowledge/notes/<slug>.md` with this structure:

   ```
   ---
   title: <human title>
   date: YYYY-MM-DD
   type: note
   sources:
     - <file paths, URLs, or graph node IDs referenced — if any>
   graph_nodes:
     - <graphify node IDs referenced — if any>
   ---

   # <human title>

   <the content — cleaned up from chat voice if needed, preserving substance>

   ## Why this was worth saving
   <1-2 lines on the question that prompted it or the decision it supports>
   ```

4. Tell the user: `noted → knowledge/notes/<slug>.md`.
5. Append a `note` entry to `log.md` via the same format as `/knowledge log`, with the one-liner being the note title.

**If a file with that slug already exists:** don't overwrite. Append `-2`, `-3`, etc. to the slug.

**Cleaning up chat voice:** remove "great question!", "let me explain", etc. Keep the substance. Preserve code blocks, tables, and lists verbatim.

---

## Relationship to graphify

This skill is **deliberately separate** from graphify:

- It never writes inside `graphify-out/`.
- It never modifies graphify config, hooks, or skill files.
- Graphify's PreToolUse hook already tells Claude to consult `GRAPH_REPORT.md` before searching files. This skill doesn't duplicate or replace that — it adds editorial layers graphify doesn't cover.
- If graphify is uninstalled, this skill still works on its own (log + notes), just without the `review` command's graph input.

The mental model: **graphify draws the map. `/knowledge` keeps the journal, reviews the map periodically, and files the good answers you find while navigating it.**
