# ADR-0003: Hybrid labeling with a human in the loop

**Status:** Accepted

## Context

Every transaction needs a category. Merchant strings arrive dirty (`PAYPAL *NETFLIX`, `NETFLIX.COM AMSTERDAM`). Manual categorisation was the most tedious part of the workflow being replaced; fully automatic categorisation risks silently miscategorising spend, which corrupts the budget without any signal. A related structural problem surfaced during implementation: some merchants (Amazon) genuinely span multiple categories within one month, breaking a one-merchant-one-category assumption.

## Options considered

1. **Send every transaction to the LLM.** Simple, but slow, non-deterministic, and pays an API cost for merchants seen every month.
2. **Local rules only.** Cheap and deterministic, but requires hand-authoring every rule and offers nothing for a genuinely new merchant.
3. **Hybrid: local patterns first, LLM only for unknowns, human confirmation before a rule is saved.** More moving parts, but cost trends to zero and no unverified label is ever trusted.

For the Amazon sub-problem specifically:

- **3a. A "do not save a pattern" flag for certain merchants.** A local patch that leaves the next irregular merchant unsolved.
- **3b. Redesign the taxonomy so optional subcategories are first-class.** Solves the general case.

## Decision

Option 3, with 3b for the taxonomy. Substring matching (longest pattern wins) handles the long tail for free. Unknown merchants go to the Anthropic API via `messages.parse()` with a Pydantic model, validated against the canonical taxonomy. The proposal enters the pattern library only after the user confirms or corrects it at the terminal. `shopping` and `books` were collapsed into a single `acquisti` label with *optional* subcategories, so Amazon becomes one pattern with no subcategory.

## Consequences

- **Positive:** at steady state the local library intercepts almost everything, so API cost trends to zero; no wrong label crystallises silently; the taxonomy change generalised beyond Amazon. The taxonomy lives in one Python constant that the SQL `CHECK` constraints mirror, with a test enforcing alignment.
- **Negative:** import is interactive, not fully unattended — acceptable because new merchants are few per month. The book/shopping distinction for `acquisti` is deferred until the source data can support it.
