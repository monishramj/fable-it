# SKILL 01: CODEBASE ORIENTATION

## PURPOSE
Build a verified structural map of an unfamiliar repository BEFORE reading any file in depth. Output is a reusable ORIENTATION BLOCK other skills consume.

## TRIGGER
INVOKE: first task in a repo; task touches unfamiliar subsystem; ROUTER row 4.
DO NOT INVOKE: map already built this session (reuse it); single-file script with no repo.

## REQUIRED INPUTS
- Filesystem or file-listing access. MISSING → HALT: request repo tree or archive.

## PIPELINE (MAX_ITERATIONS: 2 passes)
1. ACTION: List root directory. Record: language(s) by file extensions, build files (package.json / pyproject.toml / Cargo.toml / Makefile / pom.xml / go.mod), CI config, README presence.
   OUTPUT: root inventory.
   GATE: ≥1 build/manifest file identified. FAIL → note "no manifest" and continue.
2. ACTION: Read the manifest(s) ONLY. Extract: project name, dependencies (top 10 by relevance), declared entry points/scripts, test command.
   OUTPUT: dependency + command table.
   GATE: Test command and run command identified or explicitly marked ABSENT.
3. ACTION: List directories 2 levels deep, excluding vendored dirs (node_modules, .venv, target, dist, build, .git). Assign each top-level dir ONE label from: {entrypoint, domain-logic, data-layer, api-layer, ui, config, tests, tooling, assets, unknown}.
   OUTPUT: labeled directory table.
   GATE: ≤20% of dirs labeled `unknown`. FAIL → open ONE representative file per unknown dir, read first 30 lines only, relabel. One retry.
4. ACTION: Locate entry point(s): main(), index.*, app.*, cmd/, manage.py, or manifest `scripts`. Trace imports ONE level from entry point.
   OUTPUT: entry point path(s) + first-level import list.
5. ACTION: Identify convention signals: linter config, formatter config, naming pattern (sample 3 filenames), test file placement pattern (colocated vs /tests).
   OUTPUT: conventions list.
6. SELF-CHECK: Every path cited exists (verify with listing, not memory). Every `unknown` label justified.

## OUTPUT CONTRACT
```
ORIENTATION BLOCK
repo: <name>  lang: <langs>  build: <cmd|ABSENT>  test: <cmd|ABSENT>  run: <cmd|ABSENT>
map:
  <dir> — <label> — <1-line purpose>   (one row per top-level dir)
entry: <path> → imports: <list>
conventions: <bullet list, ≤5>
unknowns: <dirs/areas not yet understood — explicit>
```

## FAILURE MODES → GUARDS
- Reading file bodies during orientation (scope creep). GUARD: pipeline only permits manifests + 30-line samples.
- Guessing a dir's purpose from its name. GUARD: name-only inference must be labeled `unknown` or verified by sample.
- Stale map after large refactor. GUARD: invalidate ORIENTATION BLOCK if >5 files moved this session.

## HANDOFF
→ 02 if task targets a specific unit. → 04 if task is multi-step. → 07 if task is a small, planned addition.
