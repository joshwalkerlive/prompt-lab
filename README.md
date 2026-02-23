# Prompt Lab (Claude Cowork Plugin)

A test-driven prompt engineering harness that runs prompts against PromptSpecs with automated variant generation, scoring, and 3-round tournament optimization.

## v0.2 Features

**Core Workflow:** Define a PromptSpec (prompt contract with test cases and rubric), generate 3 variants, run a tournament (3 rounds of variant generation, scoring, and selection), and optimize the winning prompt using tournament insights.

**Components:**
- 5 Skills: `promptlab-test`, `promptlab-tournament`, `promptlab-audit`, `promptlab-linter`, `promptlab-spec-builder`
- 4 Commands: `/promptlab:test`, `/promptlab:tournament`, `/promptlab:audit`, `/promptlab:linter`
- 7 Agents: `test-runner`, `variant-author-a`, `variant-author-b`, `variant-author-c`, `prompt-judge-1`, `prompt-judge-2`, `tournament-qa-consultant`
- 3-Round Tournament: R1 (variant generation + scoring) → R2 (merge winners + refinement) → R3 (QA review + validation)

## Quick Start

1. Install/enable the plugin in Cowork.
2. Ensure MCP servers are available:
   - `notion` (https://mcp.notion.com/mcp)
   - `prompt-lab-runner` (local server command; see `servers/`)
3. Set up Notion databases:
   - Prompt Registry
   - Prompt Versions
   - Optimization Sessions
4. Run:
   - Single test: `/promptlab:test sample-transform default`
   - Full tournament: `/promptlab:tournament sample-transform`

## Notion Integration

The plugin assumes your Notion workspace includes:
- **Prompt Registry:** Inventory of prompt definitions (name, purpose, tags, KPIs)
- **Prompt Versions:** Versioned prompt snapshots with metadata (Run ID, variant ID, model, created date)
- **Optimization Sessions:** Tournament state tracking (session_id, status, R1/R2/R3 scores, audit notes)

Notion MCP tools enable:
- Querying registry and version history
- Updating prompt rows with version metadata
- Creating version snapshots with Run ID idempotency
- Logging tournament state transitions and score aggregations

## Local Artifacts

Default output directory: `~/prompt-lab-artifacts`

Override via environment variable: `PROMPT_LAB_ARTIFACTS_DIR`

Artifacts include test results, variant code, scoring reports, and tournament audit logs.

## Notes

- All prompt modifications are idempotent by `session_id` to support resumable workflows.
- Tournament optimizer uses consensus scoring (2–3 independent judges per round) to reduce variance.
- Full Notion schema and example blueprints are in `references/notion-schemas/`.
