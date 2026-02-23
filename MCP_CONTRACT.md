# MCP Contract — prompt-lab-runner
Date: 2026-02-22 (updated for v0.2)

This plugin expects a local MCP server named `prompt-lab-runner` configured in `.mcp.json`.

## Required tools (v0.1)

### materialize_from_notion
Input:
- prompt_id
Output:
- prompt_dir
- prompt_spec_path
- suite_paths

### run_test_only
Input:
- prompt_id
- suite_id (default|golden)
Output:
- run_id
- score_total (0–100)
- confidence (N/A in v0.1)
- report_path
- run_dir

### read_run_summary
Input:
- prompt_id
- run_id
Output:
- fields_patch (for registry)
- summary_blocks (Notion blocks payload)
- version_row (Notion properties payload)

## Required tools (v0.2 — Tournament)

### tournament/create_session
Creates an Optimization Session Notion page and local artifacts directory.

Input:
- prompt_id: string — the Prompt ID from the registry
- base_version: string (optional) — defaults to current version from registry

Output:
- session_id: string — unique session key (`sess-{prompt_id}-{timestamp}`)
- session_dir: string — local path to session artifacts folder
- notion_page_id: string — Notion page ID for the session
- notion_page_url: string — direct URL to the session page

### tournament/update_round
Writes round checkpoint data to the Notion session page. Called after each sub-step.

Input:
- session_id: string
- round: "r1" | "r2" | "r3"
- fields: Record<string, any> — key-value pairs matching Notion field names from the Optimization Sessions schema

Output:
- success: boolean
- updated_fields: string[] — list of field names that were written

### tournament/read_session
Reads current session state for recovery or reporting.

Input:
- session_id: string

Output:
- status: string — current session status
- rounds_completed: number — 0–3
- all field values — full session state as key-value pairs
- notion_page_url: string

### tournament/finalize_session
Marks session complete, creates a Prompt Version row, and updates the Registry.

Input:
- session_id: string
- optimized_prompt: string — final prompt text
- final_summary: string — human-readable changelog
- final_score: number — final test score (0.0–1.0)

Output:
- version_string: string — new SemVer (e.g., `2.0.0`)
- version_page_id: string — Notion page ID for the new version row
- registry_updated: boolean
- notion_page_url: string — URL to the session page

### tournament/run_variant_test
Runs a test suite against a variant prompt and returns scored results. Used for R1, R2, and R3 test runs.

Input:
- session_id: string
- round: "r1" | "r2" | "r3"
- variant_id: string — e.g., `variant-a`, `variant-b`, `merged`
- prompt_text: string — the variant prompt to test
- suite_id: string (optional, default: `default`)

Output:
- run_id: string
- score: number (0.0–1.0) — consensus score across dual judges
- per_case_scores: Array<{ case_id: string, judge1: number, judge2: number, consensus: number }>
- report_path: string — path to run artifacts
- run_dir: string

## Notes

- v0.1 tools remain unchanged for backward compatibility.
- v0.2 tournament tools are additive — they do not replace v0.1 tools.
- All run artifacts must be reproducible and written under the artifacts directory.
- Notion writes from tournament tools use the Optimization Sessions database schema defined in `NOTION_SCHEMA_REQUIRED.md`.
- The runner does NOT make direct Notion API calls. Notion reads/writes are handled by the orchestrating agent via the Notion MCP. The `tournament/update_round` and `tournament/finalize_session` tools prepare payloads that the orchestrator writes to Notion.
- All tournament tools must be idempotent by `session_id` + `round` + `variant_id`.
