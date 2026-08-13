# AGENT.md — Working Rules for AI Agents

Read this file FIRST in every session. Then read `docs/session-log.md`.

## Project

Backend assessment for Reneo (multi-seller commerce platform).
Stack: Node.js + TypeScript + Fastify + Supabase (PostgreSQL, Auth, RLS).
Brief: `reneo-backend-intern-brief-EN.md` (repo root).
Approved plan: `~/.commandcode/plans/reneo-backend-assessment.md`.

## Hard rules for the agent

1. Work **phase by phase, chunk by chunk**. NEVER write the whole codebase in one go.
2. After EVERY chunk:
   a. Update `docs/session-log.md` (status, files touched, what was done, decisions, Q&A).
   b. Update `docs/major-errors.md` if anything failed and how it was fixed.
   c. STOP and report to the user:
      - what was done in this chunk and which files were touched
      - questions asked / answers given
      - an industry-level git commit message
      - how to start or test this chunk
   d. WAIT for the user's explicit approval before the next chunk.
3. **Git: the USER runs all git commands.** The agent only provides the exact commands
   (init, add, commit, push). Never run git unless the user says otherwise.
4. Keep each chunk small enough to review in one sitting. If a chunk grows big, split it.
5. Never skip or defer user questions. Answer them in the chunk report.
6. Chunk numbering: `P<phase>-C<chunk>` (e.g. P2-C1). The todo list mirrors this granularity.

## Coding rules

- TypeScript strict; Fastify; raw SQL via `pg`; `@supabase/supabase-js` for auth only.
- Money = integer FCFA (XOF has no minor unit). No floats.
- RLS is the real access-control layer; the API adds checks but the DB enforces.
- Every endpoint returns the same error shape (brief A7).
- No secrets in the repo; `.env` is gitignored, `.env.example` documents everything.
- Commit messages: imperative mood, industry style.

## API docs decision (locked)

OpenAPI via `@fastify/swagger` (free, open source; served at `/docs`, `openapi.json`
committed to the repo). Postman collection is an optional later export. SwaggerHub
(paid SaaS) is NOT needed — Swagger UI itself is free.
