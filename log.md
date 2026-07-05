# Log

Chronological, append-only record of what happened in this wiki. Never rewrite past entries —
only append. Each entry header is a level-2 heading of the form `[YYYY-MM-DD] <op> | <title>`,
where `<op>` is one of: ingest, query, lint, note, schema, sync.

Tail the log with: `grep "^## \[" log.md | tail -5`

---

<!-- No entries yet. The first is typically:
## [YYYY-MM-DD] schema | Vault created from llm-wiki-starter; domain brief filled + structure proposed
-->
