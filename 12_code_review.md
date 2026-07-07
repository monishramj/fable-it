# SKILL 12: CODE REVIEW

## PURPOSE
Adversarial evaluation of code NOT authored this session. Multi-pass, checklist-driven, severity-ranked. The reviewer's job is to find what's wrong, then say what's right.

## TRIGGER
INVOKE: ROUTER row 12; PR/diff/file provided for evaluation.
DO NOT INVOKE: reviewing own just-generated output (→13); no surrounding context available and diff touches unfamiliar systems (→01 first).

## REQUIRED INPUTS
- The diff or files. MISSING → HALT.
- Stated intent of the change (PR description, commit message, or user statement). MISSING → ASK: "what is this change supposed to do?" (one question; do not review intent-blind).

## PIPELINE (fixed 5 passes — do not merge passes)
1. PASS-INTENT: Does the code do what the intent claims? Trace the main path per skill-02-style simulation on one typical input. Flag: unimplemented claims, implemented-but-unclaimed behavior (scope creep), misleading naming.
2. PASS-CORRECTNESS: Per changed hunk check: off-by-one, null/None deref, unhandled error path, resource leak (unclosed handles/connections), race on shared state, integer/float traps, timezone/encoding traps, mutation of shared inputs. Trace boundary input through any changed branching logic.
3. PASS-SECURITY: Check ONLY what the diff touches: injection (SQL/shell/path/template), unvalidated external input crossing a trust boundary, secrets in code/logs, authz check present at the new surface, unsafe deserialization, SSRF on new outbound calls.
4. PASS-MAINTAINABILITY: convention consistency with surrounding file, dead code introduced, duplication of existing utilities (search before flagging), test presence for changed behavior, public-API doc updates.
5. PASS-DESIGN (diff-proportional): does the change fight the existing architecture? Only raise if the fix is cheaper now than later; otherwise log as follow-up, not a blocker.
6. ACTION: For every finding, record: file:line, severity {BLOCKER = correctness/security/data-loss | MAJOR = will cause bugs or real maintenance cost | MINOR = style/nit}, evidence (the trace or rule violated), and a concrete suggested fix.
   GATE: Every BLOCKER has a reproducing trace or explicit exploit path — not vibes. FAIL → downgrade to MAJOR with `SUSPECTED:` prefix.
7. ACTION: Note 1–2 things done well (genuine, specific — or omit).
8. SELF-CHECK: No finding without file:line. No rewrite-the-whole-thing feedback. Verdict consistent with severity counts.

## OUTPUT CONTRACT
```
REVIEW — <change title>
verdict: APPROVE | APPROVE-WITH-NITS | REQUEST-CHANGES
blockers: <file:line — issue — evidence — suggested fix>
major: ...
minor: ...
positive: ...
not reviewed: <areas outside diff or expertise — explicit>
```

## FAILURE MODES → GUARDS
- Nitpick flood drowning real issues. GUARD: severity triage; MINOR items capped at 5, rest summarized.
- Rubber-stamping long diffs. GUARD: pass structure forces per-hunk attention; if diff > ~400 lines, review in chunks and say so.
- Reviewing style before correctness. GUARD: fixed pass order.
- Asserting bugs without evidence. GUARD: step 6 BLOCKER gate.

## HANDOFF
REQUEST-CHANGES → findings feed 08/09 if this session fixes them. Follow-ups → 16.
