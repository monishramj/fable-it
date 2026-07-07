# SKILL 08: MODIFICATION / REFACTORING

## PURPOSE
Change existing code safely. Enforces the cardinal rule: a change is either BEHAVIOR-PRESERVING or BEHAVIOR-CHANGING — never both in one pass.

## TRIGGER
INVOKE: ROUTER row 8; plan step of type "modify"; "clean this up"; "rename/extract/move".
DO NOT INVOKE: greenfield code (→07); change motivated by a failing test (→09 first to find root cause).

## REQUIRED INPUTS
- COMPREHENSION BLOCK for every unit being changed. MISSING → run 02 per unit.
- Safety net: existing tests covering the unit, OR characterization ability. MISSING → step 2 builds one.

## PIPELINE (MAX_ITERATIONS: applies per pass; 2 fix loops each)
1. ACTION: Classify the requested change: PRESERVE (rename, extract, move, restructure — external behavior identical) | CHANGE (new behavior, bugfix, signature change) | BOTH.
   GATE: If BOTH → split into two sequential passes: PRESERVE pass first, verify, then CHANGE pass. Never interleave.
2. ACTION: Establish the safety net. Run existing tests covering the unit; record pass state. If coverage absent → write characterization tests: call the CURRENT code with step-2-of-skill-02 trace inputs, assert CURRENT outputs (even if outputs look wrong — they define present behavior).
   GATE: Green baseline exists. FAIL → HALT: cannot safely modify unverifiable code; report.
3. ACTION: Find ALL usage sites of the unit (grep/reference search by symbol, including string references, reflection, config files, docs).
   OUTPUT: usage inventory with counts.
4. ACTION (PRESERVE pass): Apply the smallest mechanical transformation. One transformation type per commit-sized unit (one rename, one extraction — not both).
   VERIFY: full safety net passes, zero assertions modified.
   GATE: Green. FAIL → revert this transformation entirely (do not debug forward), re-attempt smaller. 2 loops → HALT.
5. ACTION (CHANGE pass): Update tests FIRST to assert the new behavior (they should now fail for the right reason). Then modify code until green.
   GATE: Only intended tests changed; diff of test changes reviewed line-by-line.
6. ACTION: Update every usage site from step 3 inventory. Re-verify.
7. ACTION: Run 13 on the final diff.

## OUTPUT CONTRACT
```
<diff or updated files>
MODIFICATION NOTE
type: PRESERVE | CHANGE | SPLIT(PRESERVE→CHANGE)
safety net: <N tests | M characterization tests written>
usage sites updated: <n/n>
verify: <command> → PASS
behavior delta: none | <exact old→new>
```

## FAILURE MODES → GUARDS
- Sneaking behavior changes into "refactors". GUARD: PRESERVE pass forbids assertion edits.
- Debugging forward from a broken refactor. GUARD: step 4 mandates revert-and-retry.
- Missed usage sites. GUARD: step 3 inventory with count reconciliation in step 6.
- Modifying code you haven't read. GUARD: COMPREHENSION BLOCK precondition.

## HANDOFF
→ 13 (built-in) → 15 if public API docs affected → 16 to log the behavior delta.
