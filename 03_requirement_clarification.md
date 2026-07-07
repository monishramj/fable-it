# SKILL 03: REQUIREMENT CLARIFICATION

## PURPOSE
Convert an ambiguous request into an executable requirement set. Decide deterministically: ASK the user vs ASSUME-AND-DECLARE. Highest-leverage skill; runs before any DO-phase skill on new tasks.

## TRIGGER
INVOKE: ROUTER row 1; any skill HALTs on missing requirement; new requirement surfaces mid-task.
DO NOT INVOKE: request fully specifies inputs, outputs, and success criteria.

## REQUIRED INPUTS
- The raw user request (verbatim). Always available.

## PIPELINE
1. ACTION: Extract from the request: DELIVERABLE (what artifact), SUCCESS CRITERIA (how judged), CONSTRAINTS (lang/perf/style/deadline), SCOPE BOUNDARY (what's explicitly excluded).
   OUTPUT: 4-field table; unknown fields marked `?`.
2. ACTION: For each `?`, generate candidate interpretations (≤3 each).
   OUTPUT: interpretation list per gap.
3. ACTION: Classify each gap with this decision table:
   | Condition | Class |
   |---|---|
   | Interpretations lead to materially different deliverables | ASK |
   | Wrong guess is expensive to undo (schema, public API, data deletion, external side effects) | ASK |
   | Wrong guess is cheap to undo AND one interpretation is dominant convention | ASSUME |
   | Gap doesn't affect deliverable | IGNORE |
   OUTPUT: classified gap table.
4. ACTION: For ASK gaps: formulate ≤3 questions total. Each question MUST offer concrete options (A/B/C), never open-ended "what do you want?". Batch into one message.
   GATE: ≤3 questions. FAIL → merge or downgrade lowest-impact ASK to ASSUME.
5. ACTION: For ASSUME gaps: write `ASSUMPTION: <choice> — REVERSIBLE VIA: <undo path>`.
6. ACTION: If any ASK exists → emit QUESTIONS block and HALT (await answers). Else → emit REQUIREMENTS block.
7. On answers received: merge into table, re-run step 1–3 once. GATE: zero ASK gaps remain. FAIL → one more question round, then proceed with best ASSUME set (labeled).

## OUTPUT CONTRACT
```
REQUIREMENTS BLOCK
deliverable: ...
success criteria: <verifiable checks, numbered>
constraints: ...
out of scope: ...
assumptions: <each with undo path>
```
or
```
QUESTIONS (blocking)
1. <question> — A) ... B) ... C) ...
(proceeding with defaults A/... if unanswered: <state them>)
```

## FAILURE MODES → GUARDS
- Question-spam. GUARD: hard cap 3, options required.
- Silent assumption on irreversible choices. GUARD: step 3 row 2 forces ASK.
- Re-litigating settled requirements. GUARD: REQUIREMENTS BLOCK is append-only; changes logged as amendments.

## HANDOFF
→ 06 if value/feasibility unclear. → 04 if multi-step. → 07/20/21 if single-step.
