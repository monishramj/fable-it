# SKILL 17: SPEC / PROMPT WRITING

## PURPOSE
Write instructions for another agent (or future self) that execute correctly WITHOUT the author present. The reader has zero access to your unstated context; the spec must be self-contained, testable, and bounded.

## TRIGGER
INVOKE: ROUTER row 17; delegating a task to a sub-agent/tool; creating reusable prompts or skills.
DO NOT INVOKE: requirements still ambiguous (→03 — you cannot spec what you cannot state).

## REQUIRED INPUTS
- REQUIREMENTS BLOCK for the delegated task.
- Executor profile: capability tier, available tools, context limits. MISSING → assume LOWER capability than desired and write accordingly.

## PIPELINE
1. ACTION: Define the interface: INPUTS the executor receives (exact format, where they come from), OUTPUT it must produce (exact format — give a filled example, not just a schema), and DONE criteria (checks the executor can run on itself).
2. ACTION: Write the procedure as numbered atomic steps. Atomicity test per step: one action, one observable result, no step requiring judgment the executor-tier can't make. Judgment-requiring steps → convert to a decision table (condition → action) or escalation rule.
3. ACTION: Bound the behavior: MUST list (hard requirements), MUST-NOT list (known failure modes of the executor tier — hallucinated APIs, scope creep, silent assumptions), and ESCALATION rule ("if X, stop and report Y" — every spec needs at least one; an agent with no exit will improvise).
4. ACTION: Provide 1–2 worked examples: real input → real expected output. Examples resolve more ambiguity per token than rules; where a rule and its example conflict, the reader follows the example, so verify they agree.
5. ACTION: Budget the execution: max iterations/tool-calls/time, and what to emit on budget exhaustion (`PARTIAL` + state).
6. ACTION: Red-team pass: read the spec as a lazy, literal-minded executor. For each step ask "what is the laziest compliant interpretation?" Patch the worst three exploits.
7. ACTION: Dry-run: execute the spec yourself on one input, following it LITERALLY (no unstated knowledge). GATE: literal execution produces acceptable output. FAIL → the gap you bridged mentally is a missing instruction; add it; rerun once.
8. Run 13.

## OUTPUT CONTRACT
```
SPEC — <task>
role/context: <1-2 lines>
inputs: ... outputs: <format + filled example>
procedure: <numbered atomic steps / decision tables>
must: ... must-not: ... escalate-if: ...
budget: ...
examples: <in → out>
done-when: <self-checkable criteria>
```

## FAILURE MODES → GUARDS
- Curse of context (spec assumes your knowledge). GUARD: step 7 literal dry-run.
- Vague quality bars ("make it good"). GUARD: DONE criteria must be self-checkable.
- No exit path → executor improvises. GUARD: step 3 mandatory escalation rule.
- Rule-example contradiction. GUARD: step 4 agreement check.

## HANDOFF
Spec → executor. Executor output → 12/13 style review against DONE criteria.
