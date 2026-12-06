# LogBook Institution System Architecture

```mermaid
flowchart LR
    Web["University Portal
(Next.js App Router)"] --> GoAPI["Single Static Go Binary
(Go 1.26 · chi v5 · pgx v5)"]
    GoAPI --> PG[("PostgreSQL 16
org_id Row-Level Security")]
```

## Strict Engineering Invariants
- **Single Database Writer:** Only the Go API reads from or writes to PostgreSQL—Next.js never queries the database directly, enforcing one unified authorization surface.
- **JWT-Derived Tenant Scope:** `org_id` is always extracted from verified JWT claims, never trusted from client request bodies.
- **Minimal Dependency Budget:** Strict direct Go dependency discipline (~7 direct Go dependencies) for fast builds, small binaries, and predictable security audits.
- **Automated Isolation & Negative Permission Tests:** Every repository query pairs with a real-Postgres cross-tenant test proving Org A cannot access Org B, and every capability check includes negative denial tests.
