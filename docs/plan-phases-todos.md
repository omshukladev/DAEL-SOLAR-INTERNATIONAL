# Plan — Phases & Chunk Todos

Mirror of the approved plan (`~/.commandcode/plans/reneo-backend-assessment.md`),
broken into phases and chunks. The agent's todo list matches this file exactly.

## Phases (ordered by points at stake)

| Phase | Content | Points at stake |
| --- | --- | --- |
| P0 | User: Supabase project + keys, GitHub repo | blocking |
| P1 | Scaffold + tracking infra + error shape | — |
| P2 | Schema migration (tables, constraints, indexes) | 15 |
| P3 | RLS + triggers | 15 |
| P4 | Auth + stores + products API + search | 5 + 3 |
| P5 | Orders transaction (server pricing, atomic stock) | 10 + 20 |
| P6 | Idempotency + events outbox | 5 + 5 |
| P7 | Automated tests (incl. racing test 5) | 10 |
| P8 | Seed + EXPLAIN capture | 5 |
| P9 | README (D1–D3) + OpenAPI + video script | 10 + 2 |
| P10 | Push to GitHub (real commit history) | 2 |

## Chunks

- [x] P1-C1 Tracking infra (AGENT.md, docs, git init, .gitignore)
- [ ] P1-C2 Scaffold (package.json, tsconfig, .env.example, src skeleton)
- [ ] P1-C3 Fastify bootstrap + consistent error shape (A7)
- [ ] P0 (user) Supabase project + keys, GitHub repo
- [ ] P2-C1 Schema migration 0001 (tables, types, constraints)
- [ ] P2-C2 Indexes + money decision write-up
- [ ] P3-C1 RLS helper functions (current_role, owns_store, owns_product)
- [ ] P3-C2 RLS policies for all tables (A6)
- [ ] P3-C3 Triggers (profile creation, role lock, search_vector)
- [ ] P4-C1 Auth route (signup) + JWT verify + role checks (A1)
- [ ] P4-C2 POST /stores + products CRUD (A3)
- [ ] P4-C3 GET /products search + pagination (A4)
- [ ] P5-C1 Orders transaction, server-side pricing, atomic stock (A5 + B1)
- [ ] P6-C1 Idempotency (B2)
- [ ] P6-C2 Outbox + events worker (B3)
- [ ] P7-C1 Test helpers (users, JWTs, inject)
- [ ] P7-C2 Tests 1–2 (products, RLS denial)
- [ ] P7-C3 Tests 3–4 (orders, oversell denial)
- [ ] P7-C4 Test 5 racing concurrency (the one they read first)
- [ ] P8-C1 Seed script + EXPLAIN capture
- [ ] P9-C1 README + D1–D3 written answers
- [ ] P9-C2 OpenAPI + .env.example + video script
- [ ] P10 Push to GitHub with real commit history
