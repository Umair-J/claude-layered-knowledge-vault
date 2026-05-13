---
name: ingest
description: one-command wrapper to triage a new file into the vault, update the graphify knowledge graph, and refresh the LLM wiki layer (entity + concept pages, index.md, log.md). Use when the user says /ingest or asks to "ingest" / "add and process" / "process a new source".
trigger: /ingest
---

# /ingest

Add a file to the vault, update the graph, refresh the wiki. Optimized for **small incremental ingests** (2-3 docs, 20-30 pages). Heavy global recomputation runs on a schedule, not every turn.

## Usage

```
/ingest                          # batch: process 00_inbox/ (approval-gated)
/ingest <folder>                 # batch: process a folder
/ingest <file>                   # single file (no approval)
/ingest <file> --to <folder>     # override destination

/ingest --fast                   # force fast path (skip clustering even if counter triggered)
/ingest --cluster-now            # force a clustering + concept-page refresh after merge
/ingest --full-refresh           # rebuild everything: graph, clusters, all wiki pages
/ingest --wiki-rebuild           # re-author pending wiki pages from current graph state
/ingest --wiki-only              # skip triage + extraction; refresh wiki only
/ingest --no-wiki                # extraction + merge only; skip wiki/index/log
/ingest --auto                   # batch without approval
/ingest --dry-run                # show plan, do not execute
```

## Scope

- Local files only. URLs go through `/graphify add <url>`.
- Runs from the vault root (`<your-vault-path>`). `cd` there first.

## What You Must Do When Invoked

### Step 0 — Cold-start check

Before anything else, check graph state:

```powershell
python -c "
from pathlib import Path
import json
mf = Path('graphify-out/manifest.json')
gj = Path('graphify-out/graph.json')
state = 'cold' if not (mf.exists() and gj.exists()) else 'warm'
nodes = 0
if state == 'warm':
    try:
        nodes = len(json.loads(gj.read_text()).get('nodes', []))
    except Exception:
        state = 'cold'
print(f'state={state} nodes={nodes}')
"
```

- **state=cold** (no manifest or no graph.json): tell the user *"No prior graph found. This will be a cold build of the whole vault, not just the new file(s). Estimated cost: ~Nk tokens for X files. Proceed? (yes / no / abort)"*. Compute X from the file count. If they say no/abort, stop.
- **state=warm**: continue.

This gate exists because `--update` silently became a full rebuild on cold starts in v1, costing 10x what the user expected.

### Step 1 — Parse arguments and decide mode

| Input | Mode |
|---|---|
| `/ingest` (no args) | Batch, source = `00_inbox/` |
| `/ingest <dir>` | Batch, source = `<dir>` |
| `/ingest <file>` | Single-file |
| `/ingest --wiki-only` or `--wiki-rebuild` | Wiki-only |

### Step 2 — Triage

Skip if `--wiki-only` or `--wiki-rebuild`.

**Single-file mode:** move to `--to <folder>` if given, else `02_reference/sources/`. Print `Moved <filename> → <dest>/`.

**Batch mode:**

1. List files in source folder (recursive). Skip dotfiles and system files.
2. Classify each file (rules below). For text files inspect filename + first ~500 tokens. For images, filename only.
3. Print a plan grouped by destination, with `high` / `low` confidence per file.
4. Unless `--auto` or `--dry-run`, ask: *"Proceed with this plan? (yes / no / edit)"*. Wait.
5. Execute approved moves. Print `Moved N file(s); M held in inbox.`

**Classification rules** (first match wins):

| Signal | Destination |
|---|---|
| Published paper, article, blog, transcript, web clipping | `02_reference/sources/` |
| CLI, library, API, tool docs | `02_reference/tools/` |
| Framework, method, mental model | `02_reference/approaches/` |
| Voice/style/tone guide | `02_reference/style/` |
| Persona / character sheet | `02_reference/personas/` |
| User's own writing, drafts, CV, interview stories | `01_thinking/notes/` |
| Unclassifiable | leave in inbox, mark `[hold]` |

**Never classify to** `03_creating/drafts/` or `04_published/` — user-owned. **Never auto-rename** unless filename has path-hostile characters.

### Step 3 — Extraction + merge

Skip if `--wiki-only` or `--wiki-rebuild`.

Detect changed files:

```powershell
python -c "
import json
from graphify.detect import detect_incremental
from pathlib import Path
r = detect_incremental(Path('.'))
Path('.graphify_incremental.json').write_text(json.dumps(r))
print('new_total:', r.get('new_total'))
print('words_changed:', sum(r.get('total_words_by_file', {}).get(f, 0) for files in r.get('new_files', {}).values() for f in files) or r.get('total_words', 0))
"
```

Pick a path based on size:

| Condition | Path |
|---|---|
| `--fast` flag, OR (changed files ≤ 3 AND changed words ≤ 25k) | **Fast path** (Step 3a) |
| `--full-refresh` flag | **Full path** (Step 3c) |
| changed files ≤ 6 AND changed words ≤ 50k | **Normal path** (Step 3b) |
| above thresholds | **Heavy path** (Step 3d) |

**The fast path is the default for normal use.** Only fan out subagents when content actually exceeds main-context capacity.

#### Step 3a — Fast path (inline, no subagent)

For tiny ingests. You read the changed files yourself, extract entities + edges into a JSON chunk file, then merge.

1. Read each changed file with the Read tool. Cap total reads at ~30k tokens of content; if a file is too large, summarize-extract from the first 8k tokens plus the last 2k.
2. Produce a JSON chunk in the schema below and write it to `graphify-out/.graphify_chunk_inline.json`. Use the same node/edge schema as Step 3b.
3. Call the merge step (Step 3e) directly.

The fast path skips: subagent dispatch, AST scan if no code changed, image-batching infrastructure (handle inline if ≤2 images, fan out if more).

#### Step 3b — Normal path (one subagent)

For 4-6 files or 25-50k words. One subagent handles all changed files.

Dispatch a single general-purpose Agent with the shared extraction prompt at `06_system/extraction_prompt.md` (created once, reused across runs). Pass it the file list and chunk number 01. Subagent writes `graphify-out/.graphify_chunk_01.json`. No parallel chunks.

#### Step 3c — Full path (`--full-refresh`)

Re-extract everything in the vault. Use the heavy path (3d) chunking but force `code_only=False` and ignore the cache. Then run clustering + relabel + concept refresh regardless of counter.

#### Step 3d — Heavy path (token-weighted parallel subagents)

Trigger only above the size thresholds. Chunking rule:

```
target_tokens_per_chunk = 30_000
estimated_file_tokens = file_words * 1.3
```

Greedy-pack files into chunks until each chunk approaches 30k tokens. Images get bundled into image-only chunks of up to 6 images each (one subagent per chunk). Maximum chunks: 8.

Each subagent receives a short prompt that *references* the shared extraction prompt at `06_system/extraction_prompt.md` (the subagent reads it once). The dispatch prompt only carries: chunk file list, chunk number, output path, and any deep-mode flag.

#### Step 3e — Merge

After any of 3a-3d:

```powershell
python -c "
import json, glob
from pathlib import Path
all_nodes, all_edges, all_hyper, seen = [], [], [], set()
for p in glob.glob('graphify-out/.graphify_chunk_*.json'):
    d = json.loads(Path(p).read_text(encoding='utf-8'))
    for n in d.get('nodes', []):
        if n['id'] not in seen:
            seen.add(n['id']); all_nodes.append(n)
    all_edges.extend(d.get('edges', []))
    all_hyper.extend(d.get('hyperedges', []))
valid = [e for e in all_edges if e['source'] in seen and e['target'] in seen]
Path('.graphify_extract_new.json').write_text(json.dumps({'nodes': all_nodes, 'edges': valid, 'hyperedges': all_hyper}))
print(f'New extract: {len(all_nodes)} nodes, {len(valid)} edges ({len(all_edges)-len(valid)} dangling dropped)')
"
```

Then merge into the persistent graph:

```powershell
python -c "
import json
from pathlib import Path
from graphify.build import build_from_json
from graphify.export import to_json
from networkx.readwrite import json_graph

new = json.loads(Path('.graphify_extract_new.json').read_text())
gj = Path('graphify-out/graph.json')
if gj.exists():
    G = json_graph.node_link_graph(json.loads(gj.read_text()), edges='links')
    G_new = build_from_json(new)
    G.update(G_new)
else:
    G = build_from_json(new)
print(f'Graph now: {G.number_of_nodes()} nodes, {G.number_of_edges()} edges')

# Save without re-clustering (preserve old community labels for now)
old_communities = {}
if gj.exists():
    old = json.loads(gj.read_text())
    for n in old.get('nodes', []):
        if 'community' in n: old_communities[n['id']] = n['community']
to_json(G, old_communities, 'graphify-out/graph.json')

# Save manifest
detect = json.loads(Path('.graphify_incremental.json').read_text())
from graphify.detect import save_manifest
save_manifest(detect['files'])

# Bump ingest counter
counter_path = Path('graphify-out/.ingest_counter')
n = int(counter_path.read_text()) if counter_path.exists() else 0
n += 1
counter_path.write_text(str(n))
print(f'Ingest counter: {n}/10')
"
```

If graphify Python errors, stop. Print the error. Do not proceed to wiki.

### Step 3.5 — Conditional clustering (only sometimes)

Run clustering + relabel + concept refresh only if **any** of:

- Counter reached 10 (read `graphify-out/.ingest_counter`).
- `--cluster-now` flag was passed.
- `--full-refresh` flag was passed.
- Cold-start build that the user just approved.

Otherwise skip directly to Step 4. Communities and labels carry forward from the previous clustering pass.

When clustering does run, do it in **one pass** (cluster + label + report all in one Python invocation, no second rebuild):

```powershell
python -c "
import json
from pathlib import Path
from graphify.build import build_from_json
from graphify.cluster import cluster, score_all
from graphify.analyze import god_nodes, surprising_connections, suggest_questions
from graphify.report import generate
from graphify.export import to_json
from networkx.readwrite import json_graph

G = json_graph.node_link_graph(json.loads(Path('graphify-out/graph.json').read_text()), edges='links')
communities = cluster(G)
cohesion = score_all(G, communities)
gods = god_nodes(G)
surprises = surprising_connections(G, communities)

# Save unlabeled state for the labeling step
Path('.graphify_clustered.json').write_text(json.dumps({
    'communities': {str(k): v for k, v in communities.items()},
    'cohesion': {str(k): v for k, v in cohesion.items()},
    'gods': gods, 'surprises': surprises,
}))
# Print top god-node labels per community for the labeling step
id2label = {n: G.nodes[n].get('label', n) for n in G.nodes}
for cid, members in sorted(communities.items(), key=lambda kv: -len(kv[1]))[:25]:
    sample = [id2label.get(m, m) for m in members[:6]]
    print(f'C{cid} ({len(members)}): {sample}')
"
```

Read the printed sample. Compose 2-5 word labels for each community in your response (LLM-driven, single pass). Then write all labels at once and regenerate the report:

```powershell
python -c "
import json
from pathlib import Path
from graphify.build import build_from_json
from graphify.cluster import score_all
from graphify.analyze import suggest_questions
from graphify.report import generate
from graphify.export import to_json
from networkx.readwrite import json_graph

G = json_graph.node_link_graph(json.loads(Path('graphify-out/graph.json').read_text()), edges='links')
clu = json.loads(Path('.graphify_clustered.json').read_text())
communities = {int(k): v for k, v in clu['communities'].items()}
cohesion = {int(k): v for k, v in clu['cohesion'].items()}

labels = LABELS_DICT  # YOU fill this in: {0: 'Boost Targeting Platform', 1: '...', ...}

questions = suggest_questions(G, communities, labels)
detection = {'total_files': G.number_of_nodes(), 'total_words': 0, 'needs_graph': True, 'warning': None, 'files': {'code': [], 'document': [], 'paper': []}}
report = generate(G, communities, cohesion, labels, clu['gods'], clu['surprises'], detection, {'input':0,'output':0}, '.', suggested_questions=questions)
Path('graphify-out/GRAPH_REPORT.md').write_text(report, encoding='utf-8')
to_json(G, communities, 'graphify-out/graph.json')
Path('.graphify_labels.json').write_text(json.dumps({str(k): v for k, v in labels.items()}))
print('Clustered + labeled + report written in one pass.')
"
```

Reset counter: `Set-Content graphify-out/.ingest_counter '0'`.

Regenerate the HTML graph here too (single graph build):

```powershell
python -c "
import json
from pathlib import Path
from graphify.build import build_from_json
from graphify.export import to_html
from networkx.readwrite import json_graph

G = json_graph.node_link_graph(json.loads(Path('graphify-out/graph.json').read_text()), edges='links')
labels = {int(k): v for k, v in json.loads(Path('.graphify_labels.json').read_text()).items()}
communities = {}
for n, d in G.nodes(data=True):
    cid = d.get('community')
    if cid is not None: communities.setdefault(int(cid), []).append(n)
to_html(G, communities, 'graphify-out/graph.html', community_labels=labels)
print('graph.html written')
"
```

### Step 4 — Wiki refresh (capped per ingest)

Skip if `--no-wiki`.

**Caps per ingest:**

- Entity pages: max 5 per run (configurable via `--wiki-cap-entities N`)
- Concept pages: max 3 per run (configurable via `--wiki-cap-concepts N`)

If more pages need authoring than the cap allows, **queue the rest** in `wiki/_pending.md` (one slug per line, deduped). The user can run `/ingest --wiki-rebuild` later to drain the queue.

**Selection rules:**

Entity pages — prioritize in this order, stopping at the cap:
1. God nodes whose source file was *just ingested in this run*.
2. Existing wiki pages whose god node *gained edges* in this run (update only).
3. Other god nodes that don't have a page yet.

Concept pages — only refresh if clustering actually ran in Step 3.5 AND the community gained or lost members.

**Slug rule:** kebab-case, ASCII-safe, max 60 chars. `"Swin Transformer"` → `swin-transformer`.

**Authoring approach:**

- ≤2 pages to write/update: do it inline yourself with the Write tool.
- 3-8 pages: spawn one subagent with the page list, slugs, graph slice, and templates. Subagent writes files directly, reports counts.
- >8 pages: hit the cap. Queue the rest.

The subagent must read `06_system/wiki_templates.md` (see below) for the entity and concept page formats. Don't paste the templates into every dispatch.

**Skip-if-fresh:** before queuing or authoring, check `wiki/.fresh_hashes.json` — a map of `entity-slug → source-file-hash`. If the source file hash matches, the page is already current. Skip it. Update the map after each authored page.

### Step 5 — Refresh index.md and append log.md

Skip if `--no-wiki`.

**`index.md`** — rewrite from scratch with sections: Entities, Concepts, Sources, Filed answers. Preserve frontmatter. One-line summary per entry from the file's frontmatter `description` or first sentence.

**`log.md`** — append one entry:

```markdown
## [YYYY-MM-DD] ingest | <source-filename> → N entity, M concept page(s) [path=fast|normal|heavy|full] [counter=K/10]

<1-2 line body if anything notable happened, otherwise omit>
```

Use today's date from environment.

### Step 6 — Report to user

Format depends on path taken:

```
Ingested:  <filename(s)>
Path:      fast | normal | heavy | full
Triage:    moved to <dest>
Graph:     +N nodes, +M edges (now total: A nodes, B edges)
Wiki:      N entity page(s) created/updated, M concept page(s) updated, K queued
Index:     refreshed
Log:       entry appended
Counter:   K/10  (clustering at K=10, or use --cluster-now)

Next:      <one suggested next action>
```

For cold-start full builds, also paste the God Nodes and Surprising Connections sections from `GRAPH_REPORT.md`. Do not paste the full report.

## Required shared assets

This skill depends on two files in `06_system/`. Create them on first use if missing:

- `06_system/extraction_prompt.md` — the canonical extraction prompt (entities, edges, confidence rules, JSON schema). Subagents read this once instead of getting it inline. Reduces ~2k tokens per subagent dispatch.
- `06_system/wiki_templates.md` — entity and concept page templates (see formats below). Wiki subagent reads this once.

If either file is missing, write it from the templates below before dispatching subagents.

### Entity page template (write to `06_system/wiki_templates.md`)

```markdown
---
type: entity
label: <original label>
slug: <slug>
community: <community-id>
audit: <EXTRACTED | INFERRED | AMBIGUOUS — worst tag among edges>
---

# <label>

<1-2 sentence definition synthesised from the sources>

## What it is

<one short paragraph>

## Connected to

<bulleted list, prefer wiki-links [[<slug>]]>

## Mentioned in

<source files in 02_reference/ that reference this entity>

## Open questions

<AMBIGUOUS items or gaps the sources don't resolve>
```

### Concept page template

```markdown
---
type: concept
community-id: <id>
label: <community label>
cohesion: <score>
---

# <community label>

<1-2 sentence description>

## Members

<wiki-linked list>

## Why these cluster together

<paragraph>

## Bridges to other communities

<bullets, or "None stood out in this run.">
```

## Idempotency

- Triage move is a no-op if file already at destination.
- Extraction is hash-cached per file; rerunning a fast-path ingest on already-extracted files does no LLM work.
- Wiki authoring is hash-skipped via `wiki/.fresh_hashes.json`.
- `--wiki-rebuild` drains the pending queue; running it twice is safe.

## What this skill NEVER does

- Writes inside `graphify-out/` except for graph outputs, manifest, counter, and label/cluster cache.
- Writes inside `01_thinking/notes/` (owned by `/knowledge note`).
- Deletes files (orphan pages get logged, not removed).
- Creates new top-level vault folders.
- Touches `.obsidian/`, `05_archive/`, `06_system/` content other than the two shared-asset files named above.
- Calls `/graphify` as a sub-skill on the fast or normal path. Inline the Python steps to avoid re-loading the graphify skill prompt.

## When things go wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| Step 0 says cold-start but user expected incremental | Manifest missing or graph.json corrupt | User decides: full build (`yes`) or abort and investigate |
| Wiki step queues many pages | Cold start exceeded the cap | Run `/ingest --wiki-rebuild` to drain |
| Cluster labels look stale | Counter not yet 10, no recent `--cluster-now` | Run `/ingest --cluster-now` |
| Subagent fanout on a 2-file ingest | Path selector missed the fast threshold | Force with `--fast` |
| Schema warnings about missing `source_file` on edges | LLM omitting the field | Cosmetic; safe to ignore. Future fix: tighten extraction prompt or relax validator |

## Path-selection cheat sheet

| Files changed | Words changed | Default path | Tokens (typical) |
|---|---|---|---|
| 1-3 | ≤25k | fast (inline) | ~30-50k |
| 4-6 | ≤50k | normal (1 subagent) | ~70-100k |
| 7+ or >50k | any | heavy (parallel subagents) | ~150k+ |
| `--full-refresh` | any | full (every file, force cluster) | full vault cost |

Every 10th ingest pays one extra cluster + report pass on top, ~30-40k tokens.

## Related skills

- `/graphify` — raw graph operations. Inline its Python steps; do not call as a sub-skill from the fast or normal path.
- `/knowledge note` — file a single good answer as user synthesis (separate from wiki pages).
- `/knowledge review` — periodic health check across graph + wiki + notes.
