---
name: promptlab-tournament
description: >
  Run a 3-round prompt optimization tournament for a given Prompt ID.
  Round 1: Generate 3 variants, test all, select top 2.
  Round 2: Generate 2 refinements from merged winners, test, merge best into R3 candidate.
  Round 3: Independent QA consultant review, final validation test, produce optimized prompt.
  Results are written to Notion at each checkpoint for recoverability.
allowed-tools:
  - Task
  - Read
  - Write
  - Bash
  - Glob
  - Grep
  - TodoWrite
  - WebFetch
  - mcp__a0493cec-1061-4c2d-9026-c997bebb664f__notion-fetch
  - mcp__a0493cec-1061-4c2d-9026-c997bebb664f__notion-search
  - mcp__a0493cec-1061-4c2d-9026-c997bebb664f__notion-create-pages
  - mcp__a0493cec-1061-4c2d-9026-c997bebb664f__notion-update-page
  - mcp__a0493cec-1061-4c2d-9026-c997bebb664f__notion-create-database
---

# Tournament Optimization — `/promptlab:tournament <prompt-id> [suite_id]`

Run a full 3-round prompt optimization tournament.

## Arguments

- `prompt-id` (required): The Prompt ID from the registry (e.g., `meeting-notes-extractor`)
- `suite_id` (optional, default: `default`): Which test suite to use for scoring

## Prerequisites

Before running, verify:
1. The prompt exists in the local artifacts directory OR Notion registry
2. A valid `PromptSpec.json` exists for the prompt
3. At least one test suite exists with ≥ 3 cases
4. The Notion MCP is connected

## Workflow

### Step 0 — Initialize session

1. Generate session ID: `sess-{prompt_id}-{YYYYMMDD-HHMMSS}`
2. Create local artifacts directory: `$PROMPT_LAB_ARTIFACTS_DIR/sessions/{session_id}/`
3. Read the current prompt text (the "Prompt Concept")
4. Read the PromptSpec and test suite
5. Run the linter on the PromptSpec (abort if errors)
6. Create the Optimization Session page in Notion with:
   - Name: `{Prompt Name} — Session {YYYYMMDD-HHMMSS}`
   - Session ID, Prompt (Registry) relation, Status: `initializing`
   - Prompt Concept: current prompt text
   - Started At: now
   - Base Version: current version from registry
7. Record the Notion page URL for final return

### Step 1 — Round 1: Variant Generation

Update Notion status → `r1_generating`

Launch 3 variant author sub-agents **in parallel** using the Task tool:

```
Task(variant-author-a): Generate Variant A from the Prompt Concept + PromptSpec
Task(variant-author-b): Generate Variant B from the Prompt Concept + PromptSpec
Task(variant-author-c): Generate Variant C from the Prompt Concept + PromptSpec
```

Each agent writes:
- `r1/variant-{a|b|c}/variant_prompt.md`
- `r1/variant-{a|b|c}/diff_summary.md`

Wait for all 3 to complete.

### Step 2 — Round 1: Scoring

Update Notion status → `r1_scoring`

For each variant (a, b, c), run the test suite:
1. Substitute the variant prompt as the system prompt
2. Execute all test cases in the suite
3. For each test case output, run **both judges in parallel**:
   - Task(prompt-judge-1): Score for correctness/compliance
   - Task(prompt-judge-2): Score for clarity/completeness
4. Compute consensus score: `final_case_score = (judge1.total_score + judge2.total_score) / 2`
5. Aggregate across all cases: `variant_score = mean(final_case_scores)`

Write scores to:
- `r1/variant-{a|b|c}/run/scores.json`
- Notion: R1-v{A|B|C} Score, R1-v{A|B|C} Run ID

### Step 3 — Round 1: Selection

Update Notion status → `r1_selecting`

1. Rank variants by score (descending)
2. Select top 2 as R1 winners
3. If tie: prefer the variant with fewer invariant failures; if still tied, prefer variant-a > variant-b > variant-c (deterministic tiebreak)
4. Write selection to:
   - `r1/selection.json` — winner indices, scores, rationale
   - Notion: R1 Winner 1, R1 Winner 2, R1 Selection Rationale

### Step 4 — Round 2: Merge & Generate Refinements

Update Notion status → `r2_generating`

1. **Merge R1 winners** into R2 base prompt:
   - Read both winning variant prompts and their diff summaries
   - Synthesize: take the strongest changes from each, resolve any conflicts
   - The merge should preserve the best mutation from each winner
   - Write merged prompt to `r2/base-prompt.md`
   - Write to Notion: R2 Prompt

2. **Generate 2 refinement variants** in parallel:
   - Reuse 2 of the 3 variant authors (the ones whose variants scored highest, or author-a + author-b as default)
   - Each refines the R2 base prompt (not the original Prompt Concept)
   - Write to `r2/variant-{a|b}/variant_prompt.md` and `diff_summary.md`

### Step 5 — Round 2: Scoring & Merge to R3 Candidate

Update Notion status → `r2_scoring`

1. Score both R2 variants using the same dual-judge process as Step 2
2. Write scores to Notion: R2-v{A|B} Score, R2-v{A|B} Run ID

Update Notion status → `r2_merging`

3. Select the higher-scoring R2 variant
4. If the winner outscores the R2 base prompt, use the winner as R3QA candidate
5. If both R2 variants score lower than R2 base, use R2 base as R3QA candidate (refinement didn't help)
6. Write to `r2/merged.md` and Notion: R3QA Candidate

### Step 6 — Round 3: QA Consultant Review

Update Notion status → `r3_qa`

Launch the QA consultant agent:

```
Task(tournament-qa-consultant):
  - R3QA candidate prompt (from r2/merged.md)
  - PromptSpec (from artifacts)
  - Original Prompt Concept (from session)
```

The consultant produces:
- QA report with verdict: APPROVE, REVISE, or REJECT
- If REVISE: a corrected prompt

Handle verdicts:
- **APPROVE**: Use R3QA candidate as-is for final testing
- **REVISE**: Use the consultant's revised prompt for final testing
- **REJECT**: Mark session as failed with the QA report, write to Notion, stop

Write QA report to:
- `r3/qa-report.md`
- `r3/qa-score.json`
- Notion: R3 QA Report, R3 QA Score

### Step 7 — Round 3: Final Validation Test

Update Notion status → `r3_testing`

1. Run the full test suite against the final prompt (approved or revised)
2. Score with dual judges (same as Steps 2/5)
3. Compare final score against:
   - Original Prompt Concept score (run at start or from registry)
   - Best R1 variant score
   - Best R2 variant score
4. Write to:
   - `r3/final-test/run/` — full test artifacts
   - `r3/optimized-prompt.md` — the final prompt text
   - Notion: R3 Test Run ID, R3 Test Score, Optimized Prompt

### Step 8 — Finalize

Update Notion status → `completed`

1. Compute new version string:
   - If total improvement > 0.1 and structural changes: MAJOR bump
   - If total improvement > 0 and meaningful changes: MINOR bump
   - If total improvement ≤ 0: PATCH bump (documentation of attempt)
2. Generate Final Summary:
   - Starting score → Final score (delta)
   - Key improvements made in each round
   - QA consultant verdict
   - Recommendation: deploy / review / revert
3. Write to:
   - `r3/summary.md`
   - Notion: Optimized Prompt, Final Summary, Result Version, Completed At, Total Improvement, Rounds Completed: 3
4. Create Prompt Version row in Notion:
   - Version: new version string
   - Run ID: session_id
   - Score: final test score
   - Prompt Text: optimized prompt
   - Diff Summary: final summary
   - Session relation: link to this session
   - Version Type: `tournament`
5. Update Prompt Registry:
   - Current Version: new version string
   - Last Optimized: now
   - Optimization Count: increment
   - Last Score: final test score

### Step 9 — Report

Return to the user:
1. Session Notion page URL
2. Score progression: `Baseline → R1 best → R2 best → Final`
3. QA verdict and confidence
4. Final recommendation
5. Link to optimized prompt file

## Error handling

> Full details: `skills/promptlab-tournament/references/error-handling.md`

### Retry policy

| Failure type | Attempts | Wait | On final failure |
|---|---|---|---|
| Sub-agent (variant author, judge) | 2 | 2 s | Write error log, mark session `failed` |
| Test execution — infrastructure | 2 | 2 s | Record infra error, mark session `failed` |
| Test execution — prompt error | 1 | — | Record score 0, continue |
| Notion write — checkpoint | 1 (best-effort) | — | Log locally, continue |
| Notion write — finalization | 3 | 5 s | Write to local fallback directory |

Notion writes are **checkpoints, not gates** — a failed Notion write during a round never stops execution. Only finalization writes (Step 8) retry aggressively and fall back to disk.

### Per-step failure rules

- **R1 (Steps 2–4):** All three variant authors must succeed. If any variant fails after retry, mark session `failed` — partial R1 results are not advanced.
- **R1 scoring (Step 3):** Both judges must score all variants. A single judge failure after retry marks the session `failed`.
- **R2 (Steps 5–6):** Both R2 variants (merged + challenger) must succeed. Single-variant R2 is not advanced.
- **R3 QA (Step 6):** A QA `REJECT` verdict is a valid terminal outcome — write `Status: completed`, `QA Verdict: REJECT`, and surface to user. It is not a failure.
- **Baseline fetch (Step 0):** If baseline scores cannot be retrieved and cannot be re-run, abort with a clear error before creating the session record.

### Idempotency rules

- **Session creation:** Search Notion for an existing session with matching `prompt_id` + `Status ≠ completed/failed` before creating. If found, reuse it.
- **Version writes:** Search for existing `session_id + round + variant_id` before creating a new Prompt Version record.
- **Prompt Registry:** Registry entries are naturally idempotent by `prompt_id` — always update in place, never duplicate.
- All tournament tools accept `session_id` as a stable idempotency key for safe replay.

### Error log format

Errors are appended to the Optimization Session's `Error Log` field:

```
[{ISO-8601 timestamp}] {step_name} — {error_type}: {message}
  Context: {relevant IDs or state}
  Recovery: {next action or "session marked failed"}
```

Example:
```
[2026-02-22T14:03:11Z] r1_variant_b — SubAgentError: Task tool returned null after 2 attempts
  Context: session_id=ses_abc123, variant=B
  Recovery: session marked failed
```

### Local artifact fallback

If Notion finalization writes fail after 3 retries, results are written to:
```
{session_dir}/fallback/
  session_summary.json
  final_prompt.md
  run_results.json
```

The user is notified with the local path so results are never silently lost.

---

## Recovery

To resume a failed or interrupted session:

```
/promptlab:tournament <prompt-id> --resume <session-id>
```

The command reads `Status` and `Rounds Completed` from the Notion Optimization Session, then resumes from the correct step:

| Status at resume | Resume from |
|---|---|
| `initializing` | Step 0 — fetch baseline |
| `r1_generating` | Step 2 — re-run all R1 variants |
| `r1_scoring` | Step 3 — re-score existing variants |
| `r1_selecting` | Step 4 — re-run selection |
| `r2_generating` | Step 5 — re-run R2 generation |
| `r2_scoring` | Step 6 — re-score R2 variants |
| `r2_merging` | Step 5b — re-run merge |
| `r3_qa` | Step 7 — re-run QA review |
| `r3_testing` | Step 7 — re-run final test suite |
| `failed` | Re-read Error Log, resume from last completed step |

Before resuming any step, the command verifies partial state in Notion (e.g., existing variant records) and skips sub-steps that already have valid results. This makes `--resume` safe to call multiple times.
