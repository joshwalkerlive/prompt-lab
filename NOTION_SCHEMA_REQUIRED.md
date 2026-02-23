# Notion Schema (Required Fields)
Date: 2026-02-22 (updated for v0.2)

## Prompt Registry

| Field | Type | Description |
|---|---|---|
| Name | title | Display name of the prompt |
| Prompt ID | rich_text | Unique identifier (e.g., `meeting-notes-extractor`) |
| Status | select | `active` · `draft` · `archived` |
| Task Type | select | `Transform` · `Extract` · `Plan` |
| Current Version | rich_text | Current SemVer string (e.g., `1.2.0`) |
| Last Run | date | Timestamp of most recent test run |
| Last Score | number | Score from most recent test (0–100 for v0.1, 0.0–1.0 for tournament) |
| Confidence | select | `high` · `medium` · `low` · `N/A` |
| Report Link | url | Link to latest run report |
| Run ID (Last) | rich_text | Most recent run identifier |
| Needs Test | checkbox | Flag for prompts needing re-test |
| Sessions (relation) | relation | Reverse relation to Optimization Sessions *(v0.2)* |
| Last Optimized | date | When the last tournament completed *(v0.2)* |
| Optimization Count | number | How many tournament sessions have been run *(v0.2)* |

## Prompt Versions

| Field | Type | Description |
|---|---|---|
| Name | title | Auto-generated: `{Prompt Name} v{version}` |
| Prompt (Registry) | relation | Links to parent Prompt Registry row |
| Version | rich_text | SemVer string |
| Run ID | rich_text | Idempotency key — prevents duplicate rows |
| Score | number | Test score for this version |
| Confidence | select | `high` · `medium` · `low` · `N/A` |
| Report Link | url | Link to run report |
| Prompt Text | rich_text | Full prompt text snapshot |
| Date | date | When this version was created |
| Diff Summary | rich_text | Human-readable changelog |
| Session (relation) | relation | Links to the Optimization Session that produced this version *(v0.2)* |
| Version Type | select | `manual` · `tournament` — distinguishes human edits from automated optimization *(v0.2)* |

## Optimization Sessions *(v0.2 — new database)*

A dedicated database tracking multi-round tournament optimization runs. Each row is a single-page dashboard for one complete tournament.

Relationship chain: `Prompt Registry (1) ←→ (N) Optimization Sessions ←→ (N) Prompt Versions`

### Core Identity (8 fields)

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

### Round 1 — Variant Generation & Selection (13 fields)

| Field | Type | Description |
|---|---|---|
| Prompt Concept | rich_text | The starting prompt text fed into R1 |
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
| R1 Selection Rationale | rich_text | Why these two were chosen |

### Round 2 — Refinement & Merge (7 fields)

| Field | Type | Description |
|---|---|---|
| R2 Prompt | rich_text | The merged prompt entering R2 (synthesized from R1 winners) |
| R2-vA | rich_text | Refinement variant A |
| R2-vA Score | number | Refinement A score (0.0–1.0) |
| R2-vA Run ID | rich_text | Run ID for R2-vA test |
| R2-vB | rich_text | Refinement variant B |
| R2-vB Score | number | Refinement B score (0.0–1.0) |
| R2-vB Run ID | rich_text | Run ID for R2-vB test |

### Round 3 — QA & Final (7 fields)

| Field | Type | Description |
|---|---|---|
| R3QA Candidate | rich_text | The merged prompt entering R3 |
| R3 QA Report | rich_text | Consultant expert QA findings |
| R3 QA Score | number | QA confidence score (0.0–1.0) |
| R3 Test Run ID | rich_text | Run ID for final validation test |
| R3 Test Score | number | Final test score (0.0–1.0) |
| Optimized Prompt | rich_text | The final optimized prompt text |
| Final Summary | rich_text | Human-readable summary of all changes |

### Metadata (3 fields)

| Field | Type | Description |
|---|---|---|
| Total Improvement | number | `R3 Test Score - baseline score` (can be negative) |
| Rounds Completed | number | 0–3, for recoverability |
| Error Log | rich_text | If Status=failed, contains error details |

**Total: 38 fields** (8 core + 13 R1 + 7 R2 + 7 R3 + 3 metadata)
