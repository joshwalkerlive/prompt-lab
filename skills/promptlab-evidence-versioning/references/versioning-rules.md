# Prompt Lab — Versioning Rules (Extended)

Extended decision trees and edge case guidance for applying SemVer to PromptSpec and prompt changes.

---

## Decision Tree: What Bump Does This Change Need?

```
Did the output_format.schema change?
├── YES → MAJOR bump (or new prompt_id if schema is fundamentally different)
└── NO → Did constraints, rubric, or tests change?
         ├── YES → MINOR bump
         └── NO → Did only wording change (same meaning, same schema)?
                  ├── YES → PATCH bump
                  └── NO (unclear) → Default to MINOR
```

When in doubt between MAJOR and MINOR, choose MAJOR. Over-conservatism is safe; understatement corrupts historical comparisons.

---

## PATCH Examples

Changes that are PATCH (wording-only, schema unchanged):

| Change | Reasoning |
|--------|-----------|
| "Extract action items" → "Identify and extract action items" | Meaning unchanged, just clearer phrasing |
| Fixing typo "sumary" → "summary" | Trivial correction, no behavioral change |
| Reordering two instruction sentences | Same instructions, different order |
| Adding a blank line for readability | Whitespace only |
| Changing persona language: "You are an extractor" → "Act as a data extractor" | Role framing unchanged |

---

## MINOR Examples

Changes that are MINOR (constraints/rubric/tests changed, schema stable):

| Change | Reasoning |
|--------|-----------|
| Adding "must_avoid: ['bullet points']" | New constraint; existing tests may pass or fail |
| Tightening "summary length < 200 words" → "< 100 words" | Constraint tightened; scores may change |
| Relaxing "assumptions_policy: no_guessing" → "best_effort" | Behavioral change, schema unchanged |
| Adding 3 new adversarial test cases | Suite expansion, no schema change |
| Changing rubric weight: correctness 0.5 → 0.6 (and format 0.3 → 0.2) | Score calculation changes, same metrics |
| Adding a new rubric metric | New scoring axis introduced |
| Removing a non-required field from must_include | Constraint relaxation |

---

## MAJOR Examples

Changes that are MAJOR (output schema changed):

| Change | Reasoning |
|--------|-----------|
| Adding `"priority"` field to output JSON | Schema expanded; old test cases missing this field |
| Renaming `"owner"` → `"assignee"` | All existing cases reference old field name |
| Changing `"action_items"` from array to object | Structural schema change |
| Adding a required field to output | Existing test cases will fail invariant: `required_fields_present` |
| Splitting single string field to nested object | Breaking structural change |
| Removing any field from output | Downstream consumers break |
| Changing task_type (Extract → Transform) | Fundamentally different contract |

---

## Edge Cases

### "I just added context to the system prompt" — PATCH or MINOR?
If the added context changes which outputs are correct (e.g., a business rule that affects extraction), it's MINOR.
If it only helps the model understand the task better without changing expected outputs, it's PATCH.

### "I changed the examples in the prompt" — PATCH?
Yes, if examples demonstrate the same task and schema. MINOR if the examples imply different behavior or expanded edge case handling.

### "I renamed a test case_id" — does this need a version bump?
No. case_id changes are administrative and don't require a version bump, but do require a REPORT.md note for traceability.

### "I changed golden test expected_output" — MINOR or MAJOR?
- If the expected output changed because of a constraint tightening (same schema) → MINOR
- If the expected output changed because the schema changed → MAJOR
- If the expected output was simply wrong and you're correcting it → PATCH (but document it clearly in REPORT.md)

### "The model improved and the old expected_output is now suboptimal" — what bump?
PATCH. The schema and constraints haven't changed; you're correcting the golden answer to reflect better known-good output. Document the change with a note in the test case.

### "I'm splitting one PromptSpec into two" — what happens?
Create two new `prompt_id` values with fresh version `0.1.0` each. Archive the original. This is a MAJOR structural change but doesn't bump the original since it's being retired.

---

## When to Create a New prompt_id vs MAJOR Bump

Use a new `prompt_id` when:
- The task itself has changed fundamentally (not just schema refinement)
- The new version serves a different audience or use case
- The old version needs to remain available for comparison

Stay with MAJOR bump when:
- It's the same task, same consumers, just a breaking schema change
- You plan to update all dependent integrations immediately

---

## Run ID Format

Run IDs must be deterministic and sortable:
```
<prompt-id>-<YYYYMMDD>-<HHmmss>
```

Example: `meeting-notes-extractor-v1-20260221-143022`

Multiple runs on the same prompt on the same day are disambiguated by second-precision timestamp. Never reuse a run_id.

---

## Version Field Propagation

When bumping version, update these locations:
1. `PromptSpec.json` → `version` field
2. `RunManifest.json` → `prompt_version` field (set at run time)
3. Notion Prompt Registry page → "Current Version" field (via `/promptlab:writeback`)
4. Notion Prompt Versions row → "Version" field (via `/promptlab:writeback`)

---

## Promotion Criteria

After a run completes, decide:

| REPORT.md outcome | Recommended action |
|-------------------|--------------------|
| Pass rate ≥ 85%, no regressions | Promote: run `/promptlab:writeback` |
| Pass rate 60–84% or minor regressions | Iterate: identify failing cases, adjust prompt, re-run |
| Pass rate < 60% or MAJOR regressions | Rollback: revert to previous version, open MINOR/PATCH investigation |

Promotion means syncing to Notion and tagging the run as the current canonical version.

---

## Rollback Procedure

1. Identify the last passing run_id from Notion or REPORT.md
2. Restore `PromptSpec.json` to that version's state (from git or artifact dir)
3. Bump PATCH to record the rollback action
4. Run `/promptlab:test` to confirm stability
5. Sync to Notion via `/promptlab:writeback`

Do not delete failed run artifacts. Failed runs are evidence of what didn't work and are valuable for regression case generation.
