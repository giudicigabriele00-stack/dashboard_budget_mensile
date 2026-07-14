# ADR-0004: Managed PostgreSQL (Supabase) over SQLite

**Status:** Accepted

## Context

This is a single-user, local, once-a-month tool. A file-based SQLite database would more than cover the functional need and require zero infrastructure. The project has an explicit secondary goal beyond just working: building it should exercise patterns that transfer to real backend work.

## Options considered

1. **SQLite.** Zero setup, no network, no credentials. But its SQL is permissive (dynamic typing, limited `ALTER TABLE`, no real `NUMERIC` semantics) and it doesn't resemble a production datastore.
2. **Local PostgreSQL.** Real SQL, but another local service to run and manage.
3. **Managed PostgreSQL on Supabase (free tier).** Real Postgres, a real connection string and secret to manage, nothing to run locally.

## Decision

Option 3. The stated rationale is to prefer the "real job" pattern where it doesn't bloat v1: a managed Postgres exercises genuine SQL — CTEs, `FULL OUTER JOIN`, `make_timestamp`/`make_interval`, `NUMERIC(10,2)` for money, `CHECK` constraints, `ON CONFLICT` upserts — and forces disciplined secret handling via a git-ignored `.env` loaded from a declared project root.

## Consequences

- **Positive:** the SQL written here is the SQL one would write against a production database; money is stored as `NUMERIC(10,2)`, never a float; tests that hit the real DB run inside a rollback transaction and are gated behind a `db` marker so the default suite stays offline. The schema file is idempotent/realigning (constraints dropped and recreated on each apply), so there are no migrations to maintain at this scale.
- **Negative:** a network round-trip and a live credential are now required for the DB-backed paths; the free tier imposes limits the project stays well within. For a single user these costs are marginal and accepted in exchange for the transferable practice.
