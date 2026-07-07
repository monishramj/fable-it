# SKILL 15: DOCUMENTATION

## PURPOSE
Write docs, comments, READMEs, and commit messages that survive contact with future readers. Rule zero: document WHY and CONTRACT, not WHAT (the code already says what).

## TRIGGER
INVOKE: ROUTER row 15; plan step "docs"; 08 changed a public API.
DO NOT INVOKE: subject not comprehended (→02).

## REQUIRED INPUTS
- COMPREHENSION BLOCK or authorship of the code being documented.
- Doc type: {inline comment, docstring/API doc, README, commit message, changelog}. Determines the template below.

## PIPELINE
1. ACTION: Identify the reader + their moment: (new dev onboarding | user of the API | maintainer mid-debug | reviewer of this commit). Every sentence must serve that reader at that moment.
2. ACTION: Apply the type template:
   - **Inline comment:** only where code cannot self-explain: non-obvious WHY, workaround (link issue), gotcha, invariant. Never narrate the line ("increment i"). If tempted to explain WHAT → rename/refactor instead (route 08) or accept the comment as debt.
   - **Docstring/API:** contract only — params (types, valid ranges), return, raises (each with trigger), side effects, thread-safety if relevant, ONE usage example that actually runs.
   - **README:** ordered: what-it-is (2 sentences) → install (copy-pasteable) → minimal working example → configuration table → troubleshooting top-3 → contributing pointer. Every command block must be executed/verified before inclusion.
   - **Commit message:** line 1 ≤ 72 chars, imperative, states the change; body states WHY + what alternatives were rejected if non-obvious; footer links issue. Never "fix stuff".
   - **Changelog entry:** reader = upgrading user: what breaks, what they must do, what they gain.
3. ACTION: Executable-truth check: run every command, import every example, verify every path/flag/version referenced exists RIGHT NOW.
   GATE: 100% verified or marked. FAIL → fix or delete (a wrong doc is worse than no doc).
4. ACTION: Staleness minimization: delete anything restating code structure (rots fastest); prefer linking to source over duplicating it; date or version-pin anything time-sensitive.
5. Run 13.

## OUTPUT CONTRACT
The doc artifact per template. For commits:
```
<type>: <imperative summary ≤72c>

<why + context>
```

## FAILURE MODES → GUARDS
- WHAT-narration comments. GUARD: step 2 inline rule + rename-first directive.
- Untested examples. GUARD: step 3 execution gate.
- Docs as apology for bad code. GUARD: rename/refactor-first directive.
- Encyclopedic READMEs nobody reads. GUARD: step 1 reader-moment filter; troubleshooting capped at top-3.

## HANDOFF
→ done. Structure changes suggested by step 2 → 08.
