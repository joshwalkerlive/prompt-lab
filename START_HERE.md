# 🚀 Prompt Lab Plugin — START HERE

Welcome! This document is your entry point to the completed Prompt Lab Claude Code plugin.

---

## ✅ What You Have

A **production-ready Claude Code plugin** with:
- 5 Skills for prompt engineering workflows
- 4 Commands for orchestrated operations
- 7 Agents for prompt testing and generation
- 1 Hook for automatic validation
- 6 Tools for Notion integration
- 6,800+ lines of comprehensive documentation

**Status:** Ready to use immediately ✅

---

## 📋 Quick Links

### Essential Reading
1. **[README.md](./README.md)** — 32-line overview (START HERE FIRST)
2. **[COMPLETION_SUMMARY.md](./COMPLETION_SUMMARY.md)** — Deliverables inventory & architecture
3. **[PROJECT_COMPLETION_REPORT.md](./PROJECT_COMPLETION_REPORT.md)** — Full project report with metrics

### For Installation & Testing
4. **[VERIFICATION_CHECKLIST.md](./VERIFICATION_CHECKLIST.md)** — 50+ test items for validation
5. **[servers/README.md](./servers/README.md)** — MCP server setup guide (340 lines)
6. **[MCP_CONTRACT.md](./MCP_CONTRACT.md)** — 6-tool specification with schemas

### For Configuration & Reference
7. **[NOTION_SCHEMA_REQUIRED.md](./NOTION_SCHEMA_REQUIRED.md)** — Database schema requirements
8. **[COWORK_PRD.md](./COWORK_PRD.md)** — Product requirements document

---

## 🎯 Getting Started (3 Steps)

### Step 1: Install
```bash
# Option A: Direct Claude Code test
cd <path/to/prompt-lab-cowork-plugin-pack>
cc --plugin-dir .

# Option B: Copy to global plugins
cp -r prompt-lab-cowork-plugin-pack ~/.claude-plugin/
```

### Step 2: Verify
Follow the **[VERIFICATION_CHECKLIST.md](./VERIFICATION_CHECKLIST.md)**:
- Install verification (8 items)
- Skills trigger testing (5 skills)
- Commands testing (4 commands)
- Agents testing (7 agents)
- Hook testing (4 scenarios)
- MCP configuration (2 checks)

### Step 3: Deploy (if using Notion integration)
```bash
# Set environment variables
export PROMPT_LAB_ARTIFACTS_DIR=/path/to/artifacts
export NOTION_DATABASE_ID_REGISTRY=your-registry-db-id
export NOTION_DATABASE_ID_VERSIONS=your-versions-db-id
export NOTION_API_TOKEN=your-notion-api-token

# Deploy MCP server (Node.js or Python)
# See servers/README.md for instructions
```

---

## 📚 Component Overview

### Skills (Use with trigger phrases)
| Name | Trigger | Purpose |
|------|---------|---------|
| `promptlab-spec-builder` | "build a prompt spec" | Create PromptSpec JSON with guided workflow |
| `promptlab-linter` | "validate a prompt spec" | Validate specs and prompt text (22 rules) |
| `promptlab-suite-builder` | "create a test suite" | Build test suites (5 case types) |
| `promptlab-evidence-versioning` | "version my evidence" | Manage SemVer versioning |
| `promptlab-tournament` | "run a tournament" | Execute 3-round variant tournament with consensus scoring |

### Commands (Execute with `/`)
| Name | Command | Purpose |
|------|---------|---------|
| `promptlab-test` | `/promptlab-test [prompt-id] [suite-id]` | Run tests & write to Notion |
| `promptlab-tournament` | `/promptlab-tournament [prompt-id]` | Execute 3-round tournament optimization |
| `promptlab-sync-notion` | `/promptlab-sync-notion [status] [limit]` | Sync from Notion registry |
| `promptlab-writeback` | `/promptlab-writeback [prompt-id] [run-id]` | Write results to Notion |

### Agents (Use in scenarios)
| Name | Color | Purpose |
|------|-------|---------|
| `variant-author-a` | 🟠 Orange | Strict compliance variants |
| `variant-author-b` | 🔵 Blue | Concise variants (≥20% reduction) |
| `variant-author-c` | 🟢 Green | Robust edge-case variants |
| `prompt-judge-1` | 🔴 Red | Score for correctness & compliance |
| `prompt-judge-2` | 🟣 Purple | Score for clarity & completeness |
| `prompt-adversary` | 🟡 Yellow | Generate adversarial test cases |
| `tournament-qa-consultant` | ⚫ Black | QA review and validation testing (R3) |

---

## 🔧 Common Workflows

### Workflow 1: Create & Test a Prompt
```
1. Use "promptlab-spec-builder" skill
   → Create PromptSpec JSON file
   
2. Skill auto-triggers linter hook
   → Validates PromptSpec structure
   
3. Use "promptlab-suite-builder" skill
   → Create TestSuite JSON file
   
4. Run /promptlab-test command
   → Executes tests with dual judges
   → Writes results to Notion (if configured)
```

### Workflow 2: Generate Prompt Variants
```
1. Start with your base prompt
   
2. Ask variant-author-a: "Create strict compliance variant"
   → Returns variant_prompt.md + diff_summary.md
   
3. Ask variant-author-b: "Make this more concise"
   → Returns variant_prompt.md (≥20% word reduction)
   
4. Ask variant-author-c: "Add edge-case robustness"
   → Returns variant_prompt.md + edge case table
```

### Workflow 3: Score Prompt Outputs
```
1. Run prompt on test input
   → Collect output
   
2. Ask prompt-judge-1: "Score for correctness"
   → Returns JSON with metric scores
   
3. Ask prompt-judge-2: "Score for clarity"
   → Returns JSON with gaps/issues
   
4. Compare scores for consensus
   → Final score = average of both judges
```

### Workflow 4: Adversarial Testing
```
1. Provide prompt to analyze
   
2. Ask prompt-adversary: "Generate adversarial cases"
   → Returns adversarial_cases.json
   → Lists expected failure modes
   
3. Manually test adversarial cases
   → Evaluate prompt robustness
   → Refine constraints based on results
```

---

## 📁 File Structure

```
prompt-lab-cowork-plugin-pack/
│
├── START_HERE.md                    ← You are here
├── README.md                        ← Quick overview
├── COMPLETION_SUMMARY.md            ← Deliverables list
├── PROJECT_COMPLETION_REPORT.md     ← Full report
├── VERIFICATION_CHECKLIST.md        ← Testing guide
│
├── MCP_CONTRACT.md                  ← Tool specifications
├── NOTION_SCHEMA_REQUIRED.md        ← Database schema
├── COWORK_PRD.md                    ← Requirements doc
│
├── skills/                          ← 5 Skills (1,400-1,800 words each)
│   ├── promptlab-spec-builder/
│   ├── promptlab-linter/
│   ├── promptlab-suite-builder/
│   ├── promptlab-evidence-versioning/
│   └── promptlab-tournament/
│
├── commands/                        ← 4 Commands (5-7 step workflows)
│   ├── promptlab-test.md
│   ├── promptlab-tournament.md
│   ├── promptlab-sync-notion.md
│   └── promptlab-writeback.md
│
├── agents/                          ← 7 Agents (variant/judge/adversary/tournament)
│   ├── variant-author-a.md
│   ├── variant-author-b.md
│   ├── variant-author-c.md
│   ├── prompt-judge-1.md
│   ├── prompt-judge-2.md
│   ├── prompt-adversary.md
│   └── tournament-qa-consultant.md
│
├── hooks/                           ← Automation
│   └── hooks.json
│
├── servers/                         ← MCP Integration
│   └── README.md
│
└── .mcp.json                        ← MCP Configuration
```

---

## ❓ FAQ

**Q: How do I use this plugin?**  
A: Install it with `cc --plugin-dir .` or copy to `~/.claude-plugin/`. Then use skill trigger phrases and run commands.

**Q: Do I need the MCP server?**  
A: No, the plugin works standalone for creating specs, building suites, and generating variants. The MCP server is optional, only needed for Notion integration.

**Q: How do I verify it's working?**  
A: Follow [VERIFICATION_CHECKLIST.md](./VERIFICATION_CHECKLIST.md) — 50+ tests covering all components.

**Q: Can I extend the plugin?**  
A: Yes! Add new skills/commands/agents following the templates in the existing components. All documented in [PROJECT_COMPLETION_REPORT.md](./PROJECT_COMPLETION_REPORT.md#for-extension).

**Q: What's the SemVer versioning system?**  
A: Read [skills/promptlab-evidence-versioning/references/versioning-rules.md](./skills/promptlab-evidence-versioning/references/versioning-rules.md) for decision trees and examples.

**Q: How do the judges score outputs?**  
A: Read [agents/prompt-judge-1.md](./agents/prompt-judge-1.md) and [agents/prompt-judge-2.md](./agents/prompt-judge-2.md) for system prompts and scoring criteria.

---

## 🎓 Key Concepts

**PromptSpec**: A JSON contract defining a prompt with objective, schema, constraints, rubric, and test cases.

**TestSuite**: Collection of test cases (5 types: golden, adversarial, edge-case, stress, regression).

**Evidence Versioning**: SemVer-based tracking of prompt changes (PATCH/MINOR/MAJOR).

**Two-Judge Consensus**: Judge-1 scores correctness/compliance, Judge-2 scores clarity/completeness, final = average.

**Progressive Disclosure**: SKILL.md (1.5-2k words) + references/ (detailed docs) + examples/ (patterns).

**MCP Integration**: 6 tools for Notion registry queries, artifact materialization, and results writeback.

---

## 📞 Support

**For setup issues:** See [VERIFICATION_CHECKLIST.md — Troubleshooting](./VERIFICATION_CHECKLIST.md#troubleshooting)

**For MCP setup:** See [servers/README.md](./servers/README.md)

**For architecture questions:** See [COWORK_PRD.md](./COWORK_PRD.md)

**For complete reference:** See [PROJECT_COMPLETION_REPORT.md](./PROJECT_COMPLETION_REPORT.md)

---

## ✨ You're Ready!

Everything is in place. Start with:

1. **Read:** [README.md](./README.md) (2 minutes)
2. **Install:** Follow step 1 above (1 minute)
3. **Verify:** Run through [VERIFICATION_CHECKLIST.md](./VERIFICATION_CHECKLIST.md) (15-30 minutes)
4. **Use:** Start with a skill trigger or command!

**Happy prompt engineering!** 🚀

---

For complete details, see [PROJECT_COMPLETION_REPORT.md](./PROJECT_COMPLETION_REPORT.md).
