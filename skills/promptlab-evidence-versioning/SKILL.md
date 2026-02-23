---
name: promptlab-evidence-versioning
description: This skill should be used when the user asks about "versioning my prompt", "what version bump is this", "SemVer rules for prompts", "checking run evidence", "what artifacts does a run produce", or needs to decide whether a prompt change is PATCH, MINOR, or MAJOR. Provides repo-first versioning rules and evidence capture requirements for all Prompt Lab runs.
user-invocable: false
version: 0.1.0
---

# promptlab-evidence-versioning

Every prompt iteration produces a version and a set of run artifacts. This skill governs SemVer bump rules and the evidence requirements that make runs reproducible and auditable.

## Core Principle: Repo-First

The filesystem is the canonical artifact store. Notion is a registry and pointer system. Never treat Notion as the source of truth. If Notion and the filesystem disagree, the filesystem wins.

Artifacts live at:
```
$PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/
├── PromptSpec.json          # Contract definition
└── runs/
    └── <run-id>/
        ├── RunManifest.json   # Run metadata
        ├── scores.json        # Scoring results
        ├── REPORT.md          # Human-readable summary
        └── cases/
            └── <case-id>/
                ├── output.json       # Raw model output
                └── invariants.json   # Invariant check results
```

## SemVer Rules

Prompt versions follow semantic versioning: `MAJOR.MINOR.PATCH`.

### PATCH bump (wording-only, schema unchanged)
Apply when:
- Rewording instructions without changing meaning
- Fixing grammar, punctuation, or typos
- Reordering sentences for clarity without adding/removing content
- Adjusting persona language without changing task scope

**Test impact**: Existing test cases remain valid. Rerun required to verify no regression.

### MINOR bump (constraints/rubric/tests changed)
Apply when:
- Adding or tightening a constraint (must_include, must_avoid)
- Relaxing a constraint (increases permissiveness)
- Changing rubric weights (same metrics, different weighting)
- Adding new test cases to the suite
- Changing `assumptions_policy`
- Adding a new step to a Plan prompt without restructuring output schema

**Test impact**: Existing golden tests may need expected output updates. Re-evaluation required.

### MAJOR bump (output schema changed)
Apply when:
- Adding, removing, or renaming a field in `output_format.schema`
- Changing a field type (string → array, object → string)
- Changing task type (Extract → Transform)
- Adding required fields to output that were previously optional

**Test impact**: All existing test cases are invalidated. New golden tests required. Effectively a new `prompt_id` should be considered.

> **Rule**: If in doubt between MAJOR and MINOR, choose MAJOR. Overly conservative versioning is safe; understating a breaking change corrupts historical comparisons.

## Evidence Requirements Per Run

Every run (triggered by `/promptlab:test`) must produce these artifacts:

### 1. RunManifest.json (required)
```json
{
  "run_id": "string (UUID or timestamp slug)",
  "prompt_id": "string",
  "prompt_version": "MAJOR.MINOR.PATCH",
  "suite_id": "string",
  "model_id": "string (e.g. claude-sonnet-4-6)",
  "started_at": "ISO8601",
  "completed_at": "ISO8601",
  "case_count": 0,
  "pass_count": 0,
  "fail_count": 0,
  "overall_score": 0.0,
  "operator": "string (who ran the test)"
}
```

### 2. scores.json (required)
```json
{
  "run_id": "string",
  "cases": [
    {
      "case_id": "string",
      "case_type": "golden|adversarial|edge|regression",
      "invariants_pass": true,
      "judge_scores": {
        "correctness": 0.0,
        "clarity": 0.0
      },
      "weighted_score": 0.0,
      "pass": true,
      "notes": ""
    }
  ],
  "aggregate": {
    "mean_score": 0.0,
    "pass_rate": 0.0,
    "by_case_type": {}
  }
}
```

### 3. REPORT.md (required)
Human-readable markdown report containing:
- Run ID, prompt ID, version, model, date
- Overall pass rate and mean score
- Per-case results table
- Notable failures with failure mode descriptions
- Comparison to previous run (if available)
- Recommended action: promote | iterate | rollback

### 4. Per-Case Artifacts (required)
For each case in the suite:

`cases/<case-id>/output.json` — Raw model output verbatim (not summarized)

`cases/<case-id>/invariants.json`:
```json
{
  "case_id": "string",
  "invariants_run": ["schema_valid", "required_fields_present"],
  "results": {
    "schema_valid": true,
    "required_fields_present": false
  },
  "all_pass": false
}
```

## Run ID Format

Run IDs must be deterministic and sortable. Use:
```
<prompt-id>-<YYYYMMDD>-<HHmmss>
```
Example: `meeting-notes-extractor-v1-20260221-143022`

## Notion Writeback

After a run completes, `/promptlab:writeback` syncs results to Notion:
- Patches the **Prompt Registry** page for `prompt_id` with latest version and run link
- Creates or updates a **Prompt Versions** row for this `run_id`
- Appends a run summary block to the registry page

The Notion writeback is idempotent — safe to re-run if it fails. Use `/promptlab:writeback <prompt-id> <run-id>` to re-sync any existing run.

## Versioning Workflow

1. Identify what changed in the prompt or spec
2. Apply SemVer rules above to determine bump type
3. Update `version` field in PromptSpec.json
4. Run the test suite (`/promptlab:test`)
5. Review REPORT.md — decide to promote, iterate, or rollback
6. If promoting: sync to Notion via `/promptlab:writeback`

## Additional Resources

### Reference Files
- **`references/versioning-rules.md`** — Extended decision trees, edge cases, and examples for ambiguous bump scenarios

### Related Commands
- `/promptlab:test` — execute a run and produce all evidence artifacts
- `/promptlab:writeback` — sync completed run results to Notion
- `/promptlab:sync-notion` — full registry sync for a prompt

### Related Skills
- `promptlab-spec-builder` — PromptSpec is what gets versioned
- `promptlab-linter` — validate spec before versioning a change
