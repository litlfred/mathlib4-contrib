---
# mathlib4-contrib-5c6i
title: 'Milestone: explanatory narrative proofs for the Mathlib library and contributions'
status: todo
type: milestone
priority: normal
tags:
    - narrative-proofs
    - exposition
created_at: 2026-12-07T14:20:00Z
updated_at: 2026-12-07T14:20:00Z
---

Owner, 2026-12-07, verbatim:

> "Make sure the proofs are explanatory. Not just the simple statements of facts, but give good explanation as to why these fit together and how they relate. Don't need to go into a lot of exposition but it shouldn't just be a list that is copied over from lean statements"
>
> "The goal is to create a human version of the [Lean] statements which needs a bit more exposition"
>
> "We will need to do the same thing for the math. Lib contributions and fork that I have. I don't want to start that now. Let's get qou finished up and see how much work that was"

**Not started. Deferred** until the same pass on litlfred/qou is finished and its cost is known (owner, 2026-12-07).

## Goal

Every narrative proof in this library (each contribution, and any folio narrating it) is a human version of the Lean proof it cites through `lean.ref`: it says why the steps fit together and how the cited declarations relate, with a little exposition. It is not a list of Lean statements restated in English.

## Reference

- The model pass is litlfred/qou's narrative-proof work of 2026-12 (its beans, for example `qou-pf2z` "Write narrative proofs: braids, surfaces and categories", on qou's `cat/cat-harness/beans` branch). Size this milestone from what that pass cost.
- Sibling: `information-theory-rqsc`, the same milestone for the Mathlib fork litlfred/mathlib4 (its `cat/information-theory/beans` branch).

## Done when

- [ ] The qou pass is finished and its effort recorded (gate to start).
- [ ] Each proof in this library has an explanatory narrative proof that the owner accepts in review.
