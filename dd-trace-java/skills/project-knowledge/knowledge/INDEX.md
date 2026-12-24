# dd-trace-java knowledge base

Reusable, **non-obvious** knowledge for working in the dd-trace-java repo. One entry per file under
`entries/`. This index is auto-loaded into context at session start (only in dd-trace-java) and grows
via `/project-knowledge save`. Keep it curated and concise — prune stale entries. Knowledge that applies
to any repo belongs in the global `/knowledge-base` instead.

## Entries
- [RASP blocking → telemetry flow](entries/appsec-rasp-blocking-telemetry.md) — one success/failure/irrelevant outcome per match (WAFModule `finally` + BlockResponseFunction `finally`); EventDispatcher swallows listener exceptions after `setAction` (block still happens); `block:success` = BRF returned true (Undertow, Netty 4.1 optimistic)
- [PR review workflow](entries/pr-review-workflow.md) — /code-review line numbers may be diff positions: re-resolve at head SHA; post one COMMENT review in English, relevant findings only
