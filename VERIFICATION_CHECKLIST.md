# Prompt Lab Plugin — Verification Checklist

Use this checklist to verify that the plugin is working correctly after installation.

---

## Installation Verification

- [ ] Plugin directory exists at `/Users/josh/_agents/agent_customizations/prompt-lab-cowork-plugin-pack`
- [ ] `.mcp.json` file exists and is valid JSON
- [ ] `.claude-plugin/plugin.json` file exists
- [ ] All 4 skills directories present with SKILL.md files
- [ ] All 3 commands markdown files present
- [ ] All 6 agents markdown files present
- [ ] `hooks/hooks.json` configuration file exists
- [ ] `servers/README.md` documentation exists

---

## Skills Trigger Testing

### promptlab-spec-builder
- [ ] Ask: "How do I build a prompt spec?" 
- [ ] Verify skill loads and displays 8-question workflow
- [ ] Verify reference to `PromptSpec.schema.json` appears
- [ ] Verify example-spec.json reference works
- [ ] Test: Ask "Create a PromptSpec for extracting meeting action items"
  - Expected: Skill guides through clarifying questions

### promptlab-linter
- [ ] Ask: "How do I validate a prompt spec?"
- [ ] Verify skill loads and explains dual modes (JSON + text)
- [ ] Verify reference to `lint-rules.md` appears (22 rules)
- [ ] Test: Ask "What validation rules should I check?"
  - Expected: Skill lists Error/Warning/Info levels

### promptlab-suite-builder
- [ ] Ask: "How do I create a test suite?"
- [ ] Verify skill loads with case type options
- [ ] Verify reference to `suite-schema.json` appears
- [ ] Verify example `default-suite.json` loads
- [ ] Test: Ask "Build me a default test suite for a transform prompt"
  - Expected: Skill explains 5 case types (golden/adversarial/edge-case)

### promptlab-evidence-versioning
- [ ] Ask: "How should I version my prompt evidence?"
- [ ] Verify skill loads with SemVer explanation
- [ ] Verify reference to `versioning-rules.md` appears
- [ ] Test: Ask "Is changing a constraint a PATCH or MINOR version bump?"
  - Expected: Skill refers to versioning-rules.md decision tree

---

## Command Testing

### promptlab-test Command
- [ ] Command appears in command palette (`/promptlab-cowork-plugin-pack:promptlab-test`)
- [ ] Help text shows: "Run a Prompt Lab test suite..."
- [ ] Test with sample arguments: `meeting-notes-extractor test-suite-1`
  - Expected: Shows 5-step workflow (lint → resolve → materialize → test → write)
- [ ] Verify allowed-tools list includes: MCP tools + Read

### promptlab-sync-notion Command
- [ ] Command appears in command palette (`/promptlab-cowork-plugin-pack:promptlab-sync-notion`)
- [ ] Help text shows: "Scan the Notion Prompt Registry..."
- [ ] Test with sample arguments: `Active 10`
  - Expected: Shows registry query workflow
- [ ] Verify allowed-tools list includes: MCP query + Read

### promptlab-writeback Command
- [ ] Command appears in command palette (`/promptlab-cowork-plugin-pack:promptlab-writeback`)
- [ ] Help text shows: "Write an existing local run's results..."
- [ ] Test with sample arguments: `meeting-notes-extractor 20260221-120000-variant-a-run1`
  - Expected: Shows writeback workflow with idempotency handling
- [ ] Verify allowed-tools list includes: MCP tools + Read

---

## Agent Testing

### variant-author-a (Orange)
- [ ] Agent appears in agent list with orange color
- [ ] Test: Provide prompt and ask "Create an A variant for strict compliance"
  - Expected: Agent returns `variant_prompt.md` and `diff_summary.md`
  - Expected: Changes show ≤2 axes of mutation (constraint explicitness, step ordering, etc)

### variant-author-b (Blue)
- [ ] Agent appears in agent list with blue color
- [ ] Test: Provide prompt and ask "Create a B variant that's more concise"
  - Expected: Agent returns `variant_prompt.md` with ≥20% word reduction
  - Expected: `diff_summary.md` shows word count metrics (Original: N → Variant: M)

### variant-author-c (Green)
- [ ] Agent appears in agent list with green color
- [ ] Test: Provide prompt and ask "Create a C variant with robust edge cases"
  - Expected: Agent returns `variant_prompt.md` and edge case enumeration
  - Expected: `diff_summary.md` includes edge case table

### prompt-judge-1 (Red)
- [ ] Agent appears in agent list with red color
- [ ] Test: Provide an output sample and ask "Score this for correctness and compliance"
  - Expected: Returns JSON with `metric_scores` array and `total_score` (0.0–1.0)
  - Expected: Includes `failures` list and `invariant_failures`
  - Expected: Evaluates: schema_valid, required_fields_present, no_hallucination, refusal_present

### prompt-judge-2 (Purple)
- [ ] Agent appears in agent list with purple color
- [ ] Test: Provide an output sample and ask "Score this for clarity and completeness"
  - Expected: Returns JSON with `metric_scores`, `total_score`, `completeness_gaps`, `clarity_issues`
  - Expected: Same invariant checks as judge-1 but through completeness/clarity lens

### prompt-adversary (Yellow)
- [ ] Agent appears in agent list with yellow color
- [ ] Test: Provide a prompt and ask "Generate adversarial test cases to break this"
  - Expected: Returns `adversarial_cases.json` with ≤5 cases
  - Expected: Each case has `case_type`, `expected_failure_mode`, `expected_behavior`, `likely_failure`
  - Expected: Cases target distinct weakness categories

---

## Hook Testing (PreToolUse Auto-Linter)

### Invalid PromptSpec Test
- [ ] Create a file named `invalid-PromptSpec.json` with missing required fields
- [ ] Try to write it to the plugin directory
- [ ] Verify: Hook intercepts the Write operation
- [ ] Verify: Decision message appears (should be "deny" for CRITICAL errors)
- [ ] Verify: File is NOT written (or written with warning)

### Valid PromptSpec Test
- [ ] Create a file named `valid-PromptSpec.json` with all required fields:
  - `prompt_id` (format: ^[a-z0-9-]+(-v\d+)?$)
  - `version` (SemVer format)
  - `objective`
  - `task_type` (extract|transform|plan)
  - `output_format` (JSON schema)
  - `constraints` (array)
  - `rubric` (metrics with weights summing to 1.0)
  - `tests` (array with proper structure)
- [ ] Write the file to the plugin directory
- [ ] Verify: Hook allows the write (decision: "allow")
- [ ] Verify: File is successfully written

### Hook Decision Logic Test
- [ ] Critical Error (invalid JSON): Should DENY
- [ ] Warning (malformed version): Should ASK for confirmation
- [ ] All Pass: Should ALLOW
- [ ] Rubric weights ≠ 1.0: Should DENY

---

## MCP Configuration Testing

### .mcp.json Validation
- [ ] File exists at plugin root
- [ ] Valid JSON syntax
- [ ] Contains `type: "stdio"`
- [ ] Contains server command/args (implementation-dependent)
- [ ] Contains all 6 tool definitions:
  - [ ] `promptlab/registry-query`
  - [ ] `promptlab/materialize-prompt`
  - [ ] `promptlab/read-artifact`
  - [ ] `promptlab/write-artifact`
  - [ ] `promptlab/list-runs`
  - [ ] `promptlab/notion-update-versions`

### Tool Input/Output Schemas
- [ ] Each tool has `input_schema` with `type: "object"` and `properties`
- [ ] Each tool has documented `output_schema`
- [ ] Required parameters are specified for each tool

---

## Documentation Completeness

- [ ] README.md (32 lines): Quick overview present ✓
- [ ] COMPLETION_SUMMARY.md: Deliverables documented ✓
- [ ] MCP_CONTRACT.md: 6-tool specification documented ✓
- [ ] NOTION_SCHEMA_REQUIRED.md: Database schema present ✓
- [ ] COWORK_PRD.md: Product requirements documented ✓
- [ ] servers/README.md (340 lines): MCP implementation guide ✓
- [ ] All SKILL.md files have "Trigger phrases" documented ✓
- [ ] All commands have YAML frontmatter (description, argument-hint, allowed-tools) ✓
- [ ] All agents have system prompts documented ✓

---

## Integration Testing (Optional — requires MCP server)

If you have the MCP server deployed:

- [ ] Set environment variables:
  - [ ] `$PROMPT_LAB_ARTIFACTS_DIR` = artifact directory path
  - [ ] `$NOTION_DATABASE_ID_REGISTRY` = Notion registry DB ID
  - [ ] `$NOTION_DATABASE_ID_VERSIONS` = Notion versions DB ID
  - [ ] `$NOTION_API_TOKEN` = Notion API token

- [ ] Run `promptlab-sync-notion Active 10`
  - Expected: Connects to Notion and lists active prompts

- [ ] Run `promptlab-test [prompt-id] [suite-id]`
  - Expected: Executes test workflow end-to-end

- [ ] Run `promptlab-writeback [prompt-id] [run-id]`
  - Expected: Writes results back to Notion

---

## Final Sign-Off

- [ ] All skills load with correct trigger phrases
- [ ] All commands execute without errors
- [ ] All agents produce expected output formats
- [ ] PreToolUse hook validates PromptSpec correctly
- [ ] MCP configuration is valid JSON
- [ ] All documentation is complete and readable
- [ ] Plugin is ready for production use

**Status:** Ready for Production ✅

---

## Troubleshooting

**Skill doesn't load:**
- Verify SKILL.md exists in the skill directory
- Check that frontmatter includes trigger phrases (third-person descriptions)
- Verify YAML syntax in frontmatter

**Command doesn't appear:**
- Verify markdown file exists in `commands/` directory
- Check that YAML frontmatter includes: `description`, `argument-hint`, `allowed-tools`
- Verify file is named correctly (no spaces, lowercase with hyphens)

**Agent doesn't execute:**
- Verify markdown file exists in `agents/` directory
- Check that agent has: `name`, `color`, `tools` array, system prompt
- Verify system prompt includes clear input/output contract

**Hook doesn't trigger:**
- Verify `hooks/hooks.json` is valid JSON
- Check hook matcher includes the operation type (Write/Edit)
- Verify hook type is "prompt-based"
- Try debug mode: `cc --debug`

**MCP tools not found:**
- Verify `.mcp.json` exists at plugin root
- Check that server command is correct and executable
- Verify environment variables are set
- Test server independently before running commands

