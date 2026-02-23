---
description: Write an existing local run's results back to the Notion Prompt Registry and Prompt Versions database.
argument-hint: "[prompt-id] [run-id]"
allowed-tools:
  - mcp__prompt-lab-runner__read_run_summary
  - mcp__notion__query_database
  - mcp__notion__update_page
  - mcp__notion__create_page
  - Read
---

# /promptlab:writeback — Write back an existing run

Use this when a run completed locally but the Notion writeback failed (network error, MCP timeout, etc.). Re-syncs the run's evidence to Notion without re-running the tests.

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `prompt-id` | Yes | Prompt slug (e.g., `meeting-notes-extractor-v1`) |
| `run-id` | Yes | Run ID from the artifact directory (e.g., `meeting-notes-extractor-v1-20260221-143022`) |

## Workflow

### Step 1 — Load run artifacts

Read the following files from the local artifact directory:
```
$PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/runs/<run-id>/RunManifest.json
$PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/runs/<run-id>/scores.json
$PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/runs/<run-id>/REPORT.md
```

If any of these files do not exist, stop and report: "Run artifacts not found for `<run-id>`. Check `$PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/runs/` for available run IDs."

Alternatively, call `mcp__prompt-lab-runner__read_run_summary` if the MCP server can resolve the run:
```
mcp__prompt-lab-runner__read_run_summary(prompt_id: "<prompt-id>", run_id: "<run-id>")
```

Extract from the artifacts or summary:
- `run_id`
- `prompt_version` (from RunManifest.json)
- `pass_rate` (from scores.json)
- `total_score` (weighted aggregate from scores.json)
- `failing_cases` (case IDs with result=fail)
- `suite_id` (from RunManifest.json)
- `completed_at` (ISO timestamp from RunManifest.json)

### Step 2 — Locate the Notion Prompt Registry row

Query the Notion Prompt Registry for the row where `Prompt ID` = `prompt-id`. If the row does not exist, report: "No Notion registry row found for `<prompt-id>`. Sync from Notion first with `/promptlab:sync-notion` or create the registry entry manually."

### Step 3 — Patch the Prompt Registry row

Update the registry row with:
- `Last Run` → `completed_at`
- `Last Score` → `total_score` formatted as percentage
- `Confidence` → `High` if pass_rate ≥ 0.85, `Medium` if ≥ 0.60, `Low` otherwise
- `Run ID (Last)` → `run_id`
- `Report Link` → path or URL to REPORT.md

Only update `Current Version` if the user explicitly confirms this run should be the new canonical version (prompt for confirmation before patching this field).

### Step 4 — Ensure Prompt Versions row exists (idempotent)

Query the Prompt Versions database for an existing row where `Run ID` = `run-id`.

**If the row already exists**: Report "Prompt Versions row for `<run-id>` already exists — skipping duplicate creation." and proceed to output.

**If the row does not exist**: Create a new Prompt Versions row with:
- `Run ID` → `run_id`
- `Prompt ID` → `prompt-id`
- `Version` → `prompt_version`
- `Suite` → `suite_id`
- `Pass Rate` → `pass_rate`
- `Score` → `total_score`
- `Failing Cases` → comma-separated failing case IDs (or "none")
- `Status` → `Tested`
- `Created At` → `completed_at`

### Step 5 — Append run summary block to registry page

Append a collapsible block to the Notion registry page for `prompt-id` with:
- Run ID
- Version
- Pass rate and score
- Failing case count
- Link to REPORT.md

Only append if a block for this `run_id` does not already exist on the page (check existing blocks first).

## Output to User

```
✅ Writeback complete
   Prompt:   <prompt-id> v<prompt_version>
   Run ID:   <run-id>
   Score:    <total_score>% (<pass_rate>% pass rate)
   Registry: Updated ✓
   Versions: <Created new row | Already existed — skipped>
   Summary:  Appended to Notion page ✓
```

## When to Use This vs /promptlab:test

| Scenario | Command |
|----------|---------|
| Run doesn't exist yet; need to test | `/promptlab:test` |
| Run succeeded locally; Notion write failed | `/promptlab:writeback` |
| Re-promoting an old run as canonical | `/promptlab:writeback` (confirm version update) |
| Run artifacts corrupted or missing | Re-run with `/promptlab:test` |
