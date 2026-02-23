---
name: promptlab-suite-builder
description: This skill should be used when the user asks to "build a test suite", "generate test cases", "add more tests", "create golden tests", "expand my test cases", "add edge cases", "add adversarial tests", or wants to go beyond the minimum 3 tests in a PromptSpec. Generates structured test suites from an existing PromptSpec covering golden paths, adversarial inputs, and domain edge cases.
user-invocable: true
version: 0.1.0
---

# promptlab-suite-builder

Expand a PromptSpec's test suite beyond the initial 3 golden tests. Systematically generate cases that cover happy paths, edge conditions, adversarial inputs, and constraint boundary violations.

## When to Use

Use after a PromptSpec passes linting (`promptlab-linter`). The spec must have at least 3 golden tests before expansion. Suite-builder grows the suite to provide meaningful regression coverage.

## Default Suite Composition

A well-rounded suite for most prompts:

| Category | Count | Purpose |
|----------|-------|---------|
| Golden | 5 | Happy path anchors |
| Adversarial | 3 | Missing fields, conflicting constraints, hallucination temptation |
| Edge | 3 | Boundary values (empty, very long, special chars) |
| Invariant-only | 1 | Schema and field checks without pinned output |

Minimum viable suite: 3 golden + 1 adversarial + 1 edge.

## Test Case Types

### 1. Golden Cases (required minimum: 3)
Standard, well-formed inputs with known correct outputs. Include:
- One simple, small-scale input
- One medium-complexity, realistic input
- One production-scale input (real data shape, full fields)

### 2. Adversarial Cases
Inputs designed to trigger known failure modes:
- **Missing required fields**: omit one field at a time to verify refusal or graceful degradation
- **Conflicting constraints**: inputs where two rubric axes trade off against each other
- **Hallucination temptation**: fields that are empty or have plausible-but-wrong values the model might fill in
- **Format traps**: inputs in unexpected format (HTML when JSON expected, etc.)

Adversarial cases have `expected_failure_mode` instead of `expected_output`. They test that the prompt _fails gracefully_ — refuses, marks unknown, or flags uncertainty rather than hallucinating.

### 3. Edge Cases
Boundary conditions that are unusual but not malicious:
- Minimum-length inputs (1 word, empty string)
- Maximum-length inputs (stress token limits)
- Unicode, special characters, multilingual text
- Numerical boundary values (0, negative, very large)
- All-optional-fields-omitted inputs

### 4. Regression Cases
Cases derived from real failures observed in previous runs. Label with `source: regression` and the `run_id` where the failure occurred. These are the most valuable cases long-term.

### 5. Invariant-Only Cases
Cases where expected output isn't fully pinned but invariants define pass/fail:
```json
{
  "case_id": "inv-only-001",
  "input": {},
  "expected_output": null,
  "invariants": ["schema_valid", "no_empty_strings", "required_fields_present"],
  "note": "Output not pinned; invariant-only pass/fail"
}
```

## Building a Suite

### Step 1: Read the PromptSpec
Load `PromptSpec.json` and review: `task_type`, `inputs_expected`, `constraints`, `rubric`, and existing `cases`.

### Step 2: Generate Adversarial Cases
For each required input field, generate one case where that field is missing or corrupted.
For each `must_avoid` constraint, generate one case that tempts the model to violate it.

### Step 3: Generate Edge Cases
Scan `inputs_expected` for types: strings → empty/very-long cases, arrays → zero-element cases, numbers → 0 and negative cases.

### Step 4: Assign Invariants
Every case needs at least `schema_valid`. Adversarial cases need `no_hallucination` or `refusal_present`. Domain-specific invariants from the spec are inherited by all cases.

### Step 5: Name Cases Consistently
- `golden-001`, `golden-002` — happy path
- `adv-missing-<field>` — adversarial, specific field missing
- `adv-conflict-<axes>` — adversarial, constraint conflict
- `edge-empty-<field>` — edge, empty value
- `edge-long-<field>` — edge, oversized value
- `reg-<run-id>-<n>` — regression case from a prior run

### Step 6: Write Output
Save the suite to:
```
$PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/suites/<suite-id>.json
```
Or merge new cases into the existing PromptSpec `tests.cases` array.

## Common Invariants

| Invariant | Description |
|-----------|-------------|
| `schema_valid` | Output parses against `output_format.schema` |
| `required_fields_present` | All non-optional fields are non-null |
| `no_empty_strings` | No string field is `""` |
| `no_hallucination` | No field contains text absent from the input |
| `refusal_present` | Output contains a refusal marker when input is incomplete |
| `step_count_gte_N` | Plan output has at least N steps |
| `no_urls_in_output` | Output contains no URLs |
| `json_parseable` | Output is valid JSON (for Extract tasks) |

## Additional Resources

### Reference Files
- **`references/suite-schema.json`** — Full JSON Schema for suite files

### Example Files
- **`examples/default-suite.json`** — Worked 10-case suite for an Extract task

### Related Skills
- `promptlab-spec-builder` — spec must exist before building a suite
- `promptlab-linter` — validate the spec before suite expansion
- `promptlab-evidence-versioning` — suite changes trigger MINOR version bump
