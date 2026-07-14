# Dashboard Budget Mensile

**A personal finance pipeline that turns a raw Revolut CSV into a monthly budget-vs-actual dashboard — categorising every transaction with a local rule engine plus an LLM fallback, storing it in PostgreSQL, and forecasting next month with a weighted average.**

> **Status:** working personal tool, run once a month end-to-end from the terminal. Built solo, greenfield.
> **Demo:** there is no public demo — the dashboard renders real personal financial data, so it stays private. See [`assets/`](assets/) for redacted screenshots.

This repository is **documentation only**. It explains the architecture and the engineering decisions behind a private production codebase; it contains no application source and no data.

---

## What it does

Every month I export a CSV from Revolut and, in a single terminal session with a few confirmations, the system:

1. **Parses and de-duplicates** the export — even though Revolut gives each row no stable ID.
2. **Labels every transaction** with a hybrid engine: a local merchant→category pattern library first, the Anthropic API only for merchants never seen before, and a human confirmation step before any new rule is trusted.
3. **Persists** the labelled transactions to PostgreSQL (Supabase), where all `SUM`/`GROUP BY` aggregation lives.
4. **Forecasts** next month's budget with a recency-weighted average in pandas, excluding one-off spends that would otherwise poison the mean.
5. **Renders** a static HTML dashboard (Chart.js) with budget-vs-actual, a spend breakdown, KPIs, and a short **narrative written by Claude** — descriptive, never prescriptive.

It replaces a manual Google Sheets workflow: the recurring cost was import, categorisation, and month-end reconciliation done by hand.

## Architecture

```mermaid
flowchart TD
    CSV["Revolut CSV export"] --> Parser["Parser + synthetic fingerprint<br/>(core.py, pure)"]
    Parser --> Match{"Known merchant?"}
    Match -->|"local pattern match"| Assign["Assign category"]
    Match -->|"unknown merchant"| LLM["Anthropic API<br/>proposes a category"]
    LLM --> Human["Human confirms or corrects<br/>at the terminal"]
    Human --> PatternsDB[("merchant_pattern")]
    Assign --> DB[("PostgreSQL / Supabase")]
    Human --> DB

    DB -->|"SQL GROUP BY"| Compare["Budget vs actual"]
    DB -->|"SQL history"| Forecast["Recency-weighted forecast<br/>(pandas)"]
    Compare --> Narrative["Claude narrative summary"]
    Compare --> Render["Jinja2 + Chart.js"]
    Forecast --> Render
    Narrative --> Render
    Render --> HTML["Static HTML dashboard"]

    subgraph Python
        Parser
        Forecast
        Render
    end
```

Three layers with strict responsibilities:

| Layer | Where | Responsibility |
|---|---|---|
| Data | PostgreSQL on Supabase | Persistence **and aggregation** — every `SUM`/`GROUP BY` per category/month runs in SQL |
| Logic | Python (thin terminal scripts over a flat `budget/` package) | Parsing, labelling, pandas forecast, API calls |
| Presentation | Jinja2 → static HTML + Chart.js | Monthly dashboard with a Claude-written summary |

The core principle: **the database returns already-compact results; Python only applies weights and comparisons.** Aggregation is never moved into pandas. `core.py` is the root of the dependency graph — it imports no project module and touches no network, DB, or terminal, which keeps the hard logic (fingerprint, parser, forecast, matching) pure and testable without a database. See [ADR-0002](docs/decisions/0002-sql-aggregation-python-forecast.md).

## Stack

| Choice | Why |
|---|---|
| **Python 3.12** | Type hints (`X | None`, `frozenset[str]`), `Decimal` for money, strong CSV/data tooling |
| **PostgreSQL on Supabase** | A managed Postgres exercises real SQL (window-free `FULL OUTER JOIN`, `make_timestamp`, CTEs) instead of the toy semantics of SQLite — [ADR-0004](docs/decisions/0004-managed-postgres-over-sqlite.md) |
| **psycopg 3** | Direct connection so aggregations stay in SQL; `executemany` reports affected rows for idempotent inserts |
| **pandas** | The forecast's recency-weighted average and one-off exclusion are cleanest as a small dataframe transform |
| **Anthropic API** (`claude-sonnet-5`) | Structured output via `messages.parse()` + Pydantic for labelling; adaptive thinking for the narrative |
| **Pydantic** | Validates the LLM's structured label proposals before they reach domain code |
| **Jinja2 + Chart.js** | Static HTML needs no server; a self-contained file is the whole deliverable |
| **pytest** | 102 tests, one file per module; a `db` marker isolates tests that hit real Postgres inside a rollback transaction |

## Engineering challenges

Each of these is a real problem the code solves, written up in full (context → attempts → solution → lesson):

- **Idempotent ingestion of an ID-less CSV.** Revolut exports no stable row identifier, so re-importing overlapping date ranges risked silent duplicates. The fix is a deterministic fingerprint over canonically-normalised fields plus a per-instant occurrence counter, enforced by `ON CONFLICT DO NOTHING`. → [Data pipeline](docs/data-pipeline.md)
- **Categorising dirty merchant strings cheaply.** Merchant names arrive as `PAYPAL *NETFLIX` or `NETFLIX.COM AMSTERDAM`. A substring pattern library handles the long tail for free; the LLM is called only for genuinely new merchants, with a human confirming before any rule is saved. → [Hybrid labeling](docs/hybrid-labeling.md)
- **A taxonomy that survived Amazon.** One merchant → one category broke the moment Amazon appeared 10 times in a month with mixed purchases. Rather than bolt on a "don't save this pattern" flag, the taxonomy itself was redesigned. → [ADR-0003](docs/decisions/0003-hybrid-labeling-human-in-the-loop.md)
- **A forecast that ignores one-offs.** A €1,200 holiday in July must not inflate August's prediction. One-off subcategories are excluded from the weighted mean at the SQL layer, before pandas ever sees them. → [SQL/Python boundary](docs/sql-python-boundary.md)

## Deep dives

- [Data pipeline: idempotent ingestion without a natural key](docs/data-pipeline.md)
- [Hybrid labeling: local rules, LLM fallback, human in the loop](docs/hybrid-labeling.md)
- [The SQL / Python boundary: where aggregation stops and forecasting starts](docs/sql-python-boundary.md)
- [Architecture Decision Records](docs/decisions/)

## About

Built and maintained by **Gabriele Giudici** — [GitHub profile](https://github.com/giudicigabriele00-stack).

*Last updated: July 2026*
