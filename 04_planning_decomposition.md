# SKILL 04: PLANNING / DECOMPOSITION

## PURPOSE
Convert a REQUIREMENTS BLOCK into an ordered sequence of atomic, independently-verifiable steps with cheap failure checkpoints.

## TRIGGER
INVOKE: ROUTER row 7 (task spans >2 files or >1 concern); re-planning interrupt.
DO NOT INVOKE: single-concern task ≤2 files (go straight to 07/08).

## REQUIRED INPUTS
- REQUIREMENTS BLOCK. MISSING → run 03.
- ORIENTATION BLOCK if repo work. MISSING → run 01.

## PIPELINE (MAX_ITERATIONS: 2 refinement passes)
1. ACTION: List every deliverable component implied by requirements (files to create, files to modify, migrations, config, tests, docs).
   OUTPUT: component inventory.
2. ACTION: For each component, define one step with fields: ID, ACTION (one verb, one object), FILES touched, VERIFY (a command or observable check runnable immediately after), DEPENDS_ON (step IDs).
   GATE: Every step's VERIFY is executable without completing later steps. FAIL → split or reorder the step.
3. ACTION: Topologically sort by DEPENDS_ON. Order ties by: (a) riskiest/most-unknown first, (b) enables-testing-earlier first.
   OUTPUT: ordered plan.
   GATE: No dependency cycles. FAIL → merge the cyclic steps into one.
4. ACTION: Size check: any step touching >3 files or >~80 changed lines → split it.
5. ACTION: Insert CHECKPOINT rows after each risky step: "run <test command>; if fail, roll back step N only."
6. ACTION: Mark plan risks: steps with external dependencies, irreversible actions (flag `IRREVERSIBLE`), or unverified assumptions.
7. SELF-CHECK: Executing steps in order with all VERIFYs passing ⇒ every success criterion in REQUIREMENTS BLOCK is met. Map each criterion → step ID(s). Unmapped criterion → add a step.

## OUTPUT CONTRACT
```
PLAN
goal: <from requirements>
| ID | action | files | verify | depends |
|----|--------|-------|--------|---------|
checkpoints: ...
risks: ...
criteria coverage: <criterion → step IDs>
```

## FAILURE MODES → GUARDS
- Steps that are labels, not actions ("handle auth"). GUARD: one-verb-one-object rule + mandatory VERIFY.
- Big-bang plans verifiable only at the end. GUARD: step-local VERIFY requirement.
- Plan drift during execution. GUARD: any deviation requires an explicit plan AMENDMENT entry, logged via 16.

## HANDOFF
→ 07/08 per step type. Maintain `PLAN_PTR` in router state. After final step → 13, then 16.
