# ADR-0001: Idempotency without a natural key

**Status:** Accepted

## Context

The only data source is a CSV exported manually from Revolut. The export carries no stable, unique identifier per row. The file is re-imported freely, and successive exports can cover overlapping date ranges. Without a reliable key, the same expense can be inserted more than once, and a duplicated transaction silently inflates a monthly total — the exact error a budget tool exists to prevent. "No transaction duplicated even when re-importing the same CSV" is an explicit success criterion.

## Options considered

1. **Trust a CSV column as the primary key.** Simplest if one existed, but no column is both present and stable across exports.
2. **Hash the entire raw row.** No extra fields to trust, but the same logical transaction is serialised slightly differently between exports (`-12.5` vs `-12.50`), producing different hashes for one transaction — duplicates would still pass.
3. **Synthetic fingerprint over normalised identifying fields, plus an occurrence counter, plus a DB uniqueness constraint.** More code, but deterministic and self-verifying.

## Decision

Option 3. Build a deterministic ID in pure code:

- `row_fingerprint` = SHA-256 over `(timestamp-to-second, quantised amount, upper-stripped merchant/account/currency)`. Canonical normalisation makes `-12.5` and `-12.50` collide as intended.
- `assign_ids` appends a per-fingerprint occurrence counter, distinguishing two genuinely identical-looking charges in the same second.
- The DB insert is `ON CONFLICT (id_transazione) DO NOTHING`, making idempotency a guarantee of the database rather than of the caller.

## Consequences

- **Positive:** re-imports and overlapping windows are safe; the same rows always get the same IDs; the insert returns a real inserted/duplicate count. The fingerprint logic is pure and unit-tested without a database.
- **Negative:** the normalisation rules are load-bearing — a change to how amounts or strings are canonicalised silently changes every ID. This is called out in comments and locked by tests.
- **Follow-on:** the same "fail loud, never drop silently" principle drove the parser to raise on any unknown transaction `Type` rather than filter it away.
