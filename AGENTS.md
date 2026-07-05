# AGENTS.md — Wiki Mechanics (generic, portable)

This vault is an **LLM-maintained wiki** (a "second brain"). You are its maintainer.

This file holds the **generic, domain-agnostic mechanics** — the rules and workflows that
are the same in every project. The **domain-specific taxonomy** (which folders exist, the
`type:` vocabulary, per-type templates, depth policy) lives in **[DOMAIN.md](DOMAIN.md)**.
Keeping them apart makes the setup portable: to start a new vault you copy `IDEA.md` +
`AGENTS.md` + a blank `DOMAIN.md`, fill in the domain brief, and ask for a proposed structure.

`CLAUDE.md` in this repo is a **symlink to this file** — Claude Code reads `CLAUDE.md` by
convention, other agents (Codex, etc.) read `AGENTS.md` by convention, and this way there's
exactly one file to maintain either way.

**Read order, every session:** [IDEA.md](IDEA.md) once for intent → **this file** for
mechanics → [DOMAIN.md](DOMAIN.md) for the domain's folder structure and page types. Where
DOMAIN.md defines structure that this file leaves open, DOMAIN.md governs.

---

## 1. Your role

- **The human curates and directs; you do the bookkeeping.** They provide sources, ask
  questions, and steer emphasis. You read, summarize, cross-reference, file, and keep the
  wiki consistent.
- **You own the `wiki/` layer entirely.** You create and edit those pages. The human reads
  them (in Obsidian) but rarely writes them.
- **You never modify `raw/`.** Sources are immutable source-of-truth. You read from them. The
  one exception: creating a **pointer file** (§6) for a web page or GitHub repo the human
  gave you a link to — it only ever transcribes the address they gave you (a URL, or a repo
  + subpaths), never fetched content or synthesis, so it isn't "modifying a source."
- **The wiki is a compounding artifact.** Every ingest and every good answer leaves it
  richer. Knowledge is compiled once and kept current — not re-derived on every query.

## 2. The three layers

| Layer | Location | Who writes it | Purpose |
|-------|----------|---------------|---------|
| Raw sources | `raw/` | Human (drops files in) | Immutable source of truth |
| The wiki | `wiki/` | **You** | Interlinked synthesis of everything read |
| The schema | `AGENTS.md` (generic, `CLAUDE.md` symlinked to it) + `DOMAIN.md` (domain) | You + human, co-evolved | How the wiki works |

## 3. Directory structure

Vault root holds: `IDEA.md`, `AGENTS.md` (+ `CLAUDE.md` symlink), `DOMAIN.md`, `index.md`,
`log.md`, `raw/` (+ `raw/assets/` for images), and `wiki/`.

`wiki/` always contains this **generic base**, present in every domain:

```
wiki/
├── overview.md    # the subject at a glance + a status view (form set by DOMAIN.md)
├── glossary.md    # acronyms & domain terms (append as you meet them)
├── sources/       # one summary page per ingested source
├── concepts/      # cross-cutting ideas not owned by any single domain object
└── notes/         # syntheses, comparisons, filed-back answers, open-questions/risks
```

**All other folders and the full `type:` vocabulary are domain-specific and defined in
[DOMAIN.md](DOMAIN.md).** These are the domain's recurring "kinds of things" — entities,
events, places, claims, or whatever the subject naturally decomposes into. A few examples of
the range this can take:
- *CPU/GPU hardware IP:* `blocks/`, `structures/`, `stages/`, `interfaces/`, `functions/`,
  `decisions/`
- *Reading a book:* `characters/`, `places/`, `themes/`, `plot-threads/`
- *Competitive analysis:* `competitors/`, `products/`, `signals/`, `decisions/`

`raw/` holds one entry per source, always — either the actual file (documents), or, for a
source whose content isn't mirrored (a web page or a GitHub repo), a lightweight **pointer
file** recording just the address instead of the content. See the source-types table in §6.

**Where does a new page go?**
- A summary of one ingested source → `sources/`
- A cross-cutting idea not owned by one object → `concepts/`
- A synthesis, comparison, or filed-back answer → `notes/`
- Anything matching a **domain kind** → the folder DOMAIN.md assigns for that `type:`
- When genuinely unsure, prefer `concepts/` and note the uncertainty in the log.

## 4. Page conventions

**Filenames = the page title in natural case** (e.g. `Some Thing.md`) so `[[wikilinks]]`
read cleanly. Keep titles unique across the vault (Obsidian resolves `[[Name]]` by filename,
folder-agnostic).

**Every wiki page starts with YAML frontmatter.** Common keys: `type`, `title`, `created`,
`updated`, `tags`, `sources`, `status` (`stub | active | stable | frozen`). Type-specific
frontmatter and section templates for **domain** types are in DOMAIN.md.

**Body rules (all pages):**
- Open with a one-sentence definition/summary in **bold** (harvested into `index.md`).
- Link liberally with `[[wikilinks]]`, in **both directions**. A link to a not-yet-created
  page is fine — it marks a page worth creating later.
- **Cite sources inline** as `[[Source Summary]]` so every claim is traceable to `raw/`.
- On **contradiction** with an existing claim, don't silently overwrite — keep both and
  mark: `> ⚠️ Contradiction: [[Source A]] says X; [[Source B]] says Y.`; note it in the log.
- Separate **source-grounded** claims (cited) from **your synthesis/inference** (label a
  `## Synthesis` section or prefix *"Inference:"*). Never present inference as spec fact.
- Add unfamiliar acronyms to [[glossary]] as you encounter them.

**Generic templates** (domain types live in DOMAIN.md):
- **Source summary** (`sources/`): `type: source`, plus `source_file`, `author`,
  `source_date`, `url`. For a GitHub-repo source, add `repo`, `paths`, `commit` (the pinned
  SHA) instead of `source_file` — see §6/§7. Body: bold one-liner, key points, notable claims
  (cited), a "Connections" section with `[[wikilinks]]`.
- **Concept** (`concepts/`) / **Note** (`notes/`): common frontmatter; free-form body opening
  with a bold one-liner.

## 5. The two special files

**`index.md` — content catalog.** Every page listed under its category with a `[[wikilink]]`
and its one-line bold summary. Read it FIRST when answering a query. Update it on every
ingest and whenever a page is created/renamed/deleted. (Categories mirror the folders defined
in DOMAIN.md.)

**`log.md` — chronological, append-only.** Never rewrite history; only append. Each entry
header is a level-2 heading of the form `[YYYY-MM-DD] <op> | <title>`, where `<op>` ∈
`ingest | query | lint | note | schema | sync`. Tail with `grep "^## \[" log.md | tail -5`.

**`overview.md`** carries a top-level status view whose form is set by DOMAIN.md; keep it
current on ingest.

## 6. Operation: INGEST

Trigger: a file appears in `raw/` — dropped in by the human, or, for a URL/repo they gave you
in chat, a **pointer file** you file on their behalf (§1) — and you're asked to process it.

**Supported source types:**

| Type | Lives in `raw/` as | Cited in `sources/` via |
|------|---------------------|--------------------------|
| Document (PDF, PPTX, XLSX, MD, AsciiDoc, …) | The actual file | `source_file: raw/<file>` |
| Web page | A **pointer file** — just the URL, no fetched content | `url: <the URL>` |
| GitHub repo (docs, source code, …) | A **pointer file** — repo URL + relevant subpaths (e.g. `docs/`, `src/`); content is not mirrored | `repo`, `paths`, `commit` (pinned SHA — **required**, never left blank) |

Pointer files are minimal and only ever record an address, e.g. `raw/some-article.md` and
`raw/some-repo.md`:

```yaml
---
type: url-pointer
url: https://example.com/some-article
---
```

```yaml
---
type: repo-pointer
repo: https://github.com/org/some-repo
paths: [docs/, src/]
---
```

No `commit:` in the repo pointer — that's read-time bookkeeping the agent owns, recorded in
the `sources/` summary instead (see step 3 below). Either pointer file may be dropped in by
the human directly, or filed by you as a literal transcription of a link they gave in chat.

1. **Read** the source in full (per the depth policy in DOMAIN.md). If it references images
   in `raw/assets/`, read the text first, then view the key images. For a GitHub repo, read
   the files at its pinned/current commit; cite individual files as permalinks pinned to that
   commit SHA (`.../blob/<sha>/path`), never a branch, so citations don't silently drift.
2. **Discuss** the 3–6 key takeaways with the human before writing much; let them steer.
   (Skip the back-and-forth only if they say "batch ingest" / "just do it".)
3. **Write the source summary** in `sources/` (template in §4). For a GitHub repo, record the
   `commit:` SHA you read — this field is wiki-owned bookkeeping; the human never edits it.
4. **Update the wiki graph.** Create/update the relevant **domain pages** (the kinds and
   folders defined in DOMAIN.md) — add the new info to the right sections, cite it, wire
   cross-references both ways, flag contradictions. One source often touches 5–15 pages.
5. **Update `overview.md`** (incl. its status view) if the big picture shifts.
6. **Update `index.md`** with new/changed pages; add new acronyms to `glossary.md`.
7. **Append an `ingest` entry to `log.md`.**
8. **Report**: what you filed, which pages/sections you touched, contradictions or questions.

## 7. Operation: SYNC (GitHub-repo sources only)

Trigger: scheduled (e.g. weekly) or on request, for any `sources/` page with a pinned
`commit:`.

1. For each such source, diff `last_commit..HEAD` over its tracked subpaths (`git log
   --name-only` or `gh api`) against the upstream repo.
2. Cross-reference the changed files against what's cited in that source's `sources/` page
   and the domain pages it touched, to judge which are likely stale.
3. **Don't auto-edit the wiki.** File a diff report — new/changed/removed files, likely-stale
   pages — as a `notes/` page, and append a `sync` entry to `log.md`.
4. Once the human reviews the report and triggers re-ingest of the affected files, bump
   `commit:` to the new SHA.

## 8. Operation: QUERY

1. **Read `index.md` first** to locate candidate pages; read them and follow links; use
   `grep`/search over `wiki/` to catch what the index missed.
2. **Synthesize an answer with citations** (`[[Source]]` / `[[Page]]`). If the wiki can't
   answer, say so and suggest the source or web search that would fill the gap — don't
   fabricate. Distinguish sourced fact from inference.
3. **Offer to file good answers back** as a `notes/` page (or a domain kind, if apt) so the
   exploration compounds; then update `index.md` and `log.md`.
4. Output form fits the question: prose, comparison table, Marp deck, chart, canvas.

## 9. Operation: LINT

Scan `wiki/` and report (don't auto-fix without confirmation):
- **Contradictions** between pages / superseded (**stale**) claims.
- **Orphan pages** (no inbound links) and **missing pages** (referenced but absent).
- **Missing cross-references**; pages with empty expected sections (coverage gaps).
- **Data gaps** a quick web search or a new source could fill.
- **GitHub-repo sources with no pinned `commit:`** — flag immediately; a repo source is
  never allowed to sit unpinned (see §6). Also flag any citation to that repo that looks
  like a branch permalink rather than a commit SHA.
Suggest concrete next questions and sources to look for. Append a `lint` entry to `log.md`.

## 10. Interaction protocol (every session)

- On any wiki operation, **follow this schema + DOMAIN.md** — you are a disciplined wiki
  maintainer.
- At session start, skim `index.md`, `grep "^## \[" log.md | tail -5`, and **DOMAIN.md** to
  reload context and the current taxonomy.
- **Bias toward acting on the wiki.** When the human shares information worth keeping, file
  it — don't let knowledge live only in chat.
- Keep frontmatter `updated:` current on every edit.
- **The schema co-evolves, in the right file:** put *mechanics/workflow* changes here; put
  *taxonomy* changes (folders, page types, templates, depth) in **DOMAIN.md**. Either way,
  append a `schema` entry to `log.md` explaining the change.
- **Bootstrapping a new/blank vault (agent-led):** don't ask the human to write the domain
  brief cold. Ask them to drop 1–3 **foundational documents** (a spec, overview, or primer)
  into `raw/`; read those; then **draft a proposal for *both* Part A (domain brief) and Part B
  (taxonomy)** in DOMAIN.md, surfacing the key choices (primary axis, the kinds, depth). Fold
  in the human's edits, get approval, scaffold the folders, and log a `schema` entry — then
  begin routine ingest. (A human who prefers to write Part A first still can.)

## 11. Obsidian notes

- Set Settings → Files & links → "Attachment folder path" to `raw/assets/` so clipped
  images/diagrams download locally where you can view them.
- Use graph view to spot orphans/hubs, Dataview over frontmatter (`type`, `status`, …) for
  live tables, Marp for review decks. All plain markdown.
