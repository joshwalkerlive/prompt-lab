# Prompt Lab for Claude Cowork — PRD
Date: 2026-02-21  
Target: Claude Cowork plugin + MCP tools  
Version: v0.1 (test-only first, optimize/tournament next)

## 1) Product goal
Deliver the same “Prompt Lab” harness you’re building in Codex, but as a **Claude Cowork plugin**:
- Notion is the **registry + pointers** (repo-first source of truth).
- Deterministic invariants run **before** any rubric judging.
- Cowork provides a clean UX via `/promptlab:*` commands and subagents.
- Execution + persistence happen via MCP tools, including a local “prompt-lab-runner” server.

## 2) Why Cowork needs an MCP runner
Claude Cowork plugins are file-based (commands/skills/agents + `.mcp.json`). Your harness needs:
- file I/O to a local artifacts folder
- deterministic invariant checks
- versioning + changelogs
- Notion registry read/write
Therefore:
- The plugin defines workflows (skills/commands/agents)
- MCP servers execute work (Notion MCP + prompt-lab-runner MCP)

## 3) Scope (v0.1)
### Included
- Commands:
  - `/promptlab:test [Prompt ID] [suite_id]`
  - `/promptlab:sync-notion` (scan registry and materialize to local artifacts)
  - `/promptlab:writeback [Prompt ID] [run_id]`
- Skills for:
  - PromptSpec Builder (clarifiers → PromptSpec)
  - Prompt Linter
  - Test Suite Builder
  - Evidence/Versioning (repo-first)
- Agents:
  - variant-author-a/b/c (defined now; used in v0.2 tournament)
  - judge-1/judge-2 (defined now; used in v0.2 rubric scoring)
- MCP config for:
  - Notion MCP (remote)
  - prompt-lab-runner MCP (local command)

### Excluded (v0.1)
- Tournament optimization rounds (A/B/C → top2 → refine)
- LLM rubric scoring (kept as TODO; rules-only scoring in v0.1)
- Automated scheduling inside Cowork (keep as manual commands first)

## 4) User experience
### Test-only
1) User runs: `/promptlab:test sample-transform default`
2) Claude:
   - pulls prompt record from Notion (optional) or uses local artifact mirror
   - calls `prompt-lab-runner.run_test_only(prompt_id, suite_id)`
   - receives scores + run artifact pointers
   - calls Notion MCP to write back registry fields and create version row
3) Claude posts a short summary + pointers to artifacts.

### Sync + batch
1) `/promptlab:sync-notion`
2) Claude queries Prompt Registry and materializes active prompts into local artifacts folder.

## 5) Acceptance criteria (v0.1)
- Plugin installs and shows `/promptlab:*` commands.
- `.mcp.json` registers Notion + prompt-lab-runner MCP servers.
- Running `/promptlab:test` produces:
  - run manifest, scores, report, per-case artifacts in local artifacts dir
  - Notion writeback: Last Run, Last Score, Confidence, Report Link, Run ID (Last)
  - Notion Prompt Version row created idempotently by Run ID

## 6) Dependencies / configuration
- Notion MCP connected in Cowork.
- Local artifacts directory: `~/prompt-lab-artifacts` (default).
- Runner MCP must have access to the same artifacts folder.

## 7) Roadmap
- v0.2: add A/B/C variant generation + tournament selection + judge rubrics
- v0.3: regression automation (nightly) via external scheduler (launchd/cron) calling runner MCP or CLI
