---
name: promptlab-spec-builder
description: This skill should be used when the user asks to "build a prompt spec", "turn my rough prompt into a testable spec", "create a PromptSpec", "define a prompt contract", "formalize this prompt for testing", or says they want to start testing a prompt. Guides through structured clarifying questions to produce an MVP PromptSpec contract for Transform, Extract, or Plan task types.
argument-hint: [rough-prompt]
user-invocable: true
version: 0.1.0
---

# promptlab-spec-builder

Turn a rough prompt idea into a testable **PromptSpec** — a contractual definition that locks down objective, output schema, constraints, rubric, and golden tests before any prompt iteration begins.

## What Is a PromptSpec

A PromptSpec is the source of truth for a single prompt identity. It answers:
- What does this prompt do? (objective)
- What does it receive? (inputs_expected)
- What does it produce? (output_format + schema)
- What are the hard rules? (constraints)
- How do we score it? (rubric)
- What cases prove it works? (tests)

PromptSpec is immutable per `prompt_id`. When the output schema changes, a new `prompt_id` is born. This enforces test stability — a spec with 3+ golden tests is a regression anchor.

## Task Types

- **Transform**: Rewrite, reformat, translate, summarize — one doc in, one doc out
- **Extract**: Pull structured fields from unstructured input — text in, JSON out
- **Plan**: Generate a multi-step plan or decision — context in, ordered list out

## Clarifying Questions Workflow

Ask up to 8 questions. Stop early once all four conditions are met:
1. Objective is unambiguous (one sentence, no "and/or")
2. Output format is explicit (JSON schema or markdown outline)
3. Constraints are named (must_include, must_avoid, assumptions_policy)
4. At least 3 golden tests are defined (input + expected output pairs)

**Question order** (ask in this sequence, skip if already answered):

1. **Task type**: "Is this Transform, Extract, or Plan?"
2. **Objective**: "In one sentence, what should this prompt do?"
3. **Inputs**: "What inputs does the prompt receive? List field names and types."
4. **Output format**: "What does the output look like? JSON schema, markdown structure, or prose?"
5. **Constraints**: "What must the output always include? What must it never include? Should the model refuse to guess when data is missing?"
6. **Rubric**: "How do we score quality? What matters most — correctness, conciseness, format compliance?"
7. **Tests**: "Give me 3 real input examples and their expected outputs."
8. **Edge cases**: "What inputs would stress this prompt? Missing fields, conflicting constraints, ambiguous cases?"

If the user declines to answer, proceed with explicit assumptions labeled `[ASSUMED]` in the spec.

## Output: PromptSpec Fields

Produce the PromptSpec as a JSON object. Required fields:

| Field | Type | Description |
|-------|------|-------------|
| `prompt_id` | slug string | kebab-case identifier, e.g. `meeting-notes-extractor-v1` |
| `task_type` | enum | `Transform` \| `Extract` \| `Plan` |
| `objective` | string | One sentence, verb-first |
| `inputs_expected` | array | Each: `{name, type, required, description}` |
| `output_format` | object | `{type: "json_schema"\|"markdown", schema: {...}}` |
| `constraints` | object | `{must_include: [], must_avoid: [], assumptions_policy: "no_guessing"\|"best_effort"}` |
| `rubric` | array | Each: `{metric, weight, scoring_guide}`. Weights sum to 1.0 |
| `tests` | object | `{suite_id, golden_min: ≥3, cases: [{case_id, input, expected_output, invariants}]}` |

For detailed field schemas and examples, see:
- **`references/PromptSpec.schema.json`** — full JSON Schema for validation
- **`references/example-spec.json`** — complete worked example

## Rubric Construction

Default rubric for each task type if user doesn't specify:

**Transform** default:
- `format_compliance` (0.40) — output matches schema exactly
- `content_accuracy` (0.40) — no hallucinated or dropped content
- `conciseness` (0.20) — no padding or repetition

**Extract** default:
- `field_completeness` (0.40) — all required fields populated
- `value_accuracy` (0.40) — extracted values match source
- `no_hallucination` (0.20) — no invented values when source is absent

**Plan** default:
- `step_correctness` (0.40) — steps are logically sound
- `completeness` (0.30) — no critical steps omitted
- `format_compliance` (0.30) — output matches required structure

## Invariants

Invariants are deterministic checks run against every test case output — no model scoring needed. Always define at least:
- `schema_valid`: output parses against the declared schema
- `required_fields_present`: all non-optional fields are populated

Encourage the user to add domain-specific invariants, e.g.:
- `no_empty_strings` for extraction tasks
- `step_count_gte_3` for planning tasks
- `no_urls_in_output` if that's a constraint

## Saving the Spec

Save the completed PromptSpec to:
```
$PROMPT_LAB_ARTIFACTS_DIR/prompts/<prompt-id>/PromptSpec.json
```

If `PROMPT_LAB_ARTIFACTS_DIR` is not set, default to `~/.prompt-lab/`.

## Iterating

A PromptSpec is version-locked. To change output schema → new `prompt_id`. To tighten constraints or add tests → keep `prompt_id`, bump MINOR version. See `promptlab-evidence-versioning` for SemVer rules.

## Additional Resources

### Reference Files
- **`references/PromptSpec.schema.json`** — JSON Schema for the full PromptSpec object
- **`references/example-spec.json`** — Complete worked example: meeting notes extractor

### Related Skills
- `promptlab-linter` — validate a spec before running tests
- `promptlab-suite-builder` — expand the golden test suite after spec is created
- `promptlab-evidence-versioning` — SemVer rules for spec iteration
