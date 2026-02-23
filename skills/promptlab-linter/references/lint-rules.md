# Prompt Lab Linter — Rule Catalog

Full catalog of lint rules for prompts and PromptSpec objects. Each rule has a rule ID, severity, description, violation example, and fix guidance.

---

## Mode 1: PromptSpec Rules (JSON)

### E-SPEC-001 — Missing required field
**Severity**: Error
**Description**: A required top-level field is absent from the PromptSpec.
**Required fields**: `prompt_id`, `version`, `task_type`, `objective`, `inputs_expected`, `output_format`, `constraints`, `rubric`, `tests`
**Violation**: PromptSpec has no `constraints` key.
**Fix**: Add the missing field with appropriate value.

---

### E-SPEC-002 — Invalid prompt_id format
**Severity**: Error
**Description**: `prompt_id` does not match the pattern `^[a-z0-9]+(-[a-z0-9]+)*$`.
**Violation**: `"prompt_id": "Meeting Notes Extractor"` (spaces and uppercase)
**Fix**: Use kebab-case: `"meeting-notes-extractor-v1"`

---

### E-SPEC-003 — Invalid version format
**Severity**: Error
**Description**: `version` is not a valid SemVer string matching `^\d+\.\d+\.\d+$`.
**Violation**: `"version": "v1"` or `"version": "1.0"`
**Fix**: Use three-part semver: `"version": "0.1.0"`

---

### E-SPEC-004 — Rubric weights do not sum to 1.0
**Severity**: Error
**Description**: The sum of all `rubric[].weight` values must be exactly 1.0 (tolerance ±0.001).
**Violation**: Weights sum to 0.9 or 1.1.
**Fix**: Adjust weights so they sum to exactly 1.0.

---

### E-SPEC-005 — golden_min below minimum
**Severity**: Error
**Description**: `tests.golden_min` must be ≥ 3.
**Violation**: `"golden_min": 2`
**Fix**: Set `golden_min` to at least 3 and add corresponding cases.

---

### E-SPEC-006 — Cases count below golden_min
**Severity**: Error
**Description**: `tests.cases` array length is less than `tests.golden_min`.
**Violation**: `golden_min: 3` but only 2 cases defined.
**Fix**: Add more test cases to meet the minimum.

---

### E-SPEC-007 — Missing assumptions_policy
**Severity**: Error
**Description**: `constraints.assumptions_policy` is not declared.
**Violation**: `"constraints": { "must_avoid": ["guessing"] }` with no `assumptions_policy`.
**Fix**: Add `"assumptions_policy": "no_guessing"` or `"best_effort"`.

---

### E-SPEC-008 — Case missing invariants
**Severity**: Error
**Description**: Every test case must have at least one invariant in `invariants[]`.
**Violation**: `"invariants": []`
**Fix**: Add at minimum `"schema_valid"` to every case.

---

### E-SPEC-009 — Duplicate case_id
**Severity**: Error
**Description**: Two or more cases share the same `case_id`.
**Violation**: Two cases both named `"golden-001"`.
**Fix**: Make each `case_id` unique within the suite.

---

### E-SPEC-010 — Invalid output_format schema
**Severity**: Error
**Description**: `output_format.schema` is not a valid JSON Schema object when `output_format.type` is `json_schema`.
**Violation**: `"schema": "{ type: object }"` (string, not object).
**Fix**: Provide a proper JSON Schema object.

---

### W-SPEC-011 — No adversarial cases
**Severity**: Warning
**Description**: Suite has no cases with `case_type: "adversarial"`. Adversarial cases are essential for testing refusal and failure handling.
**Fix**: Add at least one adversarial case (missing field, conflicting constraint, or hallucination temptation).

---

### W-SPEC-012 — Objective not verb-first
**Severity**: Warning
**Description**: `objective` should start with a verb (Extract, Generate, Transform, Classify, etc.).
**Violation**: `"objective": "This prompt handles meeting notes extraction."`
**Fix**: `"objective": "Extract all action items with owner and due date from unstructured meeting notes."`

---

### I-SPEC-013 — No edge cases in suite
**Severity**: Info
**Description**: Suite has no cases with `case_type: "edge"`. Edge cases improve robustness.
**Fix**: Add cases for empty inputs, max-length inputs, or special characters.

---

## Mode 2: Prompt Text Rules

### E-TEXT-001 — No output format specified
**Severity**: Error
**Description**: Prompt text does not define what the output should look like (no schema, structure, or format description).
**Violation**: "Summarize this document." (no format specified)
**Fix**: Add an explicit output format: "Return a JSON object with keys: `summary` (string), `key_points` (array of strings)."

---

### E-TEXT-002 — Hallucination invitation
**Severity**: Error
**Description**: Prompt text contains phrasing that invites guessing when data is missing without explicitly declaring `best_effort` policy.
**Violation patterns**:
- "If information is missing, make a reasonable guess"
- "Fill in any gaps with your best judgment"
- "Estimate values if not provided"
**Fix**: Replace with: "If a required field is missing from the input, set its value to `null` and do not invent values."

---

### E-TEXT-003 — Missing objective
**Severity**: Error
**Description**: Prompt has no clear statement of what the task is.
**Violation**: A prompt that only says "You are a helpful assistant." with no task description.
**Fix**: Add a clear task statement in the first paragraph: "Your task is to [verb] [object] from [input]."

---

### W-TEXT-004 — Ambiguous adjective without threshold
**Severity**: Warning
**Description**: Prompt uses adjectives like "comprehensive", "detailed", "thorough", "concise", "brief", "good", "best", "quick" without defining measurable criteria.
**Violation**: "Write a comprehensive summary."
**Fix**: Define the criterion: "Write a summary of 3–5 bullet points, each no longer than 20 words."

---

### W-TEXT-005 — Missing refusal instruction
**Severity**: Warning
**Description**: Prompt implies `no_guessing` policy (e.g., mentions "accuracy", "only extract what's there") but does not tell the model what to do when input is incomplete.
**Violation**: "Extract only what is explicitly stated." (no instruction for missing fields)
**Fix**: Add: "If a field is not stated in the input, set it to `null` in the output. Do not infer or guess."

---

### W-TEXT-006 — Schema referenced but not provided
**Severity**: Warning
**Description**: Prompt says "return JSON" or "return structured data" but does not show the schema inline.
**Violation**: "Return the results as a JSON object."
**Fix**: Include the JSON Schema or example output inline in the prompt.

---

### W-TEXT-007 — Ambiguous pronoun
**Severity**: Warning
**Description**: Prompt uses "it", "they", "this", "that" without a clear antecedent within 2 sentences.
**Violation**: "Review the document. Make sure it is complete." ("it" could refer to document or review)
**Fix**: Replace with explicit noun: "Review the document. Make sure the document includes all required sections."

---

### W-TEXT-008 — Conflicting directives
**Severity**: Warning
**Description**: Prompt contains two instructions that cannot both be satisfied (e.g., "be comprehensive" and "be extremely concise").
**Violation**: "Provide an exhaustive analysis. Keep the output under 50 words."
**Fix**: Resolve the conflict by prioritizing one directive and removing or qualifying the other.

---

### W-TEXT-009 — No edge/error behavior defined
**Severity**: Warning
**Description**: Prompt does not specify what to do when input is empty, malformed, or missing required information.
**Violation**: Prompt only describes the happy path.
**Fix**: Add an error/fallback section: "If the input is empty or does not contain relevant content, return `{ 'action_items': [] }` with no items."

---

### W-TEXT-010 — Persona conflict
**Severity**: Warning
**Description**: Prompt assigns two personas or roles that have conflicting behavioral expectations.
**Violation**: "You are a strict data validator. Be creative and think outside the box."
**Fix**: Assign a single coherent persona aligned with the task.

---

### I-TEXT-011 — No examples in prompt
**Severity**: Info
**Description**: Prompt provides no few-shot examples. For Extract and Transform tasks, examples significantly improve output quality.
**Fix**: Add 1–2 input/output examples inline in the prompt.

---

### I-TEXT-012 — Very long prompt (>1500 tokens estimated)
**Severity**: Info
**Description**: Prompt text is very long. Long prompts increase latency and cost, and may push critical instructions past the model's attention peak.
**Fix**: Move static reference content to a system prompt or document prefix; keep task instructions concise.

---

## Rule Summary Table

| Rule ID | Mode | Severity | Description |
|---------|------|----------|-------------|
| E-SPEC-001 | PromptSpec | Error | Missing required field |
| E-SPEC-002 | PromptSpec | Error | Invalid prompt_id format |
| E-SPEC-003 | PromptSpec | Error | Invalid version format |
| E-SPEC-004 | PromptSpec | Error | Rubric weights ≠ 1.0 |
| E-SPEC-005 | PromptSpec | Error | golden_min < 3 |
| E-SPEC-006 | PromptSpec | Error | Cases count < golden_min |
| E-SPEC-007 | PromptSpec | Error | Missing assumptions_policy |
| E-SPEC-008 | PromptSpec | Error | Case missing invariants |
| E-SPEC-009 | PromptSpec | Error | Duplicate case_id |
| E-SPEC-010 | PromptSpec | Error | Invalid output_format schema |
| W-SPEC-011 | PromptSpec | Warning | No adversarial cases |
| W-SPEC-012 | PromptSpec | Warning | Objective not verb-first |
| I-SPEC-013 | PromptSpec | Info | No edge cases in suite |
| E-TEXT-001 | Prompt | Error | No output format specified |
| E-TEXT-002 | Prompt | Error | Hallucination invitation |
| E-TEXT-003 | Prompt | Error | Missing objective |
| W-TEXT-004 | Prompt | Warning | Ambiguous adjective |
| W-TEXT-005 | Prompt | Warning | Missing refusal instruction |
| W-TEXT-006 | Prompt | Warning | Schema referenced but not provided |
| W-TEXT-007 | Prompt | Warning | Ambiguous pronoun |
| W-TEXT-008 | Prompt | Warning | Conflicting directives |
| W-TEXT-009 | Prompt | Warning | No edge/error behavior defined |
| W-TEXT-010 | Prompt | Warning | Persona conflict |
| I-TEXT-011 | Prompt | Info | No few-shot examples |
| I-TEXT-012 | Prompt | Info | Very long prompt |
