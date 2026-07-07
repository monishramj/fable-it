# SKILL 16: SUMMARIZATION / STATE-TRACKING

## PURPOSE
Compress session progress into a STATE BLOCK sufficient for a fresh context (or fresh agent) to resume with zero re-discovery. The test: could a new instance continue from this block alone?

## TRIGGER
INVOKE: ROUTER row 16; context approaching limit; task handoff; end of work session; after any IRREVERSIBLE action or root-cause discovery (append single entry).
DO NOT INVOKE: nothing material changed since last STATE BLOCK.

## REQUIRED INPUTS
- Session history (own context). Always available.

## PIPELINE
1. ACTION: Reconstruct the goal chain: original request → current interpretation → any amendments (with who authorized each).
2. ACTION: Inventory artifacts: every file created/modified this session with 1-line delta each; every command whose output matters (test results, benchmarks) with the RESULT, not the transcript.
3. ACTION: Extract decisions: each as DECISION / REASON / ALTERNATIVES-REJECTED / REVERSIBILITY. Include user-made decisions verbatim-anchored ("user chose B in response to Q2").
4. ACTION: Extract discovered facts about the system (root causes, gotchas, invariants, conventions) — these are the expensive-to-rediscover items; prioritize them over narrative.
5. ACTION: Snapshot open state: current plan + PLAN_PTR, OPEN_QUESTIONS, known bugs deferred, next action (imperative, specific: "implement step 4: add index on users.email, verify with EXPLAIN").
6. ACTION: Compression pass: delete narrative ("then I tried..."), keep only outcomes; every line must change what a resuming agent would DO. Target ≤ 1 screen for typical sessions.
7. GATE (resume test): Does the block contain: goal, repo location, how to run tests, what's done, what's next, and every non-rediscoverable fact? FAIL → add the missing field only.

## OUTPUT CONTRACT
```
STATE BLOCK — <timestamp>
goal: <current, with amendments>
done: <artifact — delta> ...
verified: <command → result> ...
decisions: <D/R/A/reversibility> ...
facts: <discovered invariants, root causes, gotchas> ...
open: <questions, deferred bugs>
next: <specific imperative action>
```

## FAILURE MODES → GUARDS
- Narrative diary instead of state. GUARD: step 6 outcome-only rule.
- Losing user decisions (then re-asking or overriding). GUARD: step 3 verbatim anchoring; user decisions are immutable facts.
- Promoting own suggestions to "decisions". GUARD: step 3 records the decider.
- Summary drift (summarizing summaries). GUARD: always rebuild from artifacts + decisions, not from the previous block's prose.

## HANDOFF
Block is the handoff. Resuming agent enters at ROUTER with STATE BLOCK as input.
