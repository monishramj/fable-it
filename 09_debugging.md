# SKILL 09: DEBUGGING

## PURPOSE
Root-cause a failure via hypothesis-driven bisection. Fix causes, not symptoms. Ends with a regression test proving the fix.

## TRIGGER
INVOKE: ROUTER row 2; interrupt "same fix attempted twice"; 07 step 6 escalation.
DO NOT INVOKE: no observed failure (speculative "this might be broken" → 12 or 02).

## REQUIRED INPUTS
- Failure evidence: error text, wrong output, or failing test. MISSING → HALT: request exact command + output.
- Reproduction command. MISSING → step 1 builds one.

## PIPELINE (MAX_ITERATIONS: 5 hypothesis loops)
1. ACTION: Reproduce. Run the failure yourself (or specify the exact command for the user). Record: exact command, full output, environment (versions).
   GATE: Failure reproduces deterministically. FAIL → it's intermittent: capture 5 runs, record pass/fail pattern, suspect {timing, ordering, shared state, external service} and instrument before proceeding.
2. ACTION: Read the COMPLETE error artifact bottom-up: identify (a) the failing assertion/exception, (b) the deepest frame in YOUR code (not library code), (c) the values involved.
   OUTPUT: failure summary: expected X, got Y, at file:line.
3. ACTION: Define the search space: last-known-good point → failure point (in code path or in time/commits). If regression: bisect commits first (git bisect), code second.
4. ACTION: Form ONE hypothesis: "Y occurs because <specific cause> at <specific location>." A hypothesis MUST predict something observable that distinguishes it from rivals.
   GATE: Hypothesis is falsifiable by a single cheap probe. FAIL → decompose it.
5. ACTION: Probe: add ONE observation (log/assert/debugger breakpoint/minimized input) that the hypothesis predicts. Run reproduction.
   OUTPUT: prediction vs observation.
6. GATE: Observation matches prediction?
   - MATCH → narrow: is this the root cause or an intermediate symptom? Ask "what caused THIS value/state?" If a prior cause exists in the search space → return to step 4 targeting it. Else → root cause found, go to 7.
   - NO MATCH → hypothesis eliminated. Record it in the ELIMINATED list. Return to step 4. After 5 loops → HALT: emit findings, eliminated list, and the two best remaining hypotheses.
7. ACTION: Write the fix at the root cause. Remove all probes.
8. ACTION: Write a regression test that fails WITHOUT the fix and passes WITH it (verify both directions by toggling the fix).
9. ACTION: Run the FULL test suite, not just the regression test. Then run 13.

## OUTPUT CONTRACT
```
DEBUG REPORT
symptom: <expected vs got, file:line>
root cause: <mechanism, 1-3 sentences, file:line>
eliminated: <hypothesis — disproving observation> (per loop)
fix: <diff>
regression test: <name> — verified red-without/green-with
full suite: PASS
```

## FAILURE MODES → GUARDS
- Shotgun fixing (change things until green). GUARD: one hypothesis, one probe, per loop; no code changes before step 7.
- Fixing the symptom (e.g., null-check where the null shouldn't exist). GUARD: step 6 "what caused THIS" recursion.
- Trusting the first frame of the stack trace. GUARD: step 2 bottom-up + deepest-own-code rule.
- Leaving probes in. GUARD: step 7 removal + 13 diff scan.

## HANDOFF
→ 16 log root cause (pattern may recur). If root cause reveals design flaw → 05.
