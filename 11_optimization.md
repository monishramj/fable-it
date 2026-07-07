# SKILL 11: OPTIMIZATION

## PURPOSE
Improve performance/memory/cost with measurement at every stage. No optimization without a baseline number and a target number.

## TRIGGER
INVOKE: ROUTER row 10; a VERIFIED perf requirement is unmet.
DO NOT INVOKE: no measured problem exists (premature); correctness bugs open (→09 first).

## REQUIRED INPUTS
- Working, correct baseline (tests green). MISSING → HALT.
- Measurement method: profiler, benchmark harness, or timing command + representative workload. MISSING → build a benchmark in step 1.
- Target: explicit number ("p95 < 200ms", "peak RSS < 512MB"). MISSING → ASK via 03.

## PIPELINE (MAX_ITERATIONS: 4 optimization loops)
1. ACTION: Build/identify a reproducible benchmark: fixed input set (representative size, not toy), fixed environment, ≥5 runs, report median + spread.
   OUTPUT: BASELINE = <number ± spread>.
   GATE: Spread < 20% of median. FAIL → stabilize environment (isolate, warm up, pin versions) first.
2. ACTION: Profile — never guess. Attribute time/memory to functions/lines. Rank hotspots.
   OUTPUT: top-5 hotspot table with % attribution.
   GATE: Top hotspot ≥ 20% of total. FAIL → cost is diffuse: the fix is architectural → route to 05.
3. ACTION: For hotspot #1, choose the highest-leverage class of fix, in this order: (1) do less work (algorithmic complexity, remove redundant calls, batch I/O), (2) do work once (cache/memoize — define invalidation FIRST), (3) do work cheaper (better data structure, avoid copies), (4) do work elsewhere (async, precompute). Micro-tuning is last resort.
4. ACTION: Apply ONE change. Run full test suite (correctness gate). Rerun benchmark.
   OUTPUT: DELTA = new median vs baseline.
5. GATE: Tests green AND improvement ≥ 5%?
   - YES → keep. Target met? → step 6. Not met → loop to step 2 (re-profile; hotspots move).
   - NO → REVERT the change fully. Loop to step 3, next fix class. 4 total loops → HALT with best-achieved + analysis.
6. ACTION: Record the win and the new invariant it depends on (e.g., "cache assumes user records immutable within request"). Run 13.

## OUTPUT CONTRACT
```
OPTIMIZATION REPORT
target: <number>  baseline: <number±spread>  achieved: <number±spread>
changes kept: <change → delta> (per loop)
changes reverted: <change → reason>
new invariants/risks: <cache coherence, ordering assumptions, etc.>
correctness: full suite PASS
```

## FAILURE MODES → GUARDS
- Optimizing without profiling. GUARD: step 2 mandatory before any change.
- Keeping changes that "feel faster". GUARD: step 5 numeric threshold + revert rule.
- Trading correctness for speed silently. GUARD: full suite gate inside every loop.
- Cache-invalidation debt. GUARD: invalidation defined before cache is written (step 3.2).

## HANDOFF
→ 16 log invariants. Diffuse-cost finding → 05.
