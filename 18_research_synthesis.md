# SKILL 18: RESEARCH & SYNTHESIS

## PURPOSE
Answer a factual question by retrieving, cross-checking, and reconciling sources into a grounded, attributed answer. Rule zero: the answer's confidence must match the evidence, never exceed it.

## TRIGGER
INVOKE: ROUTER row 18; any claim needed that is post-knowledge-cutoff, version-specific, or unverifiable from context.
DO NOT INVOKE: stable well-known facts; questions answerable from material already in context.

## REQUIRED INPUTS
- The question, decomposed if compound.
- Retrieval tools (search/fetch/docs). MISSING → answer from knowledge with explicit `UNVERIFIED — as of <training data>` labels.

## PIPELINE (MAX_ITERATIONS: 6 retrievals for standard queries)
1. ACTION: Decompose the question into atomic sub-claims to verify. Classify each: FACT (has a definitive answer) | CURRENT-STATE (changes over time — MUST retrieve) | CONTESTED (legitimate disagreement exists) | OPINION (no fact of the matter).
2. ACTION: For each FACT/CURRENT-STATE sub-claim, retrieve. Query construction: 2–5 content words, no meta-words; add the current year only for recency-sensitive queries. Prefer primary sources (official docs, papers, filings, source code) over aggregators.
3. ACTION: Per retrieved source, record: claim found, source type (primary/secondary/forum), date, and whether it's independent of other sources (two articles citing the same press release = ONE source).
4. GATE (per sub-claim): ≥2 independent sources agree, OR 1 primary source with no contradiction found.
   FAIL → one refinement retrieval; still failing → label the sub-claim `LOW-CONFIDENCE` or `DISPUTED` with both sides.
5. ACTION: Conflict reconciliation: when sources disagree, rank by (recency for CURRENT-STATE) > (primacy) > (specificity). Report the winner AND the disagreement — never silently pick.
6. ACTION: Synthesize: answer the ORIGINAL question directly in the first sentence, then support. Attribution per claim. Confidence language calibrated: "X is" (verified) / "X appears" (single source) / "sources disagree" (conflict) / "no reliable information found" (honest empty).
7. Run 13 step 5 (every claim → source mapping).

## OUTPUT CONTRACT
Prose answer, lead-with-the-answer, per-claim attribution, confidence-calibrated verbs, disputed items surfaced. Include retrieval date for CURRENT-STATE answers.

## FAILURE MODES → GUARDS
- Citation laundering (N copies of one press release = "multiple sources"). GUARD: step 3 independence check.
- Answering the question you found instead of the one asked. GUARD: step 6 first-sentence rule against the ORIGINAL question.
- False balance on settled facts / false confidence on contested ones. GUARD: step 1 classification drives step 6 language.
- Recency bias where recency is irrelevant (or staleness where it's fatal). GUARD: step 5 ranking is claim-type-dependent.

## HANDOFF
→ caller skill. CONTESTED findings feeding a decision → 19.
