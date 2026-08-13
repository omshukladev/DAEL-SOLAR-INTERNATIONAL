# Session Log — Reneo Backend Assessment

Working log for the AI agent + the user. Updated after EVERY chunk.

## Legend

- Status: ✅ done | 🔵 in progress | ⏸ waiting on user | ❌ blocked
- Each chunk ends with: report to user → user approval → next chunk.

## High-level phase plan

| Phase | Content | Points at stake | Status |
| --- | --- | --- | --- |
| P0 | User: Supabase project + keys, GitHub repo | blocking | ⏸ |
| P1 | Scaffold + tracking infra + error shape | — | 🔵 |
| P2 | Schema migration (tables, constraints, indexes) | 15 | pending |
| P3 | RLS + triggers | 15 | pending |
| P4 | Auth + stores + products API + search | 5+3 | pending |
| P5 | Orders transaction (server pricing, atomic stock) | 10+20 | pending |
| P6 | Idempotency + events outbox | 5+5 | pending |
| P7 | Automated tests (incl. racing test 5) | 10 | pending |
| P8 | Seed + EXPLAIN capture | 5 | pending |
| P9 | README (D1–D3) + OpenAPI + video script | 10+2 | pending |
| P10 | Push to GitHub (real commit history) | 2 | pending |

## Chunk log

### P1-C1 · Tracking infra — ✅
**Date:** 2026-08-12
**Files touched:**
- `AGENT.md` (new) — rules for every future session: chunk-by-chunk, report & stop, user runs git, docs first.
- `docs/session-log.md` (new) — this file.
- `docs/major-errors.md` (new) — error journal.
- `docs/plan-phases-todos.md` (new) — the approved plan broken into phases + chunk todos.

**What was done:** set up the working rules and the tracking docs so sessions are resumable and the user stays in control.

**Decisions locked:**
- The user runs all git commands; the agent only provides them.
- API docs: OpenAPI via `@fastify/swagger` (free) — Postman collection optional later.
- User does not want the whole codebase built in one go; chunk-by-chunk with approval.

**Q&A:**
- Q: Is OpenAPI/Swagger free? → A: Yes. `@fastify/swagger` + Swagger UI are open source. SwaggerHub (paid SaaS) is not needed.
- Q: Who runs git? → A: The user runs it; agent provides commands.

**Git commit message for this chunk:**
```
docs: add agent rules, session log, error journal and phase plan

- AGENT.md: chunk-by-chunk workflow, user owns git, docs-first rules
- docs/session-log.md: resumable working log for all sessions
- docs/major-errors.md: error journal template
- docs/plan-phases-todos.md: approved plan broken into P<phase>-C<chunk>
```

**How to verify this chunk:** read `AGENT.md`, then `docs/session-log.md`, then `docs/plan-phases-todos.md`.

---

### Next chunk: P1-C2 · Scaffold — ⏸ waiting for user approval
