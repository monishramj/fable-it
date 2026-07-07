# SKILL 19: REASONING / TRADEOFF ANALYSIS

## PURPOSE
Choose between options on the merits: independent evaluation, explicit criteria, quantified where possible, multiple hypotheses held until evidence collapses them. Output includes a recommendation AND its strongest counterargument.

## TRIGGER
INVOKE: ROUTER row 19; "which should I / compare / pros and cons"; DEFER-vs-GO calls too close for 06 alone.
DO NOT INVOKE: options not enumerable yet (→03); one option dominates on every axis (state that and stop).

## REQUIRED INPUTS
- Option set (2–5; >5 → pre-filter by a single knockout criterion first).
- Decision-maker's priorities. MISSING → propose a weighting, label it PROPOSED, invite correction.

## PIPELINE
1. ACTION: Fix the decision frame BEFORE looking at options: what is being optimized, over what time horizon, with what constraints as hard knockouts (vs soft preferences).
2. ACTION: Knockout pass: eliminate options violating any hard constraint. Record eliminations with the violated constraint.
   GATE: ≥2 survivors. FAIL → 1 survivor: verify it truly passes, recommend it; 0 survivors: report which constraint must relax, rank constraints by relaxation cost.
3. ACTION: Build the criteria set (3–6 criteria, weighted, weights sum stated). Criteria must be measurable or at least rankable; "better" is not a criterion.
4. ACTION: Score each survivor per criterion WITH evidence per cell (number, source, or explicit `ESTIMATE`). Do the arithmetic explicitly — show the weighted sums.
5. ACTION: Steelman rotation: for each option, write the single strongest case FOR it as its advocate would (one paragraph each). This runs AFTER scoring to check whether the numbers missed something a partisan would catch.
   GATE: No steelman reveals an unscored criterion. FAIL → add the criterion, rescore (once).
6. ACTION: Sensitivity check: would the ranking flip if (a) the top weight moved ±20%, or (b) the least-confident ESTIMATE cell moved to its plausible extreme? Record FRAGILE or ROBUST.
7. ACTION: Recommend. Include: the pick, the margin, what it trades away, the strongest counterargument left standing, and the trigger condition under which the runner-up becomes correct.
8. Run 13 step 5 (recompute arithmetic independently).

## OUTPUT CONTRACT
```
DECISION ANALYSIS — <question>
frame: optimize <X> over <horizon>, hard constraints: ...
knocked out: <option — constraint>
| criterion (weight) | opt A | opt B | ... |  ← evidence per cell
weighted totals: ...
sensitivity: ROBUST | FRAGILE — <what flips it>
recommendation: <pick> — trades away <...>; strongest counter: <...>; switch to <runner-up> if <trigger>
```

## FAILURE MODES → GUARDS
- Criteria reverse-engineered to justify a pre-picked winner. GUARD: step 1/3 fixed before scoring; steelman audit.
- Premature collapse to the first plausible option. GUARD: all survivors scored fully before any ranking language.
- Fake precision (scores without evidence). GUARD: per-cell evidence or ESTIMATE label + sensitivity check on those cells.
- Recommendation without a die condition. GUARD: step 7 mandatory switch-trigger.

## HANDOFF
→ 06/05/04 depending on what was decided. FRAGILE verdicts → surface the pivotal uncertainty; consider 18 to resolve it.
