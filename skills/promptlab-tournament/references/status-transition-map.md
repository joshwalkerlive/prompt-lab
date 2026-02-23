# Status Transition Map — Tournament Optimization

Maps each tournament step to the Notion status update and field writes required.

## Status Flow

```
initializing → r1_generating → r1_scoring → r1_selecting
  → r2_generating → r2_scoring → r2_merging
  → r3_qa → r3_testing → completed
                                 ↘ failed (from any state)
```

## Step 0 — Initialize Session

**Status**: `initializing`
**Trigger**: Tournament command invoked
**Fields written (7)**:

| Field | Value | Type |
|---|---|---|
| Name | `{Prompt Name} — Session {YYYYMMDD-HHMMSS}` | title |
| Session ID | `sess-{prompt_id}-{timestamp}` | rich_text |
| Prompt (Registry) | relation to registry row | relation |
| Status | `initializing` | select |
| Started At | current ISO timestamp | date |
| Base Version | current version from registry (e.g., `1.2.0`) | rich_text |
| Prompt Concept | full current prompt text | rich_text |

**Operation**: `notion-create-pages` (creates the Optimization Session page)

---

## Step 1 — Round 1: Variant Generation

**Status**: `r1_generating`
**Trigger**: All 3 variant author sub-agents launched
**Fields written (1)**:

| Field | Value |
|---|---|
| Status | `r1_generating` |

**Operation**: `notion-update-page` (status only)

**On completion** (all 3 variants returned):

| Field | Value |
|---|---|
| R1-vA | variant A prompt text |
| R1-vB | variant B prompt text |
| R1-vC | variant C prompt text |

**Operation**: `notion-update-page` (batch write variant texts)

---

## Step 2 — Round 1: Scoring

**Status**: `r1_scoring`
**Trigger**: Variant generation complete, scoring started
**Fields written (1 + 6 on completion)**:

Status update:

| Field | Value |
|---|---|
| Status | `r1_scoring` |

On scoring completion:

| Field | Value |
|---|---|
| R1-vA Score | 0.0–1.0 |
| R1-vA Run ID | run identifier string |
| R1-vB Score | 0.0–1.0 |
| R1-vB Run ID | run identifier string |
| R1-vC Score | 0.0–1.0 |
| R1-vC Run ID | run identifier string |

**Operation**: `notion-update-page` (2 calls: status, then scores)

---

## Step 3 — Round 1: Selection

**Status**: `r1_selecting`
**Trigger**: All R1 scores computed
**Fields written (4)**:

| Field | Value |
|---|---|
| Status | `r1_selecting` |
| R1 Winner 1 | `vA` or `vB` or `vC` |
| R1 Winner 2 | `vA` or `vB` or `vC` |
| R1 Selection Rationale | explanation text |

**Operation**: `notion-update-page` (single batch)

---

## Step 4 — Round 2: Merge & Generate Refinements

**Status**: `r2_generating`
**Trigger**: R1 selection complete
**Fields written (1 + 3 on completion)**:

Status update:

| Field | Value |
|---|---|
| Status | `r2_generating` |

On completion:

| Field | Value |
|---|---|
| R2 Prompt | merged R2 base prompt text |
| R2-vA | refinement variant A text |
| R2-vB | refinement variant B text |

**Operation**: `notion-update-page` (2 calls: status, then prompts)

---

## Step 5 — Round 2: Scoring & Merge to R3 Candidate

**Status**: `r2_scoring` → `r2_merging`
**Trigger**: R2 refinement variants generated

Scoring phase:

| Field | Value |
|---|---|
| Status | `r2_scoring` |
| R2-vA Score | 0.0–1.0 |
| R2-vA Run ID | run identifier |
| R2-vB Score | 0.0–1.0 |
| R2-vB Run ID | run identifier |

Merge phase:

| Field | Value |
|---|---|
| Status | `r2_merging` |
| R3QA Candidate | selected/merged prompt for R3 |

**Operation**: `notion-update-page` (3 calls: status r2_scoring, scores, then status r2_merging + R3QA candidate)

---

## Step 6 — Round 3: QA Consultant Review

**Status**: `r3_qa`
**Trigger**: R3QA candidate ready
**Fields written (1 + 2 on completion)**:

Status update:

| Field | Value |
|---|---|
| Status | `r3_qa` |

On QA completion:

| Field | Value |
|---|---|
| R3 QA Report | full QA report text (narrative + JSON) |
| R3 QA Score | 0.0–1.0 confidence score |

**Operation**: `notion-update-page` (1 call, batched — status + QA results together)

**REJECT verdict**: Jump to failure handling (see below).

---

## Step 7 — Round 3: Final Validation Test

**Status**: `r3_testing`
**Trigger**: QA verdict is APPROVE or REVISE
**Fields written (1 + 2 on completion)**:

Status update:

| Field | Value |
|---|---|
| Status | `r3_testing` |

On test completion:

| Field | Value |
|---|---|
| R3 Test Run ID | run identifier |
| R3 Test Score | 0.0–1.0 |

**Operation**: `notion-update-page` (1 call, batched — status + test results together)

---

## Step 8 — Finalize

**Status**: `completed`
**Trigger**: Final test complete
**Fields written (7 on session + version row + registry update)**:

Session page update:

| Field | Value |
|---|---|
| Status | `completed` |
| Optimized Prompt | final prompt text |
| Final Summary | human-readable changelog |
| Result Version | new SemVer string |
| Completed At | current ISO timestamp |
| Total Improvement | R3 Test Score − baseline score |
| Rounds Completed | `3` |

**Operation**: `notion-update-page` (single batch)

Then create Prompt Version row:

| Field | Value |
|---|---|
| Name | `{Prompt Name} v{version}` |
| Prompt (Registry) | relation to registry row |
| Version | new SemVer string |
| Run ID | session_id |
| Score | R3 Test Score |
| Prompt Text | optimized prompt |
| Diff Summary | final summary |
| Session (relation) | relation to this session |
| Version Type | `tournament` |
| Date | current ISO timestamp |

**Operation**: `notion-create-pages` (Prompt Versions database)

Then update Prompt Registry row:

| Field | Value |
|---|---|
| Current Version | new SemVer string |
| Last Score | R3 Test Score |
| Last Optimized | current ISO timestamp |
| Optimization Count | previous + 1 |
| Sessions (relation) | append this session |

**Operation**: `notion-update-page` (Registry row)

---

## Failure Handling

**Status**: `failed`
**Trigger**: Unrecoverable error at any step, or QA REJECT verdict

| Field | Value |
|---|---|
| Status | `failed` |
| Error Log | error message or QA REJECT report |
| Rounds Completed | number of rounds completed before failure (0–2) |

**Operation**: `notion-update-page`

---

## Field Write Summary

| Step | Status | Fields Written | Notion Operations |
|---|---|---|---|
| 0 — Init | `initializing` | 7 | 1 create |
| 1 — R1 Gen | `r1_generating` | 1 + 3 | 2 updates |
| 2 — R1 Score | `r1_scoring` | 1 + 6 | 2 updates |
| 3 — R1 Select | `r1_selecting` | 4 | 1 update |
| 4 — R2 Gen | `r2_generating` | 1 + 3 | 2 updates |
| 5 — R2 Score | `r2_scoring` → `r2_merging` | 6 | 3 updates |
| 6 — R3 QA | `r3_qa` | 1 + 2 | 2 updates |
| 7 — R3 Test | `r3_testing` | 1 + 2 | 2 updates |
| 8 — Finalize | `completed` | 7 + 10 + 5 | 1 update + 1 create + 1 update |

**Total**: 1 page create + ~14 page updates + 1 version row create + 1 registry update = ~17 Notion operations per tournament
