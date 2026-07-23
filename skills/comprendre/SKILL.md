---
description: Understand a vague request before building anything. Runs independent extractors, counts what they found and what they missed, and separates "we have not searched enough" from "the request is genuinely ambiguous" — the first calls for another round, the second calls for one question to the user. Use whenever a request states a goal rather than a specification, whenever the words are broad ("make it good", "handle X"), and before writing any implementation.
---

# comprendre

`$ARGUMENTS` = the request, however vague.

No file is written and no design is proposed in this skill. Its only output is a measured state of understanding, and a decision about what to do next.

## Why a gate rather than a habit

An agent asked to "clarify first" stops clarifying when it feels it has enough. Feeling is not a quantity: two agents given the same request stop at different points, and neither can say what it still does not know. The whole failure mode this skill exists for is an agent that builds confidently on an aspect nobody ever surfaced.

So the exit condition is a number, and the number is computed, not sensed.

## Two different failures, two different remedies

These get confused constantly, and confusing them wastes either the user's time or the build:

| State | What it means | Remedy | Wrong remedy |
|-------|---------------|--------|--------------|
| The space is under-explored | Aspects exist that no extractor has surfaced yet | Another extraction round | Asking the user — they cannot name what nobody has framed |
| The request is ambiguous | Independent readers resolve the same unknown differently | One question to the user | More searching — rereading the same silent text never fills the silence |

Searching cannot fix ambiguity. Asking cannot fix insufficient search. This skill measures which one is in front of it.

## Round

**1. Extract, independently.** Run `extracteur` k times in parallel over the request plus every answer received so far. The instances must not see each other's output — the overlap between their lists is the statistic, and an instance that anticipates the others destroys it.

**2. Match.** Pair aspects that are the same aspect stated differently. This step is the weakest link in the chain: over-matching hides aspects that only one instance found and inflates the apparent coverage. Two aspects merge only when one is false exactly when the other is false.

**3. Count.**
- `n` — total aspect observations across instances
- `f1` — aspects surfaced by exactly one instance
- `m` — overlap between a pair of instances
- `D` — distinct aspects after matching

**4. Measure what was missed.** Coverage estimates the share of the aspect space already seen; its complement estimates the chance the next extractor still finds something new. A capture-recapture estimate over the pairwise overlap gives the count of aspects **no instance found**. Formulas, symbols and assumptions: `math/`.

**5. Adjudicate the unknowns.** For each `unknown`, run `adjudicateur` k times independently over a fixed option set. Agreement corrected for chance separates the two states above:
- instances converge → the request already implies the answer; record it with its anchor, spend nothing of the user's attention
- instances diverge → a real fork; this unknown, and only this one, becomes a question

**6. Decide.**
- estimated chance the next round finds something new is above the declared threshold → another round
- unknowns diverged → ask those questions, then start a round with the answers folded in
- neither → understanding is closed; hand off to `cadrer`

## Thresholds

The thresholds are not shipped with defaults, because a default here is the same bricolage this skill replaces. They are derived from one declaration by the user:

> what share of aspects am I willing to have missed, and how sure do I want to be of that?

Sample sizes, round counts and cut-offs follow from that declaration. A user who will not state it gets asked once and gets told what the consequence is, in the same units.

## What this skill reports, always

| Reported | Never replaced by |
|----------|-------------------|
| Aspects found, by tag | "I have a good understanding" |
| Estimated aspects nobody found, with interval | "I think that covers it" |
| Chance the next round finds something new | "that seems saturated" |
| Unknowns inferred, each with its verbatim anchor | "obviously they meant" |
| Unknowns that diverged, as questions | silently picking one reading |

A run where a number could not be computed says so and names which one. An uncomputed number is reported as uncomputed, never as a reassuring sentence.
