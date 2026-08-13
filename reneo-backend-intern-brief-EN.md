## Reneo

## Reneo — Backend Developer Internship

## Technical Assessment — Candidate Brief

Role: Backend Developer Intern Stack: Node.js / TypeScript / Supabase / PostgreSQL Effort: ~8 hours of work — 7 calendar days to return it Deliverables: GitHub repository + working API + Supabase database + documentation + short video

## Context

Reneo is a commerce platform for solo entrepreneurs in Africa. Many sellers share one platform, each managing their own catalogue, while customers place orders across sellers.

You are being asked to build the backend of a slice of that.

What we evaluate: correctness, security, and the way you reason about data. Not the user interface — there is none to build. An API with a well-designed schema, real constraints and passing tests beats a larger API that loses an order under load.

## Scope

The work is split into a mandatory core, a set of harder challenges, and a written question. Build the core first and completely, then move to the challenges in the order given — they are ordered by how much they tell us about you.

Eight hours is a cap, not a target. An incomplete submission with a README that states plainly what is missing and why scores better than a broken attempt at everything.

## PART A — Core (mandatory)

## A1. Authentication and roles

Supabase Auth, with a profiles table linked to authenticated users. Two roles: SELLER and CUSTOMER.

A seller manages only their own resources. A customer must never reach a seller endpoint by changing a user_id in a request payload.

## A2. PostgreSQL schema — you design it

At minimum: profiles , stores , products , orders , order_items , inventory , with these relationships:

```
User → Store → Products → Inventory Customer → Order → Order Items
```

We deliberately do not give you the columns. Primary keys, foreign keys, constraints, indexes, data types and relationships are the exercise. Be ready to justify each choice — including how you chose to store money.

## A3. Product API (seller)

Create, update, delete or archive, list own products, read one product.

POST /products

PATCH /products/:id DELETE /products/:id

With proper input validation.

GET /products

GET /products/:id

## A4. Search and pagination

Assume Reneo holds one million products. Build GET /products with pagination, text search, category, minimum and maximum price, availability, and sorting.

We want to see that you are thinking about PostgreSQL and indexes, not only about JavaScript. Include the EXPLAIN output for your main query in the README, or say why you could not.

## A5. Orders — the server owns the truth


## POST /orders

```
{ "items": [ { "product_id": "…", "quantity": 2 } ] }
```

The backend must itself resolve the real price, the availability, the seller and the stock.

A price sent by the client is never the source of truth. If an attacker changes 50,000 FCFA to 500 FCFA in their browser, the order must not be created at 500 FCFA. Note that the client does not send a price at all in the payload above — that is deliberate, and your API should reject it if one appears.

## A6. Row Level Security

Mandatory. Seller A must not be able to modify Seller B’s products, delete them, read their private information, or alter their orders.

Include your policies in the repository. We will run this test ourselves:

Sign in as Seller A and attempt to modify Seller B’s product with a direct API call.

We expect a denial from the database. A hidden button is not an access control.

## A7. Error handling

A consistent error shape across the API, covering at least: 400 invalid input, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict (stock, for instance), 500 internal.

## PART B — Challenges (in this order)

## B1. Concurrent stock — the most important exercise in this test

Stock remaining: 1. Two customers order the last item at the same instant.

A naive implementation accepts both orders. Yours must not.

After two simultaneous requests, exactly one order succeeds; the other receives an appropriate response — out of stock, 409 .

Your README must explain how you achieved this and why your approach holds: what exactly is atomic, what is locked, and what happens to the second request while the first is in flight. If you considered another approach and rejected it, say why.

## B2. Idempotency

The customer double-clicks “Order”, or their network retries the request automatically. Two identical orders should not be created.

Make POST /orders idempotent, implement it, and explain the mechanism — including how long you keep the key and what happens if the same key arrives with a different payload.

## B3. Events on order creation

When an order is created, emit an event — ORDER_CREATED — so the seller can be notified of a new order.

Order → Event → Notification

Supabase Realtime, a webhook, or another architecture you justify. Explain what happens if the notification fails: is the order lost, retried, or orphaned?

## PART C — Automated tests (mandatory)

At minimum, these five:

| # | Scenario | Expected |
| --- | --- | --- |
| 1 | Seller A creates a product | Success |
| 2 | Seller B attempts to modify it | Denied |
| 3 | Customer orders an available product | Success |
| 4 | Customer orders more than the stock | Denied |
| 5 | Two simultaneous orders for the last item Exactly one succeeds |   |

Test 5 is the one we read first. A test that fires two requests sequentially does not test concurrency — make sure yours actually races


them.

## PART D — Written (in the README)

D1. Scaling. Your backend works with 100 users. Reneo now has 10 million users, several million products and a high order volume. How does the architecture evolve? Include a diagram.

Consider — without being bound to any of it — the database, caching, queues, workers, storage and monitoring. What breaks first, and how do you know? What would you not do yet, and why?

D2. What did you not have time to do, and what would you do next with two more days?

D3. Where did you use a library or an AI assistant for something you could not have written yourself, and what did you learn about it afterwards? This is asked in good faith — an honest answer costs you nothing.

## Deliverables

- 1. GitHub repository with real commit history — not one initial commit.

- 2. README with architecture, setup, technical choices and known limitations, plus your Part D answers.

- 3. SQL migrations that rebuild the database from scratch.

- 4. RLS policies, in the repository.

- 5. API documentation — OpenAPI/Swagger or a Postman collection.

- 6. Automated tests, runnable with a documented command.

- 7. .env.example — and no real secrets anywhere in the repository, including in the Git history.

- 8. A 3 to 5 minute video walking through how it works, including the concurrency test running.

## Ground rules

- You may use AI assistants and libraries. You must be able to explain every line — the follow-up session is a code walkthrough and we choose the file.

- If something here is ambiguous, decide, record the assumption in your README, and move on.

## Follow-up session (shortlisted candidates)

45 minutes, screen shared: a code walkthrough, a live exercise you have not seen, and your questions for us.

## Scoring — 100 points

| Criterion | Points |
| --- | --- |
| Concurrency & transactional correctness (B1) | 20 |
| Database design — schema, constraints, indexes | 15 |
| Security — RLS, authorization, secrets | 15 |
| Order logic & server-side price integrity | 10 |
| Automated tests, especially test 5 | 10 |
| Scaling reasoning (D1) | 10 |
| Search & pagination at scale | 5 |
| Idempotency (B2) | 5 |
| Events & notification (B3) | 5 |
| Error handling & API consistency | 3 |
| Documentation, honesty about limitations, Git history | 2 |

Half the score sits on correctness under concurrency, schema design and security. That is deliberate: those are the three things that are expensive to fix later, and the three that a tutorial will not teach you.

Good luck.
