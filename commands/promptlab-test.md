---
description: Run a Prompt Lab test suite against a prompt spec, then write results back to Notion.
argument-hint: "[prompt-id] [suite-id]"
allowed-tools:
  - mcp__prompt-lab-runner__materialize_from_notion
  - mcp__prompt-lab-runner__run_test_only
  - mcp__prompt-lab-runner__read_run_summary
  - mcp__notion__query_database
  - mcp__notion__update_page
  - mcp__notion__create_page
  - Read
---

# /promptlab:test — Test a prompt against a suite

Run a Prompt Lab test-only cycle for `[prompt-id]` against `[suite-id]`, then sync results back to the Notion Prompt Registry.

## Arguments

| Argument | Required | Default | Description |
|----------|----------|---------|-------------|
| `prompt-id` | Yes | — | Prompt slug matching the Notion registry row and local artifact dir (e.g., `meeting-notes-extractor-v1`) |
| `suite-id` | No | `default` | Suite identifier to run (e.g., `default`, `golden`, `adversarial`) |

## Workflow

### Step 0 — Lint (pre-flight)

Before running, check whether a `PromptSpec.json` already exists locally at `$PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/PromptSpec.json`. If it exists, Read it and verify it is valid JSON with required fields (`prompt_id`, `version`, `task_type`, `objective`, `inputs_expected`, `output_format`, `constraints`, `rubric`, `tests`). Surface any lint errors to the user and stop if severity is Error.

### Step 1 — Resolve the prompt record

Query the Notion Prompt Registry for a row where `Prompt ID` = `prompt-id`.
- If a Notion row exists and `Status` = `Active`, proceed to Step 2.
- If no Notion row exists, check whether local artifacts exist. If they do, skip to Step 3.
- If neither exists, report: "No Notion registry row and no local artifacts found for `<prompt-id>`. Create a PromptSpec first with `/promptlab:spec-builder`."

### Step 2 — Materialize from Notion (if needed)

If the PromptSpec is managed in Notion (or the local artifacts are stale), call:

```
mcp__prompt-lab-runner__materialize_from_notion(prompt_id: "<prompt-id>")
```

This writes `PromptSpec.json` and suite JSON files into `$PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/`. Confirm the files were written before proceeding.

### Step 3 — Run test-only

Call:

```
mcp__prompt-lab-runner__run_test_only(prompt_id: "<prompt-id>", suite_id: "<suite-id>")
```

The server executes all test cases, evaluates invariants, and writes run artifacts to:
```
$PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/runs/<run-id>/
  RunManifest.json
  scores.json
  REPORT.md
  cases/<case-id>/output.json
  cases/<case-id>/invariants.json
```

Wait for the run to complete. If the call errors, report the error message and stop.

### Step 4 — Read the run summary

Call:

```
mcp__prompt-lab-runner__read_run_summary(prompt_id: "<prompt-id>", run_id: "<run-id>")
```

Extract from the response:
- `run_id`
- `pass_rate` (0.0–1.0)
- `total_score` (weighted aggregate)
- `failing_cases` (list of case IDs that failed)
- `report_path` (local filesystem path to REPORT.md)
- `prompt_version` (from RunManifest.json)

### Step 5 — Write back to Notion

#### 5a — Patch the Prompt Registry row

Update the Notion registry row for `prompt-id` with:
- `Last Run` → ISO timestamp of the run
- `Last Score` → `total_score` formatted as percentage (e.g., `87%`)
- `Confidence` → `High` if pass_rate ≥ 0.85, `Medium` if ≥ 0.60, `Low` otherwise
- `Run ID (Last)` → `run_id`
- `Report Link` → `report_path` (or Notion page URL if a report page is created)
- `Current Version` → `prompt_version` (only if this run is a promotion candidate)

#### 5b — Create a Prompt Versions row (idempotent)

Check whether a Prompt Versions row keyed by `run_id` already exists. If it does NOT exist, create a new row with:
- `Run ID` → `run_id`
- `Prompt ID` → `prompt-id`
- `Version` → `prompt_version`
- `Pass Rate` → `pass_rate`
- `Score` → `total_score`
- `Failing Cases` → comma-separated list of failing case IDs (or "none")
- `Status` → `Tested` (not yet promoted)
- `Created At` → ISO timestamp

Do not create a duplicate row if `run_id` already exists in the Prompt Versions database.

## Output to User

Present a concise run summary:

```
✅ Run complete: <run-id>
   Prompt:    <prompt-id> v<prompt_version>
   Suite:     <suite-id>
   Score:     <total_score>% (<pass_rate>% pass rate)
   Failures:  <count> — <failing_case_ids or "none">
   Confidence: <High|Medium|Low>
   Report:    <report_path>
```

If `pass_rate` < 0.85, recommend next actions:
- Pass rate 60–84%: Iterate on failing cases. Run `/promptlab:spec-builder` to refine constraints or rubric.
- Pass rate < 60%: Rollback recommended. Revert `PromptSpec.json` to the last passing version.

## Error Handling

| Error | Response |
|-------|----------|
| `materialize_from_notion` fails | Report Notion connectivity issue; suggest running `/promptlab:sync-notion` first |
| `run_test_only` returns empty results | Report and suggest checking `$PROMPT_LAB_ARTIFACTS_DIR` permissions |
| Notion write fails | Report writeback failure; suggest running `/promptlab:writeback <prompt-id> <run-id>` manually |
| Suite not found | List available suites from the artifacts directory |
