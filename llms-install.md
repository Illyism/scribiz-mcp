# Scribiz MCP Server: Automated Installation Guide

This guide is written for AI coding agents (Claude Code, Cursor, Codex, Windsurf, Cline, VS Code, Antigravity) to connect the hosted Scribiz MCP server at `https://scribiz.com/mcp`.

## What this server does

Scribiz (`https://scribiz.com/mcp`) is a remote Streamable HTTP MCP server that gives an AI agent the context of any public video link (YouTube, TikTok, Instagram, X, Vimeo, podcasts): spoken transcript with timestamps, summary, chapters, ranked keyword search with timestamp links, and (with an API key) speaker labels, on-screen OCR for slides and code, and YouTube caption batches.

## Prerequisites

None for the hosted server. It uses Streamable HTTP (`https://scribiz.com/mcp`), supports OAuth 2.1, and includes a keyless free daily allowance (no account or API key required to start).

## Installation

### Claude Code Plugin (MCP server + 3 skills)

```text
/plugin install scribiz --marketplace Illyism/scribiz-mcp
```

### Claude Code MCP server only

```bash
claude mcp add --transport http scribiz https://scribiz.com/mcp
```

### Cursor / Windsurf / Cline (`mcpServers` JSON)

```json
{
  "mcpServers": {
    "scribiz": {
      "url": "https://scribiz.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "scribiz": {
      "type": "http",
      "url": "https://scribiz.com/mcp"
    }
  }
}
```

### Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.scribiz]
url = "https://scribiz.com/mcp"
```

## Verify the installation

Call `get_video_context` with `url: "https://www.youtube.com/watch?v=jNQXAC9IVRw"`. A working install returns the title, duration, summary, and timestamped moments for "Me at the zoo".
