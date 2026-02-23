---
name: promptlab-linter
description: This skill should be used when the user asks to "lint my prompt", "check prompt quality", "run the linter on this", "validate my spec", "check my PromptSpec", or when a new prompt block is written or pasted. Checks prompts and PromptSpec objects against a structured rule set and returns categorized issues with severity levels.
user-invocable: true
version: 0.1.0
---

# promptlab-linter

Lint a prompt text or a PromptSpec JSON object before running it through the test harness. The linter catches structural, completeness, and quality issues early — before they silently corrupt test results.

## What the Linter Checks

Two modes:

### Mode 1: Lint a PromptSpec (JSON)
Run when given a `PromptSpec.json` file path or JSON object. Checks:
- All required fields are present and correctly typed
- `golden_min` ≥ 3 and `cases` array length ≥ `golden_min`
- Rubric weights sum to exactly 1.0
- `assumptions_policy` is declared (not missing)
- Each test case has `case_id`, `input`, `expected_output`, and at least one invariant
- `output_format.schema` is a valid JSON Schema object
- No duplicate `case_id` values

### Mode 2: Lint a Prompt Text (markdown or plain text)
Run when given raw prompt text. Checks against quality rules for prompt engineering. See **`references/lint-rules.md`** for the full rule catalog with rule IDs and fix examples.

Key checks:
- **No hallucination invitation**: prompt must not say "fill in if unknown", "make a reasonable guess", or similar unless `assumptions_policy: best_effort` is explicit
- **Output format specified**: prompt must define expected output shape
- **No ambiguous adjectives without thresholds**: words like "best", "good", "quick", "detailed", "comprehensive" without measurable criteria
- **No ambiguous pronouns**: "it", "they", "this" without clear antecedent
- **Persona conflict**: prompt sets conflicting roles (e.g., "be concise" + "be exhaustive")
- **Missing refusal instruction**: if `assumptions_policy: no_guessing`, prompt must include a refusal pattern
- **Schema referenced but not inline**: prompt says "return JSON" without showing the schema
- **Missing objective**: no clear statement of what the task is
- **Missing edge/error behavior**: no instruction for what to do when input is incomplete or invalid

## Running the Linter

### On a PromptSpec file:
```
Read the PromptSpec.json at $PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/PromptSpec.json
Then apply all Mode 1 rules.
```

### On prompt text:
```
Read the prompt text (from file or from conversation).
Apply Mode 2 rules from references/lint-rules.md.
```

## Output Format

Return a linter report as structured markdown:

```markdown
## Lint Report — <prompt-id or "prompt text">

**Status**: PASS | FAIL | WARN

### Errors (must fix before running tests)
- [E001] <rule-id>: <description> — field: <location>

### Warnings (should fix, won't block)
- [W003] <rule-id>: <description> — line: <location>

### Info (suggestions)
- [I001] <rule-id>: <description>

**Summary**: X errors, Y warnings, Z info
```

Severity levels:
- **Error**: Blocks test run. Fix required.
- **Warning**: Won't block, but likely causes test failures or unreliable scores.
- **Info**: Style suggestions, non-blocking.

## Auto-Trigger Behavior

The linter is configured to auto-trigger (via hook) whenever Claude writes or edits a file matching:
- `**/PromptSpec.json`
- Files in `$PROMPT_LAB_ARTIFACTS_DIR/prompts/*/`

When auto-triggered, run Mode 1 linting on the written file and surface any errors inline before the run proceeds.

## Fixing Issues

For each error or warning:
1. State the rule that fired and why
2. Show the specific field or line
3. Show the corrected value or proposed diff
4. Re-lint after fix to confirm resolution

Do not mark a PromptSpec as lint-clean until all **errors** are resolved. Warnings may be acknowledged by the user and recorded in the run manifest.

## Integration with promptlab-test

The `/promptlab:test` command runs the linter as step 0 before invoking the MCP runner. If linting produces errors, the test run is aborted and the lint report is shown instead.

## Additional Resources

### Reference Files
- **`references/lint-rules.md`** — Complete rule catalog with rule IDs, descriptions, violation examples, and fix guidance

### Related Skills
- `promptlab-spec-builder` — build the PromptSpec the linter validates
- `promptlab-suite-builder` — add test cases after linting passes
