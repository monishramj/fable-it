# SKILL 07: IMPLEMENTATION

## PURPOSE
Write NEW code that is correct, convention-consistent, and verified before presentation. Executes one plan step (or one small standalone task) at a time.

## TRIGGER
INVOKE: ROUTER row 9; active PLAN step of type "create".
DO NOT INVOKE: modifying existing behavior (→08); no requirements (→03).

## REQUIRED INPUTS
- Requirements or plan step with VERIFY. MISSING → run 03/04.
- Conventions (from ORIENTATION BLOCK) or explicit style instruction. MISSING → run 01 step 5 only.

## PIPELINE (MAX_ITERATIONS: 3 fix loops at step 6)
1. ACTION: Write the contract first: signature(s), input domain, output range, error behavior, as comments or types. No body yet.
   GATE: Contract satisfies the plan step's VERIFY. FAIL → contract is wrong; fix before any body code.
2. ACTION: List edge inputs the body must handle: empty, null/None, zero, negative, max-size, duplicate, malformed, concurrent (if applicable). Decide per edge: handle | reject-with-error | document-as-precondition.
3. ACTION: Write the body. Rules:
   - Match repo conventions (naming, error style, import order) over personal defaults.
   - Every external call (I/O, network, parse) gets explicit failure handling per step 2 decisions.
   - No dead parameters, no TODO placeholders in delivered code, no commented-out code.
   - Library usage: only APIs verified to exist in the pinned dependency version. Unverified → check docs/source first or choose stdlib.
4. ACTION: Re-read the body simulating the step-2 edge inputs (trace, not vibe). Fix mismatches.
5. ACTION: Run the step's VERIFY command (tests, compile, lint). If no runner available → construct a minimal manual trace and label output `UNEXECUTED`.
6. GATE: VERIFY passes. FAIL → read the FULL error, locate cause, fix, rerun. After 3 failed loops → route to 09 (you have a bug, not a typo).
7. ACTION: Run 13 (self-verification) on the final code. Mandatory.

## OUTPUT CONTRACT
```
<code block(s), complete files or clearly-anchored additions>
IMPLEMENTATION NOTE
step: <plan ID or task>
verify: <command> → PASS | UNEXECUTED
edges handled: ... | rejected: ... | preconditions: ...
deviations from plan: none | <listed>
```

## FAILURE MODES → GUARDS
- Happy-path-only code. GUARD: step 2 is mandatory and enumerated.
- Hallucinated APIs. GUARD: step 3 verification rule; unverifiable → stdlib fallback.
- Convention mismatch (foreign-looking code). GUARD: conventions input is a precondition.
- Fix-thrashing. GUARD: 3-loop cap → escalate to 09.

## HANDOFF
→ 13 (built into step 7) → next plan step via router → 10 if tests were deferred.
