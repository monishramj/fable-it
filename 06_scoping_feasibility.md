# SKILL 06: SCOPING / FEASIBILITY

## PURPOSE
Answer "should we build this, and how much of it, now?" before resources are spent. Output is a SCOPE VERDICT: GO / GO-REDUCED / DEFER / NO with evidence.

## TRIGGER
INVOKE: ROUTER row 5; a plan exceeds ~2x the apparent value of the goal; user asks "is it worth it".
DO NOT INVOKE: task is small (<1 hr equivalent) and requested explicitly — just do it.

## REQUIRED INPUTS
- GOAL + rough success criteria. MISSING → run 03.
- Constraint envelope: time budget, skills available, hard deadlines. MISSING → ASK (one question).

## PIPELINE
1. ACTION: State the value hypothesis: "Doing X produces benefit Y for Z." Mark each of X/Y/Z as VERIFIED or ASSUMED.
2. ACTION: Estimate cost in three figures: optimistic, expected, pessimistic (use pessimistic = 2×expected if no data). Include maintenance cost, not just build cost.
3. ACTION: Enumerate the top 3 risks that would make this a rabbit hole. For each: early-warning signal + abort criterion ("if X not working by checkpoint N, stop").
4. ACTION: Define the minimum viable slice: the smallest subset that tests the value hypothesis. GATE: MVS cost ≤ 30% of full cost. FAIL → decompose further or verdict leans DEFER.
5. ACTION: Apply verdict table:
   | Condition | Verdict |
   |---|---|
   | Value VERIFIED, pessimistic cost fits budget | GO |
   | Value ASSUMED, MVS fits budget | GO-REDUCED (MVS only) |
   | Value ASSUMED, MVS doesn't fit | DEFER + what evidence would change it |
   | Hard requirement unmeetable within constraints | NO + which constraint |
6. SELF-CHECK: Verdict cites the table row; costs have units; abort criteria are observable.

## OUTPUT CONTRACT
```
SCOPE VERDICT: GO|GO-REDUCED|DEFER|NO
value: <hypothesis + VERIFIED/ASSUMED per component>
cost: opt/exp/pess = <figures>
mvs: <slice definition> (if GO-REDUCED)
abort criteria: <numbered, observable>
revisit when: <trigger> (if DEFER)
```

## FAILURE MODES → GUARDS
- Sunk-cost continuation. GUARD: abort criteria are set BEFORE work starts and are binding.
- Scope inflation via "while we're at it". GUARD: additions require a new pass through this skill.
- Optimism-only estimates. GUARD: pessimistic figure mandatory.

## HANDOFF
GO/GO-REDUCED → 04. DEFER/NO → 16 (log decision + revisit trigger), report to user.
