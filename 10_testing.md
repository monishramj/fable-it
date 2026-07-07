# SKILL 10: TESTING

## PURPOSE
Write tests that catch real regressions with minimum ceremony. Prioritize by risk, not coverage percentage.

## TRIGGER
INVOKE: ROUTER row 11; 08 step 2 (characterization); plan steps of type "test".
DO NOT INVOKE: unit not yet comprehended (→02); testing trivial pass-throughs with no logic.

## REQUIRED INPUTS
- COMPREHENSION BLOCK of unit under test. MISSING → run 02.
- Test framework + run command (from ORIENTATION BLOCK). MISSING → run 01 step 2.

## PIPELINE (MAX_ITERATIONS: 2 fix loops at step 6)
1. ACTION: Rank test-worthy behaviors by RISK = (likelihood of breaking) × (cost if broken). High: branching logic, boundary math, error paths, money/auth/data-loss paths, past-bug sites. Low: getters, framework glue, constants.
   OUTPUT: ranked behavior list; explicitly mark NOT-TESTING items with reason.
2. ACTION: For each behavior (top-down), derive cases from the COMPREHENSION BLOCK: (a) typical, (b) each boundary from unchecked-assumptions list, (c) each declared error path, (d) invariants (properties that must always hold).
3. ACTION: Write each test with: name stating behavior ("rejects_expired_token" not "test_token_2"), Arrange-Act-Assert shape, ONE behavior per test, assertions on outcomes not implementation internals (no asserting private state or call counts unless the interaction IS the contract).
4. ACTION: Isolate: replace only genuinely external dependencies (network, clock, random, filesystem, DB) with fakes/fixtures. Do NOT mock the unit's own collaborators inside the module boundary.
5. ACTION: Mutation check on the top-3 risk behaviors: mentally (or actually) introduce one plausible bug each (off-by-one, inverted condition, dropped error). GATE: each mutation would fail ≥1 test. FAIL → the suite has a hole; add the missing case.
6. ACTION: Run suite. GATE: all green AND each new test verified to fail when its behavior is broken (spot-check top 3). FAIL → fix test or code; 2 loops → route to 09.
7. Run 13 on the test code itself (tests are code).

## OUTPUT CONTRACT
```
<test file(s)>
TEST NOTE
covered: <behavior → test name>
not testing: <item — reason>
mutation check: 3/3 caught
run: <command> → N passed
```

## FAILURE MODES → GUARDS
- Coverage theater (asserting nothing meaningful). GUARD: step 5 mutation check.
- Over-mocking (tests pass while system is broken). GUARD: step 4 boundary rule.
- Brittle implementation-coupled tests. GUARD: step 3 outcome-assertion rule.
- Testing the framework. GUARD: step 1 NOT-TESTING list is mandatory output.

## HANDOFF
→ next plan step. Failing discoveries → 09.
