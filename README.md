# claude-layered-knowledge-vault

A three-skill stack for Claude Code that turns any Obsidian vault into a two-layer knowledge system: a queryable graph underneath, an LLM-authored wiki on top, and a human diary alongside.

## What It Does

- **`/graphify`** builds a persistent knowledge graph over any folder (code, papers, notes, screenshots) with community detection, an honest EXTRACTED/INFERRED/AMBIGUOUS audit trail, and three outputs: interactive HTML, GraphRAG-ready JSON, and a plain-language `GRAPH_REPORT.md`.
- **`/ingest`** is the one-command pipeline for adding a new source to your vault. It triages a file, calls `/graphify --update` incrementally, and refreshes the wiki layer (entity + concept pages, `index.md`, `log.md`). Has a cold-start gate so you don't accidentally pay for a full rebuild.
- **`/knowledge`** is the editorial layer parallel to the graph: append-only `log.md` diary, periodic `review` health-check, and a `note` command that files good answers as Obsidian-readable notes.

The three skills are designed to compose. `/ingest` calls `/graphify` under the hood. `/knowledge` reads from the graph but never writes to it. The boundary is enforced by folder layout, not by trust.

## Why I Built It

I wanted Andrej Karpathy's `/raw` folder workflow (drop anything in, let it grow, query it later) but with three things a plain LLM assistant cannot give you:

1. A graph that survives across sessions, so I can ask questions about a corpus weeks later without re-reading it.
2. An audit trail per edge, so I know what was extracted from text vs. inferred by the model.
3. Cross-document surprise: community detection finds connections between concepts in different files that I would never think to ask about directly.

The vault sits under Obsidian for human reading. The graph and wiki sit alongside it for LLM querying. Same content, two consumers.

## Demo

```text
$ /ingest
state=warm nodes=412
Scanning 00_inbox/ ...
  paper-attention-is-all-you-need.pdf -> 02_reference/sources/
  twitter-thread-rag.md               -> 02_reference/sources/
  screenshot-system-design.png        -> attachments/
Proceed? (yes / no / edit) yes
Running graphify --update ...
  +18 nodes, +47 edges (12 EXTRACTED, 30 INFERRED, 5 AMBIGUOUS)
Refreshing wiki pages: 3 entities, 1 concept
Logged: ingested 3 sources from inbox, +18 nodes
```

(Drop a real screenshot or GIF here once you have one.)

## Tech Stack

- **Runtime:** Claude Code skills (markdown + frontmatter, invoked via slash commands).
- **Graph engine:** the `graphifyy` Python package (extraction, clustering, visualization, MCP server).
- **Storage:** plain files. `graphify-out/` for the graph (JSON + HTML + report), `wiki/` for the prose layer, `knowledge/` for the diary. Everything is Obsidian-compatible markdown.
- **Required:** Python 3.10+ on `PATH`, an Obsidian vault (or any folder you want to turn into one).
- **Optional:** Neo4j (for `--neo4j-push`), Gephi/yEd (for `--graphml` export).

## Quick Start

```powershell
# 1. Clone this repo
git clone https://github.com/Umair-J/claude-layered-knowledge-vault.git
cd claude-layered-knowledge-vault

# 2. Copy the three skills into your Claude Code skills directory
#    Windows:
Copy-Item -Recurse skills\graphify   $HOME\.claude\skills\
Copy-Item -Recurse skills\knowledge  $HOME\.claude\skills\
Copy-Item -Recurse skills\ingest     $HOME\.claude\skills\

#    macOS / Linux:
# cp -r skills/graphify   ~/.claude/skills/
# cp -r skills/knowledge  ~/.claude/skills/
# cp -r skills/ingest     ~/.claude/skills/

# 3. Install the graph engine
pip install graphifyy

# 4. Point Claude Code at your vault and build the first graph
cd <your-vault-path>
# in a Claude Code session:
/graphify .
```

After `/graphify .` finishes, open `graphify-out/graph.html` in a browser and `graphify-out/GRAPH_REPORT.md` in Obsidian.

> **Note on paths.** `skills/ingest/SKILL.md` uses `<your-vault-path>` as a placeholder. You don't need to edit it: just `cd` into your vault before invoking `/ingest`. If you want a hardcoded path, replace `<your-vault-path>` with yours in one place.

## Usage

The three most common flows:

```text
# Daily capture: drop files into 00_inbox/, then process them in one batch
/ingest                          # approval-gated batch over 00_inbox/

# Ask the graph a question (no re-reading required)
/graphify query "how does attention interact with positional encoding"

# File the answer, append the action to the diary
/knowledge note "attention vs positional encoding"
/knowledge log
```

Full command surface lives inside each `skills/<name>/SKILL.md`.

## Project Structure

```text
claude-layered-knowledge-vault/
├── README.md
├── LICENSE
├── .gitignore
├── skills/
│   ├── graphify/SKILL.md     Knowledge-graph engine (build, query, visualize)
│   ├── ingest/SKILL.md       One-command pipeline: triage + graph + wiki
│   └── knowledge/SKILL.md    Editorial layer: diary, review, notes
└── docs/
    ├── vault-operating-manual.md         How the vault is laid out (Claude flavor)
    └── vault-operating-manual-codex.md   Same content for Codex / other agents
```

## Design Notes

**Two-layer model.** The graph (`graphify-out/`) is compact and semantic: god nodes, communities, surprising edges, all machine-queryable. The wiki (`wiki/entities/`, `wiki/concepts/`) is verbose and human-readable: one LLM-authored page per god node, one per community. Cheap question? Hit the graph. Need detail? Drill into the wiki page.

**`/knowledge` lives parallel to `graphify-out/`, never inside it.** Graphify owns its output folder and may overwrite it on rebuild. The diary, notes, and reviews would get nuked if they lived there. Keeping them at `knowledge/` (project root) means the boundary is enforced by file layout, not by polite convention.

**Cold-start gate in `/ingest`.** An earlier version had a bug where `/ingest --update` on a fresh vault silently triggered a full rebuild, costing roughly 10x what the user expected. Step 0 of the skill now checks for `graphify-out/manifest.json` and asks for confirmation before paying for a cold build.

**Audit trail on every edge.** Graphify tags each relation as `EXTRACTED` (literally in the source text), `INFERRED` (model judgment based on context), or `AMBIGUOUS` (could plausibly go either way). This is the single most useful feature for trusting the graph in a research workflow: you can filter the visualization to just `EXTRACTED` edges and see only what was actually written down.

**Skills are markdown, not code.** Each skill is a single `SKILL.md` with frontmatter and procedural steps. Claude Code reads it, follows the steps, calls Python only where the graph engine needs to run. No skill-side state, no skill-side config files. Easier to version, easier to debug, trivially portable.

## Status

Active personal use as of May 2026. Running daily on a working Obsidian vault. The three skills have been through several rewrites: cold-start handling in `/ingest`, the parallel-folder layout for `/knowledge`, and the directed-edge / wiki / MCP options in `/graphify`.

Caveats:

- `/ingest` is local-files only. URLs still go through `/graphify add <url>`.
- The skills assume Windows + PowerShell in a few places (path separators, the `.graphify_python` interpreter probe). They will mostly work on macOS/Linux but expect to fix a path or two.

## Roadmap

- URL ingest inside `/ingest` (currently you fall back to `/graphify add`).
- Make the vault path env-var driven (`$env:VAULT_PATH` with a sensible fallback) so the placeholder is unnecessary.
- A `/knowledge review` that emits suggested next-questions ranked by graph-novelty rather than just gap-finding.
- Cross-platform install script that handles `~/.claude/skills/` on Windows, macOS, and Linux.

## License

MIT. See `LICENSE`.
