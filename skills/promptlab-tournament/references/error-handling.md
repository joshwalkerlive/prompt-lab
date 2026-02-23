# Error Handling & Idempotency — Tournament Optimization

Reference for retry logic, failure modes, idempotency patterns, and session recovery.

## Retry Policy

### Sub-agent failures

All sub-agent calls (variant authors, judges, QA consultant) follow the same retry pattern:

1. **First attempt** — call the sub-agent via Task tool
2. **On failure** — wait 2 seconds, retry once with the same parameters
3. **On second failure** — capture the error message, mark the step as failed

```
attempt 1 → success → continue
attempt 1 → failure → wait 2s → attempt 2 → success → continue
attempt 1 → failure → wait 2s → attempt 2 → failure → record error → fail session
```

**Critical rule for R1**: All 3 variants must complete for fair comparison. If any single variant author fails after retry, the entire R1 round fails. Do not proceed with only 2 variants.

**R2 refinement**: Both refinement variants (R2-vA, R2-vB) must complete. If one fails after retry, R2 fails.

**R3 QA**: Single agent. If QA consultant fails after retry, R3 fails.

### Test execution failures

Distinguish between two failure types:

| Type | Detection | Action |
|---|---|---|
| **Infrastructure error** | Runner tool returns error/timeout, no score | Retry once. On second failure, fail session. |
| **Prompt error** | Runner returns score = 0.0 or very low | Record the score as-is. This is valid data — the variant is bad, not broken. |

### Notion write failures

Notion writes are **checkpoints, not gates**. The tournament can continue even if a Notion write fails.

1. **On Notion write failure** — log the error locally (to session artifacts directory)
2. **Continue the tournament** — do not abort
3. **Retry the write at the next checkpoint** — batch the failed fields with the next write
4. **On finalization failure** — this IS a gate. Retry the finalization write 3 times. If all 3 fail, mark session as failed with error log noting "finalization write failed — prompt is optimized but not persisted to Notion."

Local artifact files serve as the source of truth. Notion is the dashboard view.

---

## Idempotency Patterns

All tournament operations must be safe to re-run without creating duplicates.

### Session creation (Step 0)

Before creating a new Optimization Session page:

```
1. Search Notion for existing page where "Session ID" = sess-{prompt_id}-{timestamp}
2. If found → reuse existing page, do NOT create a new one
3. If not found → create new page
```

Search query:
```
notion-search({ query: "sess-{prompt_id}-{timestamp}", query_type: "internal" })
```

Then verify the result has the correct `Session ID` field value (search is fuzzy, so confirm exact match).

### Version row creation (Step 8b)

Before creating a Prompt Version row:

```
1. Search Notion for existing version row where "Run ID" = session_id
2. If found → update existing row instead of creating new one
3. If not found → create new row
```

### Registry update (Step 8c)

Registry updates are naturally idempotent — writing the same values again produces the same result. No dedup needed.

### Notion update_properties calls

All `notion-update-page` calls with `update_properties` command are idempotent by nature — setting the same field to the same value is a no-op.

---

## Per-Step Failure Modes

### Step 0 — Initialize

| Failure | Recovery |
|---|---|
| Notion create fails | Retry once. If still fails, abort — can't track session without a page. |
| Registry row not found | Abort — prompt must exist in registry before optimization. |
| Prompt has no test suite | Abort — testing is required for scoring. |

### Step 1 — R1 Variant Generation

| Failure | Recovery |
|---|---|
| variant-author-a fails | Retry once. On second failure, abort R1. |
| variant-author-b fails | Retry once. On second failure, abort R1. |
| variant-author-c fails | Retry once. On second failure, abort R1. |
| All 3 succeed but Notion write fails | Log locally, continue to scoring. Write variant texts at next checkpoint. |

### Step 2 — R1 Scoring

| Failure | Recovery |
|---|---|
| Test runner fails for one variant | Retry once. On second failure, record score as null and note in error log. If 2+ variants have null scores, abort. |
| Judge agent fails | Retry once. On second failure, use single-judge score (degraded confidence). |
| All scores are 0.0 | Valid result — all variants are bad. Abort tournament with note "all R1 variants scored 0.0 — prompt concept may need manual revision." |

### Step 3 — R1 Selection

| Failure | Recovery |
|---|---|
| Top 2 scores are tied | Select both tied variants. If all 3 are tied, select vA and vC (max diversity). |
| Only 1 variant has a non-null score | Abort — need at least 2 scorable variants for tournament. |

### Step 4 — R2 Merge & Generate

| Failure | Recovery |
|---|---|
| Merge logic produces empty prompt | Abort — merge failed. Log the two input prompts for debugging. |
| Refinement variant author fails | Retry once. On second failure, use the R2 merged base as the sole R2 candidate. |

### Step 5 — R2 Scoring

| Failure | Recovery |
|---|---|
| Both R2 variants score below R1 best | Valid result. Use R2 merged base as R3QA candidate instead. Note regression in summary. |
| Test runner fails | Same as R1 scoring failure handling. |

### Step 6 — R3 QA

| Failure | Recovery |
|---|---|
| QA consultant returns REJECT | Mark session as failed. Write QA report to Error Log. Do NOT proceed to testing. |
| QA consultant returns REVISE | Apply suggested revisions, re-run QA once. If second review is REJECT, fail. |
| QA consultant fails/times out | Retry once. On second failure, skip QA and proceed to testing with a note "QA skipped — consultant unavailable." |

### Step 7 — R3 Final Test

| Failure | Recovery |
|---|---|
| Test runner fails | Retry once. On second failure, fail session. Final test is required. |
| Score is lower than baseline | Valid result. Proceed to finalization but flag in summary: "WARNING: optimized prompt scored lower than baseline." Let the user decide whether to deploy. |

### Step 8 — Finalize

| Failure | Recovery |
|---|---|
| Session page update fails | Retry 3 times. On failure, save all data to local artifacts and instruct user to manually update Notion. |
| Version row creation fails | Retry 3 times. Same fallback as above. |
| Registry update fails | Retry 3 times. Same fallback as above. |

---

## Session Recovery

### Resume flow

When `--resume <session-id>` is passed:

```
1. Fetch session page from Notion by Session ID
2. Read current Status and Rounds Completed
3. Determine resume point from status-to-step mapping
4. Re-read any completed round data (variant texts, scores) from Notion
5. Continue from the next incomplete step
```

### Status-to-resume mapping

| Current Status | Resume From | Prerequisite Data Needed |
|---|---|---|
| `initializing` | Step 1 (R1 generation) | Prompt Concept from session page |
| `r1_generating` | Step 1 (retry R1 generation) | Check which variants are already written |
| `r1_scoring` | Step 2 (retry R1 scoring) | R1 variant texts, check which scores exist |
| `r1_selecting` | Step 3 (R1 selection already done, continue to R2) | R1 scores, winners |
| `r2_generating` | Step 4 (retry R2 generation) | R1 winners, check R2 Prompt field |
| `r2_scoring` | Step 5 (retry R2 scoring) | R2 variant texts, check which scores exist |
| `r2_merging` | Step 5b (R3QA candidate selection) | R2 scores, check R3QA Candidate field |
| `r3_qa` | Step 6 (retry QA) | R3QA Candidate text |
| `r3_testing` | Step 7 (retry final test) | R3QA Candidate or Optimized Prompt |
| `completed` | No resume needed | Session already done |
| `failed` | Read Error Log, determine last good state, resume from there | Varies by failure point |

### Partial state detection

When resuming mid-step, check for partial writes:

- **R1 generation**: Check which of R1-vA, R1-vB, R1-vC are non-empty. Only re-generate missing variants.
- **R1 scoring**: Check which of R1-vA Score, R1-vB Score, R1-vC Score are non-null. Only re-score missing variants.
- **R2 generation**: Check if R2 Prompt exists. If yes, check R2-vA and R2-vB. Only re-generate missing.
- **R2 scoring**: Same pattern as R1 scoring.

This allows recovery from partial failures without re-doing completed work.

---

## Error Log Format

The `Error Log` field uses a structured format for parseable error reporting:

```
[{timestamp}] {step_name} — {error_type}: {message}
  Context: {relevant_details}
  Recovery: {action_taken}
```

Example:
```
[2026-02-22T14:35:12Z] r1_generating — AGENT_TIMEOUT: variant-author-a timed out after 120s
  Context: Prompt concept length: 2,847 chars. Retry 1 of 1.
  Recovery: Retried once, second attempt also timed out. Session aborted.

[2026-02-22T14:35:12Z] r1_generating — PARTIAL_SUCCESS: variant-author-b completed (score: 0.78), variant-author-c completed (score: 0.85)
  Context: 2 of 3 variants completed successfully.
  Recovery: Tournament requires all 3 variants. Session marked as failed.
```

---

## Local Artifact Fallback

If Notion writes fail during finalization, all session data is saved locally:

```
{session_dir}/
  fallback/
    session-state.json       # Full session state (all field values)
    optimized-prompt.md      # Final prompt text
    version-row.json         # Prepared version row payload
    registry-patch.json      # Prepared registry update payload
    error-log.txt            # Full error log
```

The user can manually apply these to Notion, or re-run finalization with `--resume`.
