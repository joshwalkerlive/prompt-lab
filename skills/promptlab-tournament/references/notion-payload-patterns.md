# Notion Payload Patterns — Tournament Optimization

Reference for constructing Notion API payloads when creating and updating Optimization Session pages. All payloads use the `notion-create-pages` and `notion-update-page` tools from the Notion MCP.

## Tool Reference

- **Create page**: `mcp__a0493cec-1061-4c2d-9026-c997bebb664f__notion-create-pages`
- **Update page**: `mcp__a0493cec-1061-4c2d-9026-c997bebb664f__notion-update-page`
- **Fetch page**: `mcp__a0493cec-1061-4c2d-9026-c997bebb664f__notion-fetch`
- **Search**: `mcp__a0493cec-1061-4c2d-9026-c997bebb664f__notion-search`

## Property Type Mapping

How each Notion field type maps to the `properties` payload format:

### title

```json
"Name": "Meeting Notes Extractor — Session 20260222-143000"
```

### rich_text

```json
"Session ID": "sess-meeting-notes-extractor-20260222-143000"
```

For long text (prompt bodies, QA reports), the same format works — Notion handles truncation internally:

```json
"Prompt Concept": "You are a meeting notes extraction assistant..."
```

### number

```json
"R1-vA Score": 0.85
```

Numbers are passed directly. Tournament scores use 0.0–1.0 range.

### select

```json
"Status": "initializing"
```

Valid Status values: `initializing`, `r1_generating`, `r1_scoring`, `r1_selecting`, `r2_generating`, `r2_scoring`, `r2_merging`, `r3_qa`, `r3_testing`, `completed`, `failed`

Valid R1 Winner values: `vA`, `vB`, `vC`

Valid Version Type values: `manual`, `tournament`

### date

Date properties use the expanded format with the `date:` prefix:

```json
"date:Started At:start": "2026-02-22T14:30:00.000Z",
"date:Started At:is_datetime": 1
```

For date-only (no time):

```json
"date:Started At:start": "2026-02-22",
"date:Started At:is_datetime": 0
```

### relation

Relations use the page ID of the related row:

```json
"Prompt (Registry)": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
```

For the Session relation on version rows:

```json
"Session (relation)": "f1e2d3c4-b5a6-0987-fedc-ba0987654321"
```

### checkbox

```json
"Needs Test": "__YES__"
```

Or to uncheck:

```json
"Needs Test": "__NO__"
```

### url

```json
"Report Link": "https://example.com/reports/run-12345"
```

---

## Create Session Page (Step 0)

Database: **Optimization Sessions**

First, find the data source ID by fetching the Optimization Sessions database URL. The data source ID is in the `<data-source url="collection://...">` tag.

```json
{
  "parent": { "data_source_id": "<optimization-sessions-data-source-id>" },
  "pages": [
    {
      "properties": {
        "Name": "Meeting Notes Extractor — Session 20260222-143000",
        "Session ID": "sess-meeting-notes-extractor-20260222-143000",
        "Status": "initializing",
        "Base Version": "1.2.0",
        "Prompt Concept": "You are a meeting notes extraction assistant...",
        "Prompt (Registry)": "<registry-row-page-id>",
        "date:Started At:start": "2026-02-22T14:30:00.000Z",
        "date:Started At:is_datetime": 1
      }
    }
  ]
}
```

---

## Update Status (any step)

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "Status": "r1_generating"
    }
  }
}
```

---

## Write R1 Variant Texts (after Step 1)

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "R1-vA": "<variant A prompt text>",
      "R1-vB": "<variant B prompt text>",
      "R1-vC": "<variant C prompt text>"
    }
  }
}
```

---

## Write R1 Scores (after Step 2)

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "R1-vA Score": 0.82,
      "R1-vA Run ID": "run-abc123",
      "R1-vB Score": 0.78,
      "R1-vB Run ID": "run-def456",
      "R1-vC Score": 0.91,
      "R1-vC Run ID": "run-ghi789"
    }
  }
}
```

---

## Write R1 Selection (Step 3)

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "Status": "r1_selecting",
      "R1 Winner 1": "vC",
      "R1 Winner 2": "vA",
      "R1 Selection Rationale": "vC scored highest (0.91) with strong edge case handling. vA (0.82) had tighter constraint compliance. vB (0.78) dropped due to formatting regressions."
    }
  }
}
```

---

## Write R2 Merged Prompt & Variants (Step 4)

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "Status": "r2_generating",
      "R2 Prompt": "<merged base prompt from R1 winners>"
    }
  }
}
```

Then after refinement variants are generated:

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "R2-vA": "<refinement variant A text>",
      "R2-vB": "<refinement variant B text>"
    }
  }
}
```

---

## Write R2 Scores & R3QA Candidate (Step 5)

Scoring:

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "Status": "r2_scoring",
      "R2-vA Score": 0.88,
      "R2-vA Run ID": "run-r2a001",
      "R2-vB Score": 0.84,
      "R2-vB Run ID": "run-r2b001"
    }
  }
}
```

Merging to R3 candidate:

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "Status": "r2_merging",
      "R3QA Candidate": "<best R2 variant or R2 base prompt>"
    }
  }
}
```

---

## Write QA Results (Step 6)

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "Status": "r3_qa",
      "R3 QA Report": "{\"consultant\":\"tournament-qa-consultant\",\"verdict\":\"APPROVE\",\"confidence\":0.92,...}",
      "R3 QA Score": 0.92
    }
  }
}
```

---

## Write Final Test Results (Step 7)

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "Status": "r3_testing",
      "R3 Test Run ID": "run-final001",
      "R3 Test Score": 0.93
    }
  }
}
```

---

## Finalize Session (Step 8)

### 8a. Update session page

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "Status": "completed",
      "Optimized Prompt": "<final optimized prompt text>",
      "Final Summary": "Score improved from 0.75 to 0.93 (+0.18). R1 selected vC (edge case) and vA (compliance). R2 merged and refined to 0.88. QA consultant approved with 0.92 confidence. Final validation: 0.93. Recommendation: deploy.",
      "Result Version": "2.0.0",
      "date:Completed At:start": "2026-02-22T15:45:00.000Z",
      "date:Completed At:is_datetime": 1,
      "Total Improvement": 0.18,
      "Rounds Completed": 3
    }
  }
}
```

### 8b. Create Prompt Version row

Database: **Prompt Versions**

```json
{
  "parent": { "data_source_id": "<prompt-versions-data-source-id>" },
  "pages": [
    {
      "properties": {
        "Name": "Meeting Notes Extractor v2.0.0",
        "Prompt (Registry)": "<registry-row-page-id>",
        "Version": "2.0.0",
        "Run ID": "sess-meeting-notes-extractor-20260222-143000",
        "Score": 0.93,
        "Confidence": "high",
        "Prompt Text": "<final optimized prompt text>",
        "date:Date:start": "2026-02-22T15:45:00.000Z",
        "date:Date:is_datetime": 1,
        "Diff Summary": "Score improved from 0.75 to 0.93 (+0.18)...",
        "Session (relation)": "<session-page-id>",
        "Version Type": "tournament"
      }
    }
  ]
}
```

### 8c. Update Prompt Registry row

```json
{
  "data": {
    "page_id": "<registry-row-page-id>",
    "command": "update_properties",
    "properties": {
      "Current Version": "2.0.0",
      "Last Score": 0.93,
      "date:Last Optimized:start": "2026-02-22T15:45:00.000Z",
      "date:Last Optimized:is_datetime": 1,
      "Optimization Count": 1,
      "Sessions (relation)": "<session-page-id>"
    }
  }
}
```

---

## Write Failure (from any step)

```json
{
  "data": {
    "page_id": "<session-page-id>",
    "command": "update_properties",
    "properties": {
      "Status": "failed",
      "Error Log": "R1 variant-author-a failed after retry: timeout exceeded. R1 variant-author-b completed. R1 variant-author-c completed. Tournament aborted at r1_generating.",
      "Rounds Completed": 0
    }
  }
}
```

---

## Finding Database Data Source IDs

Before creating pages, you need the data source ID for each database. Use `notion-fetch` on the database URL:

```
notion-fetch({ id: "<database-url-or-id>" })
```

The response will contain `<data-source url="collection://<data-source-id>">` tags. Extract the UUID after `collection://` and use it as the `data_source_id` in `notion-create-pages`.

## Finding Registry Row Page ID

Use `notion-search` to find the prompt in the registry:

```
notion-search({ query: "<prompt-name>", query_type: "internal" })
```

Or fetch the registry database and search within its data source.

## Idempotency

All writes are idempotent by `session_id`:
- Before creating a session page, search for existing page with matching `Session ID` field
- Before creating a version row, search for existing row with matching `Run ID` = session_id
- Updates to existing pages are naturally idempotent (same values overwrite)
