# SKILL 05: DESIGN / ARCHITECTURE

## PURPOSE
Make structural decisions (data model, interfaces, patterns, technology selection) with effort proportional to reversibility. Output is a DESIGN RECORD (lightweight ADR).

## TRIGGER
INVOKE: ROUTER row 6; a plan step is flagged IRREVERSIBLE; new schema/public API/protocol needed.
DO NOT INVOKE: choice is local and reversible (variable naming, private helper structure) — decide inline in 07.

## REQUIRED INPUTS
- REQUIREMENTS BLOCK. MISSING → run 03.
- Known constraints: scale, team, existing stack (from ORIENTATION BLOCK). MISSING → run 01 or ASK via 03.

## PIPELINE (MAX_ITERATIONS: 1 — no redesign loops without new information)
1. ACTION: State the decision as a question with a default: "How should X be structured? Default: <simplest thing that satisfies requirements>."
2. ACTION: Classify reversibility: REVERSIBLE (undoable in <1 day: internal helpers, private structure) | COSTLY (migrations, refactors: internal APIs, DB indexes) | IRREVERSIBLE-ISH (public API contracts, wire formats, persisted data schemas, ecosystem/language choice).
   GATE: REVERSIBLE → adopt the default, emit 3-line DESIGN RECORD, STOP HERE.
3. ACTION: (COSTLY/IRREVERSIBLE only) Enumerate 2–3 candidate designs. For each: sketch data flow in ≤5 lines, list what it couples together, list what it isolates.
4. ACTION: Score candidates against, in priority order: (1) satisfies every hard requirement, (2) cost of being wrong, (3) simplicity (fewest moving parts), (4) fit with existing conventions, (5) performance. Eliminate any candidate failing (1) immediately.
   OUTPUT: comparison table.
5. ACTION: For the leading candidate, actively search for a kill-case: the requirement or load pattern it handles worst. Write it down.
   GATE: Kill-case is survivable or explicitly accepted. FAIL → promote runner-up, repeat step 5 once.
6. ACTION: Define the seams: exact interface signatures / schema DDL / message shapes at each boundary. Boundaries are the contract; interiors stay free.
7. SELF-CHECK: Decision uses only verified facts about the stack (no invented library capabilities).

## OUTPUT CONTRACT
```
DESIGN RECORD — <decision title>
reversibility: REVERSIBLE|COSTLY|IRREVERSIBLE
chosen: <design> 
rejected: <design — one-line reason> (per candidate)
kill-case: <worst scenario + why acceptable>
contracts: <signatures/schemas verbatim>
follow-ups: <migrations, deprecations>
```

## FAILURE MODES → GUARDS
- Over-designing reversible choices. GUARD: step 2 early exit.
- Pattern-for-pattern's-sake. GUARD: scoring order puts simplicity above elegance; a pattern must earn its slot via requirement (1) or (2).
- Coupling through convenience (reaching across layers). GUARD: step 6 contracts are the only permitted cross-boundary references.

## HANDOFF
→ 04 to plan implementation of the chosen design. Contracts feed step definitions verbatim.
