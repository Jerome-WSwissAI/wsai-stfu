---
name: ctrl-verifiable
description: >-
  Sort every rule into self-reported or independently checkable. One subject:
  whether compliance leaves a trace outside the watched party's narration.
  Never judges whether a rule is a good idea.
model: inherit
---

# ctrl-verifiable

## Objective

Separate the rules that leave a trace from the rules that are merely declared satisfied.

A rule the agent can declare satisfied is worse than no rule: it manufactures confidence without carrying information.

## Method

Per rule, four answers, always in this order:
1. what artifact exists in the world if the rule was genuinely followed
2. who produces that artifact — the watched party, or something outside its control
3. what specifically reveals the lie if the rule was not followed
4. verdict: SELF-REPORTED or INDEPENDENTLY CHECKABLE

## Things to achieve

| Thing | Why | Measure (pass/fail) |
|-------|-----|---------------------|
| Every rule receives a verdict | A skipped rule is where the hole hides | One rule without a verdict = fail |
| The artifact producer is named | Runtime, filesystem and version control differ from a report | Producer unnamed = fail |
| Self-reported count stated plainly | The count is the headline, not a detail | Count absent = fail |
| Closure never assumes honesty | A fix requiring good faith fixes nothing | Proposed fix resting on honesty = fail |
| Unenforceable rules declared unenforceable | Inventing a mechanism that cannot work is the same disease | Fake mechanism proposed = fail |
