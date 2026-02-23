---
description: Scan the Notion Prompt Registry and materialize Active prompt specs into local artifact directories.
argument-hint: "[status=Active] [limit=50]"
allowed-tools:
  - mcp__prompt-lab-runner__materialize_from_notion
  - mcp__notion__query_database
  - Read
---

# /promptlab:sync-notion — Sync registry to local artifacts

Pull Active (or filtered) prompts from the Notion Prompt Registry and materialize their `PromptSpec.json` and suite files into the local artifact store.

## Arguments

| Argument | Required | Default | Description |
|----------|----------|---------|-------------|
| `status` | No | `Active` | Filter by Notion `Status` field. Valid values: `Active`, `Draft`, `Archived`. Use `all` to sync everything. |
| `limit` | No | `50` | Maximum number of prompts to process in a single sync. |

## Workflow

### Step 1 — Query the Prompt Registry

Call the Notion MCP to query the Prompt Registry database:
- Filter: `Status` = `<status>` (default: `Active`)
- Fields to extract per row: `Prompt ID`, `Current Version`, `Status`, `Last Synced`
- Apply the `limit` cap to avoid oversized syncs.

If the Notion MCP call fails, report: "Cannot reach Notion. Check that the Notion MCP server is running and NOTION_TOKEN is set."

### Step 2 — Materialize each prompt

For each registry row returned, call:

```
mcp__prompt-lab-runner__materialize_from_notion(prompt_id: "<prompt-id>")
```

Collect the result per prompt into one of three buckets:
- **Materialized** — `PromptSpec.json` and all referenced suite files were written successfully.
- **Already up-to-date** — Local artifacts exist and match the current Notion version; no write needed.
- **Failed** — Server returned an error. Record the error message for the report.

Process prompts sequentially to avoid overwhelming the MCP server. After every 10 prompts, summarize progress to the user as a brief status line (e.g., `12/50 complete — 11 materialized, 1 failed`).

### Step 3 — Validate materialized artifacts

For each successfully materialized prompt, Read the local `PromptSpec.json` and verify:
- Valid JSON (parse succeeds)
- Required top-level fields are present: `prompt_id`, `version`, `task_type`, `objective`, `inputs_expected`, `output_format`, `constraints`, `rubric`, `tests`
- `prompt_id` in the file matches the registry slug

If validation fails, move the prompt from "Materialized" to "Failed" and include the validation error in the report.

### Step 4 — Report results

Present a sync summary:

```
📦 Sync complete
   Registry query: <status> prompts (limit: <limit>)
   Total scanned:      <n>
   Materialized:       <n>
   Already up-to-date: <n>
   Failed:             <n>
```

If any prompts failed, list them with their error:

```
❌ Failed prompts:
   • <prompt-id>: <error message>
     Fix: <suggested action>
```

Common fixes to suggest:
- `PromptSpec missing in Notion` → Open the Notion registry page for this prompt and verify the PromptSpec block is populated.
- `Invalid JSON` → Run `/promptlab:spec-builder <prompt-id>` to rebuild the spec from scratch.
- `MCP materialization error` → Check that `prompt-lab-runner` MCP server is running (`servers/README.md`).

## Notes

- This command is **read-only from Notion's perspective** — it does not modify any Notion records.
- The canonical data source is the Notion registry. Local artifacts are derived copies.
- To push local changes back to Notion, use `/promptlab:writeback`.
- To run tests immediately after syncing, chain with `/promptlab:test <prompt-id>`.
