# Data pipeline: idempotent ingestion without a natural key

The ingestion path is deliberately the most defensive part of the system. A budget is only trustworthy if a transaction is never silently dropped and never silently duplicated. Two problems in the Revolut export make both failure modes easy to hit.

## Problem 1 — the export has no stable row ID

The README's original data model assumed the CSV would carry a unique transaction ID and flagged it as *"to re-verify during implementation: confirm the Revolut CSV actually exposes a stable, unique ID per row."* It does not. Re-importing the same file, or two exports whose date windows overlap, would insert the same expense twice — and a duplicated row quietly inflates a monthly total, which is exactly the kind of error a budget tool exists to prevent.

### Attempts

- **Trust a CSV column as the key.** Rejected: no column is both present and stable across exports.
- **Hash the whole row.** Fragile: the same logical transaction is serialised slightly differently between exports (`-12.5` vs `-12.50`), so a naive hash produces two IDs for one transaction.

### Solution

A synthetic identifier built in two steps, both in pure code in `core.py`:

1. **`row_fingerprint`** — a SHA-256 over the *identifying* fields after **canonical normalisation**: the amount is `quantize`d to two decimals, strings are `strip().upper()`ed, the timestamp is truncated to the second. Without the normalisation, `-12.5` and `-12.50` would hash differently and the duplicate would pass.
2. **`assign_ids`** — adds an occurrence counter *scoped per fingerprint*, so two genuinely distinct but identical-looking charges (same merchant, same amount, same second) still get distinct IDs. Because the fingerprint already contains the timestamp to the second, the count is effectively per-instant, not per-file: exports with different time windows assign the same IDs to the same rows.

```python
def row_fingerprint(
    data_esecuzione: datetime,
    importo: Decimal,
    impresa: str,
    conto: str,
    valuta: str,
) -> str:
    """Hash of the identifying fields, after canonical normalisation.

    The normalisation is not cosmetic: if one export writes -12.5 and the next
    -12.50, without quantize we would get two different hashes for the same
    transaction and the duplicate would slip through.
    """
    parti = [
        data_esecuzione.isoformat(timespec="seconds"),
        f"{importo.quantize(Decimal('0.01'))}",
        impresa.strip().upper(),
        conto.strip().upper(),
        valuta.strip().upper(),
    ]
    return _sha256("|".join(parti))
```

The database is the final backstop: the insert is `ON CONFLICT (id_transazione) DO NOTHING`, so idempotency is a property **guaranteed by the DB**, not merely hoped for. The insert also returns how many rows actually landed, so the script can report `inserted / already-present` truthfully.

## Problem 2 — an unknown row type must fail loud, not disappear

An early version filtered on a single hard-coded transaction type (`CARD_PAYMENT`) and dropped everything else. That is dangerous: the day Revolut introduces a new `Type`, matching rows would vanish from the monthly total with no signal.

The parser now partitions **every** `Type` into one of two explicit sets — included (real card spend and refunds) or excluded (transfers between the user's own pockets). A `Type` in neither set **raises**:

```python
ignoti = {r["Type"].strip() for r in tutte} - TIPI_INCLUSI - TIPI_ESCLUSI
if ignoti:
    raise ValueError(
        f"Unknown Type in {Path(path).name}: {sorted(ignoti)}. "
        "Add it to TIPI_INCLUSI or TIPI_ESCLUSI in core.py."
    )
```

Two more filter rules are deliberate:

- **Refunds are imported with a positive amount** — a return has to *lower* a category's total, not be discarded.
- **`PENDING` rows are skipped** — their amount and timestamp can still change on settlement (a restaurant re-capture, a currency conversion), which would produce an ID that no longer matches the final row.

## Lesson

The two hardest bugs in a data pipeline are the silent ones: a dropped row and a duplicated row both produce a plausible-looking wrong number. The cheapest insurance was to make *silence impossible* — normalise before hashing, count occurrences instead of trusting uniqueness, and raise on anything unclassified rather than filtering it away. Deciding the invariants (money is `Decimal`, expenses keep their sign, every `Type` is accounted for) up front was worth more than any amount of later validation.

See also [ADR-0001: idempotency without a natural key](decisions/0001-idempotency-without-natural-key.md).
