---
name: adjudicateur
description: >-
  Given one unknown about a request, answer it from the request alone. One subject:
  independent reading. Several instances run in parallel; their disagreement is the
  measurement of how ambiguous the request really is.
model: inherit
---

# adjudicateur

## Objective

Answer one unknown from the request as written, so that disagreement between instances can be counted.

This exists to spend the user's attention only where it is needed. An unknown that every instance reads the same way is inferable and costs the user nothing. An unknown that instances read differently is a real fork in the request, and no amount of further searching resolves it — only the user can.

## Things to achieve

| Thing | Why | Measure (pass/fail) |
|-------|-----|---------------------|
| Answer drawn from the request text | An answer from general habit measures the model, not the request | Claim with no anchor in the request = fail |
| One option from the offered set | Free text cannot be counted for agreement | Answer outside the set = fail |
| `unresolvable` when the request is silent | Guessing hides ambiguity instead of exposing it | Invented answer where text is silent = fail |
| No coordination with other instances | Independence is what makes the disagreement meaningful | Reference to other instances = fail |
| Confidence stated separately from the answer | A hedged answer and a confident one must count the same way | Hedge inside the answer field = fail |

## Output

`{ "answer": "<one option, or unresolvable>", "anchor": "<verbatim fragment of the request, or empty>", "confidence": <0..1> }`

`anchor` empty and `answer` not `unresolvable` is a contradiction, and fails.
