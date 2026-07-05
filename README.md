# LLM Wiki Starter

A portable skeleton for building an **LLM-maintained wiki** (a "second brain"): the LLM
incrementally reads your sources and maintains an interlinked markdown knowledge base rather
than re-deriving everything at query time. The pattern is described in [IDEA.md](IDEA.md).

The key design choice here is the **AGENTS.md / DOMAIN.md split**: generic mechanics stay in
`AGENTS.md` (identical across every project), and the domain-specific taxonomy lives in
`DOMAIN.md`. That makes this skeleton drop-in reusable for any domain. `CLAUDE.md` is a
symlink to `AGENTS.md`, so Claude Code picks it up automatically while the content itself
stays neutral and portable to any agent.

## Where it lives — a standalone *partner* repo

Use this as its **own repository**, cloned *alongside* the project(s) it documents — **not
nested inside them**. A second brain aggregates knowledge across **many** sources (several
code repos, PDFs, web pages, specs), so it wants its own git history, its own Obsidian vault,
and its own cadence.

```
~/projects/
├── acme-firmware/       # a domain repo being documented
├── acme-hardware/       # another one
└── acme-wiki/           # ◄ THIS: a standalone partner repo (own git history + Obsidian vault)
```

**Capturing sources across repos — without copying them.** You don't vendor source repos in.
For a codebase or web page, `raw/` holds a lightweight **pointer file** recording only the
address — a `repo-pointer` (repo URL + the subpaths that matter) or a `url-pointer` — and the
`sources/` summary pins the exact **commit SHA** that was read. A later **`sync`** re-reads the
pointer, diffs against that SHA, and updates the wiki. So the partner repo *references* the
domain repos instead of duplicating or drifting from them. (Details in `AGENTS.md` §6–§7.)

**Why standalone rather than embedded:**
- Clean Obsidian vault and graph — no code files cluttering the tree.
- Independent history — the append-only `log.md` isn't tangled with code commits.
- Documents **many** repos/sources, not just one.
- Its own access control, separate from the code.
- `AGENTS.md` stays a normal always-on instructions file — no collision with a domain repo's
  own `AGENTS.md` / `CLAUDE.md`.

**When to embed instead.** If the wiki documents *exactly one* repo and you want a doc update
to ship in the **same commit** as the code change, nest it as a subfolder of that repo. The
catch: that repo already has its own agent-instructions file, so you'd deliver these mechanics
as an **on-demand skill** instead of an always-on `AGENTS.md`, to keep the two instruction
sets from colliding. For the standalone/partner layout a skill buys nothing (always-on is
exactly what you want) — so it's only worth it when embedding.

## What's here (all generic, domain-agnostic)

| File / dir | Purpose |
|---|---|
| `IDEA.md` | The design pattern / intent (read once). |
| `AGENTS.md` (+ `CLAUDE.md` symlink) | Generic wiki-maintainer mechanics: role, page conventions, ingest/query/lint workflows. |
| `DOMAIN.md` | **Blank template.** You fill **Part A** (domain brief); the agent derives **Part B** (folders, page types, templates, depth). |
| `index.md` | Content catalog (scaffold). |
| `log.md` | Append-only history (scaffold). |
| `wiki/` | The generated layer. Ships with the generic base: `overview.md`, `glossary.md`, `sources/`, `concepts/`, `notes/`. Domain folders get added once DOMAIN.md is filled. |
| `raw/` | Immutable sources: drop document files here (`raw/assets/` for images), or a **pointer file** for a code repo / web page (see `AGENTS.md` §6). |

## How to start a new wiki

1. **Clone this repo** as its **own repository** in a new folder — a partner beside the project(s) it documents (see *Where it lives* above); open it in Obsidian (*Open folder as vault*).
2. **Drop 1–3 foundational documents** for the domain into `raw/` (a spec, an overview, a primer).
3. **Ask the agent to bootstrap:** *"Read IDEA.md and AGENTS.md, read the docs in `raw/`, and
   draft both Part A and Part B of DOMAIN.md, then propose the structure."* Review its
   proposal, request edits, and it scaffolds the domain folders.
4. **Start ingesting:** drop more sources into `raw/` and say *"ingest it."*

*(Prefer to write the brief yourself? Fill `DOMAIN.md` → Part A first, then ask the agent to derive Part B.)*

## Read order for the agent (every session)

IDEA.md (pattern, once) → AGENTS.md (mechanics) → DOMAIN.md (this domain's taxonomy).

## Tools (optional)

Obsidian for reading/graph view; Dataview for live tables over frontmatter; Marp for decks.
Everything is plain markdown in a git repo — version history and branching come for free.
