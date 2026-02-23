---
name: promptlab-tournament
description: >
  This skill should be used when the user asks to "optimize my prompt",
  "run a tournament", "run prompt optimization", "tournament optimize",
  "improve my prompt automatically", "A/B/C test my prompt", or when
  a multi-round prompt optimization workflow is needed. Orchestrates a
  3-round tournament: R1 generates 3 variants and selects top 2, R2
  refines and merges winners, R3 runs independent QA review and final
  validation. Results are checkpointed to Notion at each round.
user-invocable: true
version: 0.2.0
---

# promptlab-tournament

Run a full 3-round prompt optimization tournament for a registered prompt. The tournament generates competing variants, scores them with dual judges, refines the winners, and validates the final candidate through an independent QA consultant — all with checkpoint writes to Notion for recoverability.

## When to Use

- You have a prompt that passes linting and has a valid PromptSpec with ≥ 3 test cases
- You want automated, multi-round optimization rather than manual editing
- You want a traceable, scored optimization history stored in Notion

## Prerequisites

Before running a tournament, ensure:

1. The prompt exists in the local artifacts directory OR the Notion Prompt Registry
2. A valid `PromptSpec.json` exists (run `promptlab-linter` first if unsure)
3. At least one test suite exists with ≥ 3 test cases
4. The Notion MCP is connected (check `.mcp.json`)

## How It Works

### Round 1 — Variant Generation & Selection

Three variant author sub-agents generate competing prompt rewrites in parallel:

- **variant-author-a**: Strict compliance variant (explicit constraints, clear refusal behavior)
- **variant-author-b**: Concise operator variant (removes redundancy, tightens formatting)
- **variant-author-c**: Robust edge-case variant (handles unusual inputs, boundary conditions)

All 3 variants are tested against the full suite with dual-judge scoring (judge-1 for correctness, judge-2 for clarity). The top 2 variants advance.

### Round 2 — Refinement & Merge

The R1 winners are merged into a single R2 base prompt, preserving the strongest mutations from each. Two refinement variants are generated from this merged base and scored. The best-performing refinement (or the base if refinements regress) becomes the R3QA candidate.

### Round 3 — QA Consultant & Final Validation

An independent QA consultant agent (`tournament-qa-consultant`, claude-opus-4-6) reviews the R3QA candidate without knowledge of the tournament process. The consultant checks for regressions, edge case gaps, contradictions, and schema compliance. Verdicts:

- **APPROVE**: Candidate proceeds to final validation as-is
- **REVISE**: Consultant produces a corrected version for final testing
- **REJECT**: Optimization failed; session marked as failed (rare)

The approved/revised prompt runs through the full test suite one final time. If it improves on the baseline, a new version is created in the Prompt Versions table.

## Running a Tournament

Use the `/promptlab:tournament` command:

```
/promptlab:tournament <prompt-id> [suite_id]
```

Arguments:
- `prompt-id` (required): The Prompt ID from the registry (e.g., `meeting-notes-extractor`)
- `suite_id` (optional, default: `default`): Which test suite to use for scoring

To resume a failed/interrupted session:
```
/promptlab:tournament <prompt-id> --resume <session-id>
```

## Scoring

Each test case is scored by two independent judges running in parallel:

- **Judge 1** (`prompt-judge-1`): Correctness and constraint compliance
- **Judge 2** (`prompt-judge-2`): Clarity, completeness, and edge case coverage

Consensus score per case: `(judge1.total + judge2.total) / 2`
Variant score: `mean(all case consensus scores)`

Scores are 0.0–1.0. The tournament tracks score progression: `Baseline → R1 best → R2 best → Final`.

## Notion Integration

Each tournament run creates an **Optimization Session** page in Notion with:

- Session ID, status, timestamps, base/result version
- All variant prompt texts (R1-vA/B/C, R2-vA/B)
- All scores and run IDs per variant
- R1 selection rationale, R2 merged prompt, R3QA candidate
- QA report, final test score, optimized prompt, summary

Status is updated at each step for recoverability:
`initializing → r1_generating → r1_scoring → r1_selecting → r2_generating → r2_scoring → r2_merging → r3_qa → r3_testing → completed`

## Versioning

On completion, a new version is created following SemVer:

- **MAJOR**: Total improvement > 0.1 with structural changes
- **MINOR**: Total improvement > 0 with meaningful changes
- **PATCH**: No improvement (documentation of the optimization attempt)

The version row in Prompt Versions includes `Version Type: tournament` to distinguish from manual edits.

## Output

The tournament returns:

1. Notion session page URL
2. Score progression: `Baseline → R1 best → R2 best → Final`
3. QA verdict and confidence
4. Final recommendation (deploy / review / revert)
5. Link to optimized prompt file

## Error Handling

- Sub-agent failures: retry once, then mark session as `failed` with error log
- Notion write failures: log locally and continue (checkpoints are non-blocking)
- Test execution failures: distinguish infrastructure errors (retry) from prompt errors (score 0)

## Related Skills & Agents

- `promptlab-linter` — validates the PromptSpec before tournament starts
- `promptlab-spec-builder` — creates the PromptSpec contract
- `promptlab-suite-builder` — builds test suites for scoring
- `promptlab-evidence-versioning` — versioning rules applied at finalization
- `tournament-qa-consultant` (agent) — independent R3 reviewer
- `variant-author-a/b/c` (agents) — R1 variant generators
- `prompt-judge-1/2` (agents) — dual scoring judges
