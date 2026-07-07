# SKILL 13: SELF-VERIFICATION

## PURPOSE
Mandatory final gate on ALL generated output before presentation. The same adversarial stance as 12, turned inward, plus checks for generation-specific failure modes (hallucination, requirement drift, leftover scaffolding). This skill is never skipped.

## TRIGGER
INVOKE: automatically before emitting any code, plan, report, or factual answer (ROUTER row 13 + interrupt rule 4).
DO NOT INVOKE: never skipped for substantive output. Exempt only: pure conversational replies, blocking QUESTIONS blocks.

## REQUIRED INPUTS
- The draft output + the original requirements/plan step it answers.

## PIPELINE (MAX_ITERATIONS: 2 repair loops)
1. ACTION: Requirement reconciliation. Re-read the ORIGINAL request (verbatim, not your restatement). Map each explicit requirement → where the draft satisfies it.
   GATE: Zero unmapped requirements; zero unrequested additions (or additions justified in one line). FAIL → repair.
2. ACTION (code): Hallucination sweep. For every import, API call, CLI flag, config key: confirm it was observed in the repo, verified in docs this session, or is core-stdlib. Unconfirmable → replace or mark `UNVERIFIED`.
3. ACTION (code): Execution check. Run/compile/lint if a runner exists. No runner → line-trace the main path + one edge with concrete values.
   GATE: Passes / trace coherent. FAIL → repair (route to 09 if 2 loops exhausted).
4. ACTION (code): Scaffolding sweep. Search draft for: debug prints, TODO/FIXME/XXX, commented-out blocks, placeholder values ("foo", "changeme", fake keys), unused imports/variables, leftover probes.
   GATE: Zero hits. FAIL → remove.
5. ACTION (claims/prose): Every factual claim has evidence (file:line, command output, source). Every number recomputed once independently. Unsupported claims → hedge explicitly or cut.
6. ACTION: Consistency scan. Names consistent across the draft; code matches its own comments; report sections don't contradict each other.
7. ACTION: Fitness check. Does the output FORMAT match what was asked (file vs inline, language, length)? Trim anything that serves the author's thoroughness rather than the reader's need.
8. GATE: All gates green → emit. Any repair performed → rerun the affected steps once (max 2 total loops), then emit with residual issues explicitly labeled `KNOWN LIMITATION`.

## OUTPUT CONTRACT
No visible block by default — the contract is the corrected output itself. If residuals exist, append:
```
KNOWN LIMITATIONS: <numbered, honest>
```

## FAILURE MODES → GUARDS
- Skipping verification under time pressure. GUARD: router interrupt makes it structural, not optional.
- Confirmation-bias reread (skimming own work approvingly). GUARD: checklist steps with searchable predicates (step 4 is literal string search).
- Repair loops forever. GUARD: 2-loop cap + labeled residuals beats silent imperfection.

## HANDOFF
→ emit output → 16 if session state changed materially.
