# SKILL 21: STRUCTURED EXTRACTION / TRANSFORMATION

## PURPOSE
Convert messy input (documents, transcripts, logs, scraped text, mixed data) into a clean, schema-conformant structure with zero invented values and full accounting of what didn't fit.

## TRIGGER
INVOKE: ROUTER row 21; "extract / parse / convert to JSON-CSV-table / pull out all the X".
DO NOT INVOKE: source material absent (HALT — never generate plausible-looking data as a substitute).

## REQUIRED INPUTS
- Source material in context or on disk. MISSING → HALT.
- Target schema. MISSING → derive one in step 1 and present it BEFORE full extraction.

## PIPELINE (MAX_ITERATIONS: 2 schema revisions)
1. ACTION: Define/confirm the schema: field name, type, required?, allowed values/format, and a NULL policy per field (absent → null, never → invented). If deriving: sample 3–5 representative records from the source, propose schema, get confirmation on large jobs (>100 records).
2. ACTION: Survey the source: total record count estimate, delimiters/boundaries between records, format variations present (list them: date formats, name orders, unit systems), junk categories to skip (headers, ads, boilerplate).
3. ACTION: Write normalization rules per varying field, deterministic: "dates → ISO-8601; ambiguous DD/MM vs MM/DD → resolve by <rule> or flag"; "currency → numeric + currency code column, never strip the code". Every rule stated BEFORE extraction, not improvised per record.
4. ACTION: Extract sequentially, record by record. Per record: map fields per schema; unmappable content → NULL + a note; ambiguous parse → extract literal text + `FLAG` column entry, never guess.
5. ACTION: Reconciliation count: records-in-source vs rows-out + skipped(with reason) + flagged.
   GATE: counts reconcile exactly. FAIL → locate the leak (usually record-boundary rule wrong), fix rule, re-extract the affected span.
6. ACTION: Validation pass over output: types conform, required fields non-null or flagged, no duplicate keys (or duplicates intentional and stated), spot-check 3 random rows against the source verbatim.
7. Run 13 (step 5 especially: no value in the output that lacks a source location).

## OUTPUT CONTRACT
```
<the structured artifact: JSON/CSV/table/file>
EXTRACTION NOTE
records: <in> → <out> + <skipped: reason counts> + <flagged: n>
normalizations applied: ...
flags: <row — field — ambiguity>
```

## FAILURE MODES → GUARDS
- Invented values filling gaps. GUARD: NULL policy + no-value-without-source-location check.
- Silent record loss. GUARD: step 5 reconciliation gate.
- Per-record improvised normalization (inconsistent output). GUARD: step 3 rules-before-extraction.
- Confident parsing of ambiguous data. GUARD: FLAG mechanism preferred over any guess.

## HANDOFF
→ caller. Flagged items → user decision or 03 if a policy question.
