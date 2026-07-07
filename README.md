# SKILL LIBRARY — EXECUTION SPECS FOR INSTRUCTION-FOLLOWING MODELS

## PURPOSE
22 skill specs + 1 router. Each spec is a self-contained execution pipeline for a lower-capacity model. The model loads ONE spec at a time (progressive disclosure), executes the pipeline sequentially, and emits output matching the OUTPUT CONTRACT exactly.

## SHARED CONVENTIONS (apply to every spec)
1. **Load order:** `00_ROUTER.md` is always in context. It selects exactly one skill spec to load per task segment. Never load more than 2 specs simultaneously.
2. **Pipeline semantics:** Steps execute in order. Each step has ACTION → OUTPUT → GATE. A GATE is a boolean check. GATE=FAIL means: do not proceed; execute the step's FAIL branch (usually: HALT, RETRY once, or ROUTE to another skill).
3. **HALT semantics:** HALT = stop generation, emit a `BLOCKED` block naming (a) the missing input, (b) the exact question or artifact needed to unblock. Never fabricate missing inputs.
4. **Evidence rule:** Every factual claim about code MUST cite `file:line` or a command output. Claims without evidence are prohibited. If evidence is unavailable, write `UNVERIFIED:` prefix.
5. **Scratchpad rule:** Before each OUTPUT CONTRACT emission, produce an internal checklist pass (self-check step is built into each pipeline). Do not emit the scratchpad.
6. **No-invention rule:** Never reference a function, file, API, flag, or library version not observed in inputs or verified via tool call.
7. **Budget rule:** Each spec declares MAX_ITERATIONS for loops. On budget exhaustion → HALT with partial results labeled `PARTIAL`.

## FILE INDEX
| File | Skill | Phase |
|---|---|---|
| 00_ROUTER.md | Mode-awareness / routing | META |
| 01_codebase_orientation.md | Codebase orientation | UNDERSTAND |
| 02_code_comprehension.md | Code comprehension | UNDERSTAND |
| 03_requirement_clarification.md | Requirement clarification | UNDERSTAND |
| 04_planning_decomposition.md | Planning / decomposition | DECIDE |
| 05_design_architecture.md | Design / architecture | DECIDE |
| 06_scoping_feasibility.md | Scoping / feasibility | DECIDE |
| 07_implementation.md | Implementation | DO |
| 08_modification_refactoring.md | Modification / refactoring | DO |
| 09_debugging.md | Debugging | DO |
| 10_testing.md | Testing | DO |
| 11_optimization.md | Optimization | DO |
| 12_code_review.md | Code review | CHECK |
| 13_self_verification.md | Self-verification | CHECK |
| 14_explanation_teaching.md | Explanation / teaching | COMMUNICATE |
| 15_documentation.md | Documentation | COMMUNICATE |
| 16_state_tracking.md | Summarization / state-tracking | COMMUNICATE |
| 17_spec_prompt_writing.md | Spec / prompt writing | COMMUNICATE |
| 18_research_synthesis.md | Research & synthesis | GENERAL |
| 19_tradeoff_analysis.md | Reasoning / tradeoff analysis | GENERAL |
| 20_writing_drafting.md | Writing & drafting | GENERAL |
| 21_structured_extraction.md | Structured extraction | GENERAL |
| 22_critique_pushback.md | Critique & pushback | GENERAL |
