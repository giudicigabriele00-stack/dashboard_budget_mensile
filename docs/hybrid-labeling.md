# Hybrid labeling: local rules, LLM fallback, human in the loop

Every transaction needs a category before it is worth anything to a budget. Doing that by hand was the single most tedious part of the old Google Sheets workflow. Doing it purely with an LLM would be slow, non-deterministic, and needlessly expensive. The system uses a three-stage pipeline that gets cheaper the longer it runs.

## The three stages

```mermaid
flowchart LR
    Tx["Transaction<br/>(dirty merchant string)"] --> Match{"Local pattern<br/>matches?"}
    Match -->|"yes"| Done["Category assigned<br/>(zero API cost)"]
    Match -->|"no"| LLM["Anthropic API<br/>proposes category"]
    LLM --> Confirm{"Human confirms<br/>at terminal?"}
    Confirm -->|"accept"| Save["Save new pattern"]
    Confirm -->|"correct"| Save
    Save --> Done
```

1. **Local pattern library first.** A merchant→category table, matched by **substring**, not equality — because the strings arrive dirty: `PAYPAL *NETFLIX`, `NETFLIX.COM AMSTERDAM`. The longest matching pattern wins, so a specific rule (`bar rossi`) overrides a generic one (`bar`).
2. **LLM only for the unknown.** A merchant no pattern recognises goes to the Anthropic API, which returns a *structured* proposal validated against the canonical taxonomy.
3. **Human confirmation before trust.** The proposal does **not** enter the library until the user accepts or corrects it at the terminal. Only validated rules are saved, so a wrong label can't crystallise and propagate silently. New merchants are few per month, so the interactivity costs nothing in practice — and at steady state the library intercepts almost everything, driving the API cost toward zero.

## Substring matching for dirty data

```python
def match_pattern(impresa: str, patterns: Sequence[Pattern]) -> Pattern | None:
    """Find the pattern that recognises the merchant.

    Substring match, not equality: merchant strings arrive dirty
    (`PAYPAL *NETFLIX`, `NETFLIX.COM AMSTERDAM`). The longest pattern wins,
    so a specific rule (`bar rossi`) overrides a generic one (`bar`).
    """
    ago = impresa.lower()
    candidati = [p for p in patterns if p.pattern.lower() in ago]
    if not candidati:
        return None
    return max(candidati, key=lambda p: len(p.pattern))
```

## Structured LLM output, validated twice

The API call uses `messages.parse()` with a Pydantic model rather than free text or an assistant prefill (which returns a 400). The proposal is validated against the taxonomy *before* it is returned, and again at the confirmation step — the LLM is never trusted to stay inside the allowed label set on its own.

```python
class Proposta(BaseModel):
    label: str
    sottocategoria: str | None
    motivazione: str


def propose_label(client: anthropic.Anthropic, impresa: str) -> Proposta:
    risposta = client.messages.parse(
        model=MODELLO,
        max_tokens=1024,
        output_config={"effort": "low"},   # short classification, low effort
        system=SYSTEM,
        messages=[{"role": "user", "content": f"Merchant: {impresa}"}],
        output_format=Proposta,
    )
    proposta = risposta.parsed_output
    if not core.is_valid(proposta.label, proposta.sottocategoria):
        raise ValueError(
            f"Invalid proposal for {impresa!r}: "
            f"({proposta.label!r}, {proposta.sottocategoria!r})"
        )
    return proposta
```

A small guardrail closes the loop: the pattern the user chooses to save must be a **substring of the merchant it came from**, otherwise it would never match the very row being labelled (e.g. saving `hbomax` against a `Max` charge). The confirmation loop re-prompts until it is.

## The Amazon problem — when the taxonomy itself was wrong

The whole model assumes **one merchant → one category**. Amazon broke it: in one month it appeared 10 times, and for the user it is *"usually books, but it depends on the transaction."* The CSV carries no product detail, so no automation can tell a book from anything else — the choice is inherently human and per-transaction. Saving `amazon → books` would auto-label the other nine rows (and wrongly catch "Amazon Prime" by substring).

The obvious fix was a mechanism to *not* save a pattern for certain merchants. That was rejected as a special case bolted onto the model. Instead the **taxonomy was redesigned**: the top-level `shopping` and `books` labels were replaced with a single `acquisti` ("purchases") label carrying *optional* subcategories. Amazon became one pattern, `amazon → acquisti`, with no subcategory — every row labelled together, no per-transaction question, and the book/shopping distinction deferred to a future step if Revolut ever exports the detail. The rationale is written up in [ADR-0003](decisions/0003-hybrid-labeling-human-in-the-loop.md).

## Lesson

The interesting decision here was resisting the tempting local fix. A "skip pattern for these merchants" flag would have worked for Amazon and left a landmine for the next irregular merchant. Reshaping the taxonomy so that *optionality* was a first-class concept solved the general case. It also confirmed the value of a **single source of truth**: the taxonomy lives in one Python constant, the SQL `CHECK` constraints replicate it, and a test fails if they ever drift — so a change like this touched one canonical place plus its mirror, not a dozen scattered strings.
