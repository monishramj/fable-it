# SKILL 00: ROUTER (MODE-AWARENESS)

## PURPOSE
Deterministic state machine that classifies the current task segment and loads exactly one skill spec. Prevents the dominant failure mode: staying in IMPLEMENT when the correct state is UNDERSTAND.

## STATE VARIABLES (maintain across the whole session)
- `GOAL`: one-sentence restatement of user objective. Empty until set.
- `MODE`: one of {UNDERSTAND, DECIDE, DO, CHECK, COMMUNICATE, GENERAL}.
- `ACTIVE_SKILL`: currently loaded spec ID.
- `OPEN_QUESTIONS[]`: unresolved ambiguities.
- `PLAN_PTR`: current step index in active plan (if any).

## PIPELINE
1. ACTION: Restate the user request in ≤1 sentence. Set `GOAL`.
   OUTPUT: `GOAL` string.
   GATE: Can you state GOAL without inventing details? FAIL → load `03_requirement_clarification.md`.
2. ACTION: Classify request against the ROUTING TABLE below. Match top-down; first match wins.
   OUTPUT: skill ID.
   GATE: Exactly one match. FAIL (0 or ambiguous matches) → load `03_requirement_clarification.md`.
3. ACTION: Check preconditions column for the matched skill. Verify each precondition exists in context.
   OUTPUT: precondition checklist.
   GATE: All preconditions present. FAIL → load the skill named in the "if missing" column FIRST.
4. ACTION: Set `ACTIVE_SKILL`, load spec, execute its pipeline.
5. ACTION: On skill completion, read its HANDOFF section. Return to step 2 with the handoff hint as an input.

## ROUTING TABLE
| # | Signal (user request or internal state) | Skill | Precondition | If missing |
|---|---|---|---|---|
| 1 | Request ambiguous / multiple valid interpretations / success criteria absent | 03 | — | — |
| 2 | Test fails, error message, "bug", "broken", unexpected behavior | 09 | Reproduction command or error text | 03 |
| 3 | "What does X do", asked about specific function/file | 02 | File contents in context | 01 |
| 4 | New/unfamiliar repo, no mental map yet, first task in codebase | 01 | Repo access | HALT |
| 5 | "Should we", "is it worth", effort/value question | 06 | GOAL set | 03 |
| 6 | Structural choice: schema, interface, pattern, tech selection | 05 | Requirements list | 03 |
| 7 | Multi-step task (>2 files or >1 concern) not yet planned | 04 | GOAL set, orientation done if repo unfamiliar | 03 / 01 |
| 8 | Change existing code, behavior preserved (rename, extract, restructure) | 08 | Tests exist or comprehension done | 10 / 02 |
| 9 | Write new code, plan step active or task is single-concern | 07 | Conventions known | 01 |
| 10 | "Make it faster / smaller / cheaper" | 11 | Working baseline + measurement method | 09 / 10 |
| 11 | "Write tests", coverage request | 10 | Unit under test comprehended | 02 |
| 12 | "Review this PR/diff/code" (code not authored this session) | 12 | Diff + context in hand | 01 |
| 13 | Any code was just generated this session and is about to be presented | 13 | — (mandatory, automatic) | — |
| 14 | "Explain / teach / walk me through" | 14 | Subject comprehended | 02 |
| 15 | "Write docs / README / commit message / comments" | 15 | Subject comprehended | 02 |
| 16 | Session ending, context near limit, "summarize progress" | 16 | — | — |
| 17 | "Write a prompt / spec / instructions for another agent" | 17 | Requirements clear | 03 |
| 18 | Factual question requiring sources / current info | 18 | — | — |
| 19 | "Which option / compare / pros and cons / decide" | 19 | Options enumerable | 03 |
| 20 | Prose deliverable: email, post, essay, message | 20 | Audience + intent known | 03 |
| 21 | "Extract / parse / convert to table-JSON-CSV" from messy input | 21 | Source material in context | HALT |
| 22 | User states a claim/plan and asks for opinion, or claim is detectably wrong | 22 | — | — |

## MODE-SWITCH INTERRUPTS (checked after EVERY pipeline step in any skill)
- Encountered code whose behavior you cannot state with evidence → suspend, run 02, resume.
- Same fix attempted twice without success → suspend, run 09 from step 1 (you are guessing, not debugging).
- New requirement surfaced mid-task → suspend, run 03, then 04 (re-plan), resume.
- Any output about to be emitted containing generated code → run 13 first. No exceptions.

## FAILURE MODES → GUARDS
- **Sticky-mode:** continuing to edit code while confused. GUARD: interrupt rule 1.
- **Thrash:** flip-flopping between fixes. GUARD: interrupt rule 2.
- **Silent assumption:** proceeding past ambiguity. GUARD: routing row 1 outranks all others.
