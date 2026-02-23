# Prompt Lab MCP Server

This directory contains the **prompt-lab-runner** MCP (Model Context Protocol) server implementation. The server provides tools for interacting with Prompt Lab artifacts stored in Notion and the local filesystem.

## Overview

The `prompt-lab-runner` server implements a **stdio-based MCP server** that enables Claude Code to:
- Query and materialize prompt specs from the Notion Prompt Registry
- Read/write run artifacts (manifests, scores, reports)
- Update the Notion Prompt Versions database with run results
- List and manage prompts in the artifact directory structure

## Server Type: Stdio

The server uses **stdio transport** — it reads MCP protocol messages from stdin and writes responses to stdout. This is the simplest MCP server type and works well for local development.

### Setup

1. **Make executable:**
   ```bash
   chmod +x servers/prompt-lab-runner
   ```

2. **Test locally:**
   ```bash
   echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | ./servers/prompt-lab-runner
   ```

## Tool Contract

The server must implement these MCP tools (used by commands and agents):

### 1. `promptlab/registry-query`
Query the Notion Prompt Registry database with filtering.

**Input:**
```json
{
  "status": "Active|Archived|Draft",  // optional filter
  "limit": 50,
  "offset": 0,
  "search": "meeting-notes"           // search by prompt_id or description
}
```

**Output:**
```json
{
  "prompts": [
    {
      "prompt_id": "meeting-notes-extractor-v1",
      "title": "Meeting Notes Extractor",
      "description": "Extract action items from meeting transcripts",
      "status": "Active",
      "owner": "alice@company.com",
      "created_at": "2026-01-15T10:30:00Z",
      "updated_at": "2026-02-20T14:22:00Z",
      "notion_url": "https://notion.so/...",
      "latest_version": "0.2.1",
      "artifact_path": "/path/to/artifacts/prompts/meeting-notes-extractor-v1/"
    }
  ],
  "total": 47
}
```

### 2. `promptlab/materialize-prompt`
Download a prompt spec from Notion and materialize it locally.

**Input:**
```json
{
  "prompt_id": "meeting-notes-extractor-v1",
  "version": "0.2.1"  // optional; defaults to latest
}
```

**Output:**
```json
{
  "prompt_id": "meeting-notes-extractor-v1",
  "version": "0.2.1",
  "status": "success|not_found|error",
  "local_path": "/Users/josh/_agents/artifacts/prompts/meeting-notes-extractor-v1/",
  "files_created": [
    "PromptSpec.json",
    "prompt.md",
    "suite.json"
  ],
  "message": "Materialized from Notion"
}
```

### 3. `promptlab/read-artifact`
Read a run artifact (manifest, scores, report, or test output).

**Input:**
```json
{
  "prompt_id": "meeting-notes-extractor-v1",
  "run_id": "20260220-172534-judge1-run",
  "artifact": "manifest|scores|report|output",
  "case_id": "test-case-1"  // optional; for case-specific output
}
```

**Output:**
```json
{
  "prompt_id": "meeting-notes-extractor-v1",
  "run_id": "20260220-172534-judge1-run",
  "artifact": "manifest",
  "content": {...},  // Parsed JSON content
  "path": "/path/to/artifacts/prompts/.../runs/20260220-172534-judge1-run/manifest.json"
}
```

### 4. `promptlab/write-artifact`
Write a run artifact to disk.

**Input:**
```json
{
  "prompt_id": "meeting-notes-extractor-v1",
  "run_id": "20260220-172534-judge1-run",
  "artifact": "manifest|scores|report",
  "content": {...}  // JSON content to write
}
```

**Output:**
```json
{
  "status": "success|error",
  "path": "/path/to/artifacts/prompts/.../runs/.../manifest.json",
  "message": "Artifact written successfully"
}
```

### 5. `promptlab/list-runs`
List all runs for a prompt, sorted by creation time (newest first).

**Input:**
```json
{
  "prompt_id": "meeting-notes-extractor-v1",
  "limit": 20,
  "status": "success|failed|all"  // optional filter
}
```

**Output:**
```json
{
  "prompt_id": "meeting-notes-extractor-v1",
  "runs": [
    {
      "run_id": "20260220-172534-judge1-run",
      "created_at": "2026-02-20T17:25:34Z",
      "status": "success",
      "case_count": 15,
      "score": 0.87,
      "variant": "judge-1"
    }
  ]
}
```

### 6. `promptlab/notion-update-versions`
Update or create a row in the Notion Prompt Versions database.

**Input:**
```json
{
  "prompt_id": "meeting-notes-extractor-v1",
  "version": "0.2.1",
  "run_id": "20260220-172534-judge1-run",
  "status": "Active",
  "score": 0.87,
  "test_count": 15,
  "notes": "Improved edge case handling"
}
```

**Output:**
```json
{
  "status": "created|updated|error",
  "notion_url": "https://notion.so/...",
  "message": "Version row created/updated"
}
```

## Node.js Implementation Template

Here's a minimal Node.js MCP server template:

```javascript
// servers/prompt-lab-runner (Node.js executable)
#!/usr/bin/env node

const readline = require('readline');
const fs = require('fs');
const path = require('path');

// MCP Protocol helpers
class MCPServer {
  constructor() {
    this.requestId = 1;
    this.rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout,
      terminal: false
    });
  }

  start() {
    this.rl.on('line', (line) => {
      try {
        const message = JSON.parse(line);
        this.handleMessage(message);
      } catch (e) {
        this.sendError(-32700, 'Parse error');
      }
    });
  }

  handleMessage(msg) {
    if (msg.method === 'initialize') {
      this.sendResponse(msg.id, {
        protocolVersion: '2024-11-05',
        capabilities: {
          tools: {
            listChanged: true
          }
        },
        serverInfo: {
          name: 'prompt-lab-runner',
          version: '1.0.0'
        }
      });
    } else if (msg.method === 'tools/list') {
      this.sendResponse(msg.id, {
        tools: [
          {
            name: 'promptlab/registry-query',
            description: 'Query Notion Prompt Registry',
            inputSchema: { /* schema */ }
          },
          // ... other tools
        ]
      });
    } else if (msg.method === 'tools/call') {
      this.callTool(msg.id, msg.params);
    } else {
      this.sendError(msg.id, -32601, 'Method not found');
    }
  }

  callTool(id, params) {
    // Implement tool calls based on params.name
    // Return tool result with sendResponse(id, result)
  }

  sendResponse(id, result) {
    console.log(JSON.stringify({
      jsonrpc: '2.0',
      id,
      result
    }));
  }

  sendError(id, code, message) {
    console.log(JSON.stringify({
      jsonrpc: '2.0',
      id,
      error: { code, message }
    }));
  }
}

const server = new MCPServer();
server.start();
```

## Python Implementation

For a Python-based server, use the `mcp` package:

```bash
pip install mcp
```

Then create `servers/prompt-lab-runner` as a Python script.

## Environment Variables

The server can use these environment variables:

- `PROMPT_LAB_ARTIFACTS_DIR` — Path to local artifacts directory (default: `~/.prompt-lab/artifacts`)
- `NOTION_DATABASE_ID_REGISTRY` — Notion database ID for Prompt Registry
- `NOTION_DATABASE_ID_VERSIONS` — Notion database ID for Prompt Versions
- `NOTION_API_TOKEN` — Notion API authentication token (required)

## Integration with Commands

The commands in this plugin use these tools via MCP:

- **`/promptlab:test`** → Uses `registry-query`, `read-artifact`, `write-artifact`, `notion-update-versions`
- **`/promptlab:sync-notion`** → Uses `registry-query`, `materialize-prompt`
- **`/promptlab:writeback`** → Uses `read-artifact`, `notion-update-versions`

## Testing the Server

Test tool availability:

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | ./servers/prompt-lab-runner
```

Test a tool call:

```bash
echo '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"promptlab/registry-query","arguments":{"limit":5}}}' | ./servers/prompt-lab-runner
```

## Deployment

To use this server in Claude Code:

1. Implement the server (Node.js or Python)
2. Make it executable: `chmod +x servers/prompt-lab-runner`
3. Set environment variables in `.claude/plugin-name.local.md` or system environment
4. The plugin's `.mcp.json` will automatically load this server

## References

- [MCP Protocol Spec](https://spec.modelcontextprotocol.io)
- [MCP Server Examples](https://github.com/modelcontextprotocol/servers)
- [Notion API Docs](https://developers.notion.com)
