# wsai-stfu

A Claude Code plugin that understands a request before building it, and reports how much it understood as a number.

## The problem it addresses

Given a vague goal, an agent starts building. It asks a couple of clarifying questions, feels satisfied, and proceeds. The aspects nobody surfaced stay invisible until delivery, and then cost forty phone calls.

"I understood the request" carries no information. Two agents say it after understanding different amounts, and neither can name what it still does not know.

## What replaces it

| Question | Answered by |
|----------|-------------|
| Did we find everything about the request? | coverage estimate + capture-recapture over independent extractors |
| How many aspects did nobody find? | count, with a confidence interval |
| Is this unknown ambiguous, or just unstated? | chance-corrected agreement between independent readers |
| Is this facet of the result acceptable? | sampling plan with a declared risk, not an opinion |
| Have we iterated enough? | estimated chance the next round finds something new |

Formulas, symbols, assumptions, sources: `math/`.

## Phases

```
vague request
  -> comprendre   search until the space is covered; ask only where readers diverge
  -> cadrer       turn understanding into facets, each with a falsifiable criterion
  -> realiser     build
  -> valider      sample each facet against its criterion; report the residual risk
```

`comprendre` cannot be skipped and does not exit on a feeling.

## Install for development

```bash
claude --plugin-dir ./wsai-stfu
```

Skills are namespaced: `/wsai-stfu:comprendre`.

## Status

Under construction. What exists is listed here; what does not is not claimed.

| Component | State |
|-----------|-------|
| `skills/comprendre` | written, not yet exercised end to end |
| `agents/extracteur` | written |
| `agents/adjudicateur` | written |
| `math/` | pending: formulas are being sourced before they are encoded |
| `skills/cadrer`, `realiser`, `valider` | not written |

Thresholds ship with no defaults. They are derived from a risk the user declares, because a default threshold is the same guesswork this plugin exists to remove.

MIT
