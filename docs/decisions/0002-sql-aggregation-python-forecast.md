# ADR-0002: SQL for aggregation, Python for the forecast

**Status:** Accepted

## Context

The system computes monthly totals per category, a budget-vs-actual comparison, and a recency-weighted forecast. pandas is already a dependency, so the path of least resistance is to load raw rows into a dataframe and do all of it in Python. A clear boundary was needed before that default set in.

## Options considered

1. **Everything in pandas.** Load transactions, aggregate, compare, and forecast in one place. Uniform, but the database becomes a dumb row store and every month pulls all rows over the wire to re-derive sums the DB could have produced.
2. **Everything in SQL.** Even the weighted forecast as a query. Keeps data movement minimal, but the weighting is iterative and hand-tuned; expressing renormalising weights and special-cased categories in SQL is awkward and hard to test.
3. **Split by strength: SQL aggregates, Python reasons.** The DB returns one compact row per category/month; Python applies weights and comparisons.

## Decision

Option 3. Every `SUM`/`GROUP BY` per category/month runs in SQL (including a `FULL OUTER JOIN` for budget-vs-actual and the one-off exclusion in the history query). Python receives already-compact results and never re-aggregates. The recency-weighted average, subscription carry-forward, and manual-only handling live in a pure pandas function that takes a list of dicts and returns a dict.

## Consequences

- **Positive:** minimal data movement; the database does what it is best at; the forecast is a pure function with no DB in sight, so its edge cases (missing months, empty history, subscription carry-forward) are covered by fast unit tests. Tests that hit real Postgres are marked `db` and run inside a rollback transaction.
- **Negative:** logic is split across two languages, so a reader must look in two places to follow a number end to end. Mitigated by keeping the SQL small and documenting the boundary.
- **Follow-on:** this layering is what makes a future FastAPI web app additive — new entry points over the same tested modules — instead of a rewrite.
