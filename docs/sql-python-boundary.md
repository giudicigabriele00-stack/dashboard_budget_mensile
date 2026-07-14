# The SQL / Python boundary: where aggregation stops and forecasting starts

A recurring temptation in a data project is to pull rows into pandas and do everything there. This system draws a hard line instead: **the database does aggregation, Python does the reasoning that needs weights and comparisons.** The database returns already-compact results (one row per category/month); Python never re-aggregates.

## Aggregation lives in SQL

The month's budget-vs-actual is a single query. It uses a `FULL OUTER JOIN` because a category can have a budget with no spend (tax set aside but not yet paid) or spend with no budget (a brand-new category) — an inner join would silently drop either case.

```sql
WITH speso AS (
    SELECT label, SUM(-importo) AS effettivo
    FROM transazioni
    WHERE data_esecuzione >= make_timestamp(%(anno)s, %(mese)s, 1, 0, 0, 0)
      AND data_esecuzione <  make_timestamp(%(anno)s, %(mese)s, 1, 0, 0, 0)
                             + INTERVAL '1 month'
    GROUP BY label
),
previsto AS (
    SELECT label, importo AS previsto
    FROM budget
    WHERE anno = %(anno)s AND mese = %(mese)s
)
SELECT COALESCE(s.label, p.label) AS label,
       COALESCE(p.previsto, 0)    AS previsto,
       COALESCE(s.effettivo, 0)   AS effettivo
FROM speso s
FULL OUTER JOIN previsto p ON p.label = s.label
ORDER BY effettivo DESC, label
```

Note `SUM(-importo)`: amounts keep the CSV's sign (negative = expense), so every spend aggregation flips it. That invariant is documented once and applied everywhere, rather than storing absolute values and losing the ability to represent a refund.

## One-off exclusion happens *before* pandas

The forecast must not be polluted by non-recurring spend — a €1,200 holiday in July cannot inflate August's prediction. Rather than filter in pandas, the exclusion is pushed into the history query, so the dataframe only ever contains forecastable rows:

```sql
  AND (NOT %(escludi)s OR sottocategoria IS NULL
       OR NOT (sottocategoria = ANY(%(one_shot)s)))
```

The list of one-off subcategories is passed as a parameter from the same Python constant that drives every other taxonomy rule — SQL and Python share one definition.

## The forecast is where Python earns its place

What SQL *shouldn't* do is the weighting. The forecast is a recency-weighted average — the most recent closed month counts most — with two special cases: subscriptions are carried forward at their fixed amount (no averaging), and manual-only labels (e.g. taxes) are proposed at zero for the user to fill in. Crucially, the weights **renormalise when months are missing**, so a category with only two months of history isn't under-counted:

```python
for label, gruppo in df.groupby("label"):
    if label in core.MANUAL_ONLY_LABELS:
        forecast[label] = Decimal("0.00")          # user enters by hand
    elif label in core.SUBSCRIPTION_LABELS:
        ultimo = gruppo.loc[gruppo["offset"].idxmin()]
        forecast[label] = _arrotonda(Decimal(ultimo["speso"]))   # fixed, no mean
    else:
        numeratore = sum(
            Decimal(r["speso"]) * Decimal(str(PESI[r["offset"]]))
            for _, r in gruppo.iterrows()
        )
        denominatore = sum(Decimal(str(PESI[o])) for o in gruppo["offset"].unique())
        forecast[label] = _arrotonda(numeratore / denominatore)   # renormalised
```

Money stays `Decimal` throughout — the weights are the only floats, and they are converted to `Decimal` before multiplication so no float ever touches an amount.

## Lesson

Keeping aggregation in SQL wasn't dogma — it kept each layer doing what it is best at and made the Python trivially testable. The forecast logic is pure: it takes a list of dicts and returns a dict, with no database in sight, so its edge cases (missing months, subscription carry-forward, empty history) are covered by fast unit tests. The layered split the project committed to early is what makes a future move to a FastAPI web app *additive* — new entry points over the same tested modules — rather than a rewrite.

See [ADR-0002: SQL for aggregation, Python for forecast](decisions/0002-sql-aggregation-python-forecast.md).
