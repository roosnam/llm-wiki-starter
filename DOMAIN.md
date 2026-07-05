# DOMAIN.md — &lt;Domain / Project Name&gt;

The **domain-specific** layer of this wiki. [AGENTS.md](AGENTS.md) (symlinked as `CLAUDE.md`
for Claude Code) is the generic, portable mechanics; **this file** is the part that changes
per project — it captures the domain's nuances and, from them, the folder taxonomy, `type:`
vocabulary, page templates, and depth.

## How this file works

- **Bootstrapping (agent-led).** You don't have to write Part A cold. Drop 1–3 foundational
  documents (a spec, an overview, a primer) into `raw/` and ask the agent to *propose a
  structure*. It reads them and **drafts both Part A (brief) and Part B (taxonomy)**; you
  review and request edits; it scaffolds the folders. (Prefer to write Part A yourself? Still
  fine — fill it in below first.)
- **Portability.** To start a wiki for a different domain, copy `IDEA.md` + `AGENTS.md` (+
  its `CLAUDE.md` symlink) + this file and replace Part A. `AGENTS.md` never needs touching.
- **Evolution.** Taxonomy changes happen in **Part B here** (not `AGENTS.md`); append a
  `schema` entry to `log.md` explaining the change.

**Read order every session:** IDEA.md → AGENTS.md → DOMAIN.md.

---

## Part A — Domain brief  *(agent drafts this from your seed docs; you curate — or fill it yourself)*

- **What this vault documents:** &lt;one paragraph: the subject and its scope&gt;
- **Functions / lenses to capture:** &lt;the disciplines or viewpoints, if any — e.g. for a
  hardware IP: architecture, microarchitecture, RTL, verification&gt;
- **The natural "kinds" of things here:** &lt;the recurring object types — e.g. people,
  organizations, events, components, claims, places, characters…&gt;
- **Primary organizing axis:** &lt;which kind is primary; what is a facet vs a first-class
  page; and why&gt;
- **Domain nuances:** &lt;verbatim tables? figures/media to pull local? acronym-dense?
  contradictions likely? reference standards that deserve their own pages?&gt;
- **Depth preference:** &lt;MAXIMAL (a page per thing) | MODERATE (page per major object) |
  OVERVIEW (summaries only)&gt;

## Part B — Derived taxonomy  *(agent-maintained — leave blank until Part A is filled)*

_Empty. After Part A is filled, ask the agent to propose:_
- _the domain folders (beyond the generic `sources/ concepts/ notes/`),_
- _the `type:` vocabulary,_
- _the "where does a page go?" rules,_
- _the depth policy, and_
- _a template (frontmatter + sections) per page type._
