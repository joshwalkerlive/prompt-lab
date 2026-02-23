# Tournament Schema & Data Model — Prompt Lab v0.2
Date: 2026-02-22

## 1) Architecture Decision: New Database vs Extended Fields

**Decision: Add a third Notion database — "Optimization Sessions".**

Rationale:
- The existing Prompt Registry stores prompt metadata and pointers. Adding 15+ rich-text fields for tournament artifacts would bloat it.
- The existing Prompt Versions stores per-version snapshots. Tournament rounds are a different concept — they track a multi-step optimization *process*, not a single version.
- A dedicated database keeps concerns separated: Registry = catalog, Versions = changelog, Sessions = optimization runs.
- The Session page acts as a single-page dashboard for one complete tournament run, matching the PRD requirement of "each optimization session stored as a single Notion page."

Relationship chain:
```
Prompt Registry (1) ←→ (N) Optimization Sessions ←→ (N) Prompt Versions
```

Each completed tournament session produces exactly one new Prompt Version row.

---

## 2) Optimization Sessions — Notion Database Schema

### Core Identity Fields

| Field | Type | Description |
|---|---|---|
| Name | title | Auto-generated: `{Prompt Name} — Session {YYYYMMDD-HHMMSS}` |
| Session ID | rich_text | Unique key: `sess-{prompt_id}-{timestamp}` |
| Prompt (Registry) | relation | Links to parent Prompt Registry row |
| Status | select | `initializing` · `r1_generating` · `r1_scoring` · `r1_selecting` · `r2_generating` · `r2_scoring` · `r2_merging` · `r3_qa` · `r3_testing` · `completed` · `failed` |
| Started At | date | Session start timestamp |
| Completed At | date | Session end timestamp (null until done) |
| Base Version | rich_text | The version string this session started from (e.g., `1.2.0`) |
| Result Version | rich_text | The version string produced (e.g., `2.0.0`), null until completed |

### Round 1 Fields — Variant Generation & Selection

| Field | Type | Description |
|---|---|---|
| Prompt Concept | rich_text | The starting prompt text fed into R1 (snapshot of the base prompt) |
| R1-vA | rich_text | Variant A output (from variant-author-a) |
| R1-vA Score | number | Variant A tournament score (0.0–1.0) |
| R1-vA Run ID | rich_text | Run ID for vA test execution |
| R1-vB | rich_text | Variant B output (from variant-author-b) |
| R1-vB Score | number | Variant B tournament score (0.0–1.0) |
| R1-vB Run ID | rich_text | Run ID for vB test execution |
| R1-vC | rich_text | Variant C output (from variant-author-c) |
| R1-vC Score | number | Variant C tournament score (0.0–1.0) |
| R1-vC Run ID | rich_text | Run ID for vC test execution |
| R1 Winner 1 | select | `vA` · `vB` · `vC` — first winner |
| R1 Winner 2 | select | `vA` · `vB` · `vC` — second winner |
| R1 Selection Rationale | rich_text | Why these two were chosen (judge consensus notes) |

### Round 2 Fields — Refinement & Merge

| Field | Type | Description |
|---|---|---|
| R2 Prompt | rich_text | The merged/refined prompt entering R2 (synthesized from R1 winners) |
| R2-vA | rich_text | Refinement variant A |
| R2-vA Score | number | Refinement A score (0.0–1.0) |
| R2-vA Run ID | rich_text | Run ID for R2-vA test |
| R2-vB | rich_text | Refinement variant B |
| R2-vB Score | number | Refinement B score (0.0–1.0) |
| R2-vB Run ID | rich_text | Run ID for R2-vB test |
| R3QA Candidate | rich_text | The merged prompt entering R3 (best of R2-vA/vB integrated) |

### Round 3 Fields — Consultant QA & Final

| Field | Type | Description |
|---|---|---|
| R3 QA Report | rich_text | Consultant expert QA agent findings |
| R3 QA Score | number | QA confidence score (0.0–1.0) |
| R3 Test Run ID | rich_text | Run ID for final validation test |
| R3 Test Score | number | Final test score (0.0–1.0) |
| Optimized Prompt | rich_text | The final optimized prompt text |
| Final Summary | rich_text | Human-readable summary of all changes made across 3 rounds |

### Metadata

| Field | Type | Description |
|---|---|---|
| Total Improvement | number | `R3 Test Score - baseline score` (can be negative) |
| Rounds Completed | number | 0–3, for recoverability |
| Error Log | rich_text | If Status=failed, contains error details |
| Artifacts Dir | rich_text | Local path to session artifacts folder |

**Total: 37 fields** (8 core + 13 R1 + 7 R2 + 6 R3 + 3 metadata)

---

## 3) Changes to Existing Tables

### Prompt Registry — New Fields

| Field | Type | Description |
|---|---|---|
| Sessions (relation) | relation | Reverse relation to Optimization Sessions |
| Last Optimized | date | When the last tournament completed |
| Optimization Count | number | How many tournament sessions have been run |

### Prompt Versions — New Fields

| Field | Type | Description |
|---|---|---|
| Session (relation) | relation | Links to the Optimization Session that produced this version |
| Version Type | select | `manual` · `tournament` — distinguishes human edits from automated optimization |

---

## 4) Session Artifacts Directory Structure

```
~/prompt-lab-artifacts/
  sessions/
    sess-{prompt_id}-{timestamp}/
      manifest.json              # Session metadata, status, pointers
      r1/
        variant-a/
          prompt.md              # Generated variant text
          run/                   # Test run artifacts (scores, report, per-case)
        variant-b/
          prompt.md
          run/
        variant-c/
          prompt.md
          run/
        selection.json           # Winner indices + rationale
      r2/
        base-prompt.md           # R2 Prompt (merged from R1 winners)
        variant-a/
          prompt.md
          run/
        variant-b/
          prompt.md
          run/
        merged.md                # R3QA Candidate
      r3/
        qa-report.md             # Consultant QA findings
        qa-score.json            # QA scoring breakdown
        final-test/
          run/                   # Final validation run
        optimized-prompt.md      # Final output
        summary.md               # Human-readable changelog
```

---

## 5) MCP Contract Extensions (v0.2)

New tools needed beyond the v0.1 contract:

### `tournament/create_session`
```
Input:
  - prompt_id: string
  - base_version: string (optional, defaults to current)
Output:
  - session_id: string
  - session_dir: string
  - notion_page_id: string
  - notion_page_url: string
```
Creates the Optimization Session Notion page + local artifacts directory.

### `tournament/update_round`
```
Input:
  - session_id: string
  - round: "r1" | "r2" | "r3"
  - fields: Record<string, any>  # key-value pairs matching Notion field names
Output:
  - success: boolean
  - updated_fields: string[]
```
Writes round checkpoint data to Notion. Used after each sub-step.

### `tournament/read_session`
```
Input:
  - session_id: string
Output:
  - status: string
  - rounds_completed: number
  - all field values (full session state)
  - notion_page_url: string
```
Reads current session state for recovery or reporting.

### `tournament/finalize_session`
```
Input:
  - session_id: string
  - optimized_prompt: string
  - final_summary: string
  - final_score: number
Output:
  - version_string: string (new SemVer)
  - version_page_id: string
  - registry_updated: boolean
  - notion_page_url: string
```
Marks session complete, creates Prompt Version row, updates Registry.

---

## 6) Notion MCP vs Direct API

**Recommendation: Use Notion MCP (already configured) as primary, with direct API as fallback guidance.**

Reasons:
- Notion MCP is already configured in `.mcp.json` and connected in Cowork
- MCP handles auth, rate limiting, and connection management
- The Notion MCP tools available (`notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-search`, `notion-create-database`) cover all CRUD operations needed
- For database creation specifically, `notion-create-database` handles schema definition
- For page creation within a database, `notion-create-pages` with `data_source_id` parent works

The `prompt-lab-runner` MCP server should use Notion MCP indirectly (through the orchestrating agent) rather than making its own Notion API calls. This keeps the runner focused on file I/O and test execution, while Notion writes are handled by the primary agent via Notion MCP tools.

Architecture:
```
Primary Agent (orchestrator)
  ├── Notion MCP ← all Notion reads/writes
  ├── prompt-lab-runner MCP ← file I/O, test execution
  └── Sub-agents (variant authors, judges, adversary, QA consultant)
       └── Read-only access to artifacts via prompt-lab-runner
```

---

## 7) State Machine & Recovery

Session status transitions:
```
initializing
  → r1_generating    (3 variants being created)
  → r1_scoring       (3 variants being tested)
  → r1_selecting     (judges picking top 2)
  → r2_generating    (2 refinements being created)
  → r2_scoring       (2 refinements being tested)
  → r2_merging       (best refinement → R3QA candidate)
  → r3_qa            (consultant QA running)
  → r3_testing       (final validation test)
  → completed        (all done, version created)

Any state → failed (on unrecoverable error)
```

Recovery: On resume, read session status from Notion, check `rounds_completed`, and resume from the next incomplete step. Each state transition writes to Notion before proceeding, ensuring no work is lost.

---

## 8) Round 3 QA Consultant Agent (New)

A new agent is needed: `agents/tournament-qa-consultant.md`

Role: Independent expert reviewer who has NOT seen the tournament process. Given only the R3QA candidate prompt and the original PromptSpec, they evaluate:
1. Does the prompt fully satisfy the PromptSpec objective?
2. Are there any regressions from the original prompt?
3. Are edge cases handled?
4. Is the refusal/uncertainty behavior correct?
5. Are there any contradictions or ambiguities introduced?

Output: QA report (findings + recommendations) + confidence score + optionally a revised prompt if issues found.

Model: claude-opus-4-6 (higher capability for independent review)
Color: cyan
Tools: Read (artifacts only, no write access)
