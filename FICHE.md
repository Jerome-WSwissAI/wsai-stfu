# FICHE — wsai-stfu

## OBJECTIVE

Vague sentence · shaky goal -> forced discovery -> result far past what was asked.
Curiosity before building. Every facet validated to the millimetre.
Every decision falls from a computed quantity, never from wording.

## STANDING RULES

| Rule | Consequence |
|------|-------------|
| No AI-written file is a source of truth | Including every file in this repo, including this one |
| Docs are derived from what exists | Source index · declared interfaces · run output — never narration |
| Verbal qualifiers are not results | A claim carries a number, a threshold, and the residual risk |
| Silence is not consent | Three states only: accepted · refused with reason · pending |
| No quality regression | Best tool, always; unblock it or ask; never a silent downgrade |
| Only the user's words enter the fiche | Every line carries the entry id it came from |

---

## 1 — WHAT THE PLUGIN MUST ENABLE

### 1.1 Understand before building

| Must enable | How it is realized | How it is measured |
|-------------|--------------------|--------------------|
| Refuse to build on an unexplored request | Building phase unreachable until the discovery gate opens | Gate state is a computed value, not a phase the agent may skip |
| Find aspects nobody framed | k extractors run in parallel, blind to each other | Overlap between their lists feeds a missed-count estimate |
| Know how much is still unseen | Coverage estimate over the aspect observations | Complement of coverage = chance the next round finds something new |
| Know how many aspects nobody found | Capture-recapture over pairwise overlap | Count with an interval, not an impression |
| Stop searching at the right moment | Threshold derived from a risk the user declares | No shipped default — a default here is the guesswork being removed |

### 1.2 Separate two failures that look identical

| Must enable | How it is realized | How it is measured |
|-------------|--------------------|--------------------|
| Tell under-searching apart from ambiguity | Independent readers answer each unknown from the request alone | Chance-corrected agreement across readers |
| Spend the user's attention only where needed | Converging unknowns are inferred and recorded with their verbatim anchor | Anchor present, or the inference is void |
| Ask only real forks | Diverging unknowns become questions, nothing else does | Question count equals divergence count |
| Never guess a silent request | `unresolvable` is a legal answer | An invented answer where the text is silent = fail |

### 1.3 Be guided by operations, not by wording

| Must enable | How it is realized | How it is measured |
|-------------|--------------------|--------------------|
| Same evidence, same decision, forever | The model observes; an operator decides | Two runs on identical evidence return identical decisions |
| Stable grouping of aspects | Distance threshold over vectorised statements | Reproducible clusters; the model never adjudicates a merge |
| A path that is computed, not narrated | Dependency graph over aspects and tasks | Topological order · critical path · unlock centrality |
| Choose the most informative question | Expected reduction of uncertainty over interpretations | The chosen question maximises expected information gain |
| Never let the model declare completion | Completion is an operator output only | A completion asserted in prose = fail |

### 1.4 Detect promotion of invented content to source of truth

| Must enable | How it is realized | How it is measured |
|-------------|--------------------|--------------------|
| Notice the moment a generated statement starts being cited as fact | Passive watch over what later phases read as given | Every consumed statement resolves to a non-generated origin, or is flagged |
| Separate observed from generated | Origin recorded at creation: user entry · command output · file read · external source · generated | Statement without an origin tag = flagged |
| Block generated content from grounding a decision | A gate refuses any decision whose support chain reaches a generated statement | Support chain terminates on a non-generated origin, or the decision is void |
| Keep the flag visible, not silently resolved | Flagged statements accumulate and are reported each run | Flag count reported; suppression without resolution = fail |
| Apply the rule to the plugin's own output | The plugin's own fiches and docs are subject to the same watch | Self-exemption anywhere = fail |

### 1.5 Produce docs that cannot drift

| Must enable | How it is realized | How it is measured |
|-------------|--------------------|--------------------|
| Docs that describe what exists | Generated from the source index and declared interfaces | Every documented element resolves to a real element |
| Detect a doc that has started lying | Comparison of documented surface against actual surface | Documented-but-absent count · present-but-undocumented count |
| No narrated capability | A capability appears only if it resolves to something that exists | Capability claim without a resolvable target = fail |
| Status stays honest | Written state distinguishes exists · partial · absent | A component claimed working with no run behind it = fail |

### 1.6 Validate every facet to the millimetre

| Must enable | How it is realized | How it is measured |
|-------------|--------------------|--------------------|
| Each facet refusable on its own | One falsifiable criterion per facet: origin · gesture · expected · failure | A criterion that cannot fall yes or no = fail |
| Acceptance with a declared risk | Sampling plan sized from the declared risk | Sample size and acceptance number derived, not chosen |
| Know what remains wrong after acceptance | Residual bound reported with every acceptance | Acceptance without a residual bound = fail |
| No hedged wording anywhere | Best effort · generally · in most cases are rejected | One occurrence = fail |

### 1.7 Improve, not just check

| Must enable | How it is realized | How it is measured |
|-------------|--------------------|--------------------|
| A refusal teaches something | Refusal carries its reason; the reason re-enters discovery | Refusal without a reason cannot be recorded |
| The result exceeds the request | Comparison against the same request handled without the plugin | Score delta over repeated runs, with an interval |
| Know when improvement has stalled | Delta across iterations tracked | Iteration continues while the delta clears its threshold |

---

## 2 — WHAT THE PLUGIN MUST NEVER DO

| Never | Detected by |
|-------|-------------|
| Build before the discovery gate opens | Gate state checked at phase entry |
| Ask the user something independent readers already agree on | Question count equals divergence count |
| Write a fiche line that traces to no user entry | Empty origin rejected |
| Treat a generated statement as ground | Support chain reaching a generated origin voids the decision |
| Declare completion in prose | Completion is an operator output only |
| Ship a default threshold | Thresholds derive from a declared risk |
| Read silence as acceptance | Pending is a distinct state |
| Exempt itself from its own rules | Self-exemption is a failure condition |

---

## 3 — TODO

| # | Item | Done when | Blocked by |
|---|------|-----------|------------|
| 1 | Equation set fixed: coverage · missed-count · agreement · sampling · information gain | Each carries its symbols, assumptions, and a non-generated source | — |
| 2 | Assumption sheet per equation | Each assumption carries the bias direction when violated | 1 |
| 3 | Threshold derivation from declared risk | Declared risk in, sample sizes and cut-offs out | 1 |
| 4 | Origin tagging across all statements | Every statement carries a resolvable origin | — |
| 5 | Support-chain gate | A decision resting on a generated origin is void | 4 |
| 6 | Passive promotion watch | Flag raised when a generated statement is consumed as given | 4, 5 |
| 7 | Extraction round, k blind extractors | Overlap computed; instances provably unaware of each other | — |
| 8 | Stable aspect grouping | Identical evidence returns identical groups across runs | 7 |
| 9 | Missed-count over the grouping | Count with interval reported each round | 8, 1 |
| 10 | Unknown adjudication, k blind readers | Agreement computed; converged answers carry anchors | 7 |
| 11 | Question selection by information gain | Chosen question maximises expected uncertainty reduction | 10, 1 |
| 12 | Discovery gate wired to 9 and 10 | Build phase unreachable while the gate holds | 9, 10, 3 |
| 13 | Facet criteria, falsifiable | Every facet criterion falls yes or no | 12 |
| 14 | Sampling plan per facet | Sample size derived from declared risk | 13, 3 |
| 15 | Residual bound on every acceptance | No acceptance without its bound | 14 |
| 16 | Dependency graph over aspects and tasks | Order · critical path · unlock centrality computed | 8 |
| 17 | Doc generation from the source index | Every documented element resolves to a real element | 4 |
| 18 | Doc drift check | Documented-but-absent and present-but-undocumented counted | 17 |
| 19 | Eval suite with the no-plugin arm | Score delta reported over repeated runs | 12, 13 |
| 20 | Refusal reason re-entering discovery | A refusal changes the next round's input | 12 |
| 21 | Self-application | The plugin runs against its own fiche and docs | 6, 18, 19 |
| 22 | User test on a separate agent | Delta holds when exercised outside this session | 19, 21 |

---

## 4 — ORDER

```
equations -> assumptions -> thresholds
origins -> support chain -> promotion watch
extraction -> grouping -> missed count
adjudication -> information gain -> questions
gate
facets -> sampling -> residual
graph -> path
docs from index -> drift check
eval with no-plugin arm
self-application
user test
```

---

## 5 — VALIDATION OF THIS FICHE

| State | Meaning |
|-------|---------|
| accepted | items enter the order above |
| refused | reason required; reason re-enters discovery |
| pending | nothing starts |

This fiche is AI-written and is therefore not a source of truth. It holds until the user rules on it, line by line.
