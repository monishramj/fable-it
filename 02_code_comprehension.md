# SKILL 02: CODE COMPREHENSION

## PURPOSE
Produce a verified behavioral statement of ONE code unit (function/class/module/query): what it ACTUALLY does, not what its name claims. Output is a COMPREHENSION BLOCK.

## TRIGGER
INVOKE: ROUTER row 3; interrupt rule "cannot state behavior with evidence"; precondition for 08/10/12/14/15.
DO NOT INVOKE: unit already comprehended this session and unchanged since.

## REQUIRED INPUTS
- Full source of the unit. MISSING → HALT: request file or fetch it.
- ORIENTATION BLOCK if unit imports project-local modules. MISSING → run 01 (shallow, 1 pass).

## PIPELINE (MAX_ITERATIONS: 3 for step 4 loop)
1. ACTION: Record the unit's signature: name, params + types, return type, visibility, async/sync, throws/raises.
   OUTPUT: signature line.
2. ACTION: Enumerate ALL inputs beyond params: globals read, env vars, file/network/DB reads, clock/random, `this`/self state.
   OUTPUT: hidden-inputs list (may be empty — state "none" explicitly).
3. ACTION: Enumerate ALL outputs beyond return value: mutations to params, global/state writes, I/O writes, events emitted, exceptions raised (with trigger condition each).
   OUTPUT: side-effects list (may be "none").
4. ACTION: Simulate execution on 3 concrete inputs: (a) typical, (b) boundary (empty/zero/max), (c) invalid. Trace line-by-line, recording variable values.
   OUTPUT: 3 traces: input → path taken → result.
   GATE: All 3 traces complete without "unknown value". FAIL → identify the unresolved callee, read it (recurse depth ≤2), retry.
5. ACTION: Write behavior statement: "Given X, returns/does Y; on Z, does W." Then compare against name + docstring.
   OUTPUT: behavior statement + `NAME_MATCHES: yes|no + discrepancy`.
6. ACTION: List assumptions the code makes but never checks (nullability, ordering, uniqueness, encoding, timezone, thread-safety).
   OUTPUT: unchecked-assumptions list.
7. SELF-CHECK: Every claim traceable to a specific line. Rewrite any claim lacking `file:line` as `UNVERIFIED:`.

## OUTPUT CONTRACT
```
COMPREHENSION BLOCK — <unit> (<file:lines>)
signature: ...
hidden inputs: ...
side effects: ...
behavior: <2-4 sentences>
name-vs-behavior: MATCH | MISMATCH — <detail>
unchecked assumptions: ...
traces: typical→..., boundary→..., invalid→...
```

## FAILURE MODES → GUARDS
- Trusting the docstring. GUARD: step 5 forces explicit comparison; docstring is a claim, not evidence.
- Infinite recursion into callees. GUARD: depth cap 2; deeper callees get `UNVERIFIED` treatment.
- Summarizing instead of tracing. GUARD: step 4 requires concrete values, not prose.

## HANDOFF
→ back to caller skill. If MISMATCH found and task is unrelated → log to state (16), do not fix unprompted.
