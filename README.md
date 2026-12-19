# Scribiz: YouTube & Video MCP Server + Agent Skills

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-illyism-scribiz-mcp-add428ba/badge.svg)](https://www.tensorblock.co/mcp/servers/github-illyism-scribiz-mcp-add428ba)

Give **Claude, Claude Code, Cursor, Codex, VS Code, Windsurf, and Antigravity** full context on any public video link: **transcripts, summaries, chapters, ranked timestamp search, and on-screen OCR for slides and code**. Works with YouTube, TikTok, Instagram, X, Vimeo, and podcasts. Hosted at `https://scribiz.com/mcp`, free to start with no account and no API key.

```bash
# Install the Claude Code plugin (hosted MCP server + 3 video skills)
/plugin install scribiz --marketplace Illyism/scribiz-mcp

# Or connect the hosted MCP server directly
claude mcp add --transport http scribiz https://scribiz.com/mcp
```

[![Scribiz video MCP server: give your agent the video, not a pasted transcript. Play the 48 second demo.](assets/demo.jpg)](https://dl.scribiz.com/scribiz-mcp-demo-v2.mp4)

Watch the [48 second demo](https://dl.scribiz.com/scribiz-mcp-demo-v2.mp4). Every response shown is a live call to `https://scribiz.com/mcp`.

This repository contains the plugin manifest, agent skills, and setup configs for the hosted Scribiz MCP server (`https://scribiz.com/mcp`).

## Why Scribiz instead of pasting raw transcripts

| Approach | Token cost on a 1-hour video | Clickable timestamps | Slides & code on screen | Prompt-injection safety |
| --- | --- | --- | --- | --- |
| Pasting a raw transcript | ~15,000 to 25,000 tokens upfront | Manual | None | None |
| Basic YouTube caption scrapers | Full caption dump | Approximate only | None (fails on videos without captions) | None |
| **Scribiz MCP + Skills** | **Under ~2,000 tokens** for overview, then search + targeted excerpts | Exact links returned by tools | **Watch OCR** (with API key) + model fallback when captions are missing | Wraps all video text with `untrusted_content: true` boundaries |

You paste a video link into chat. Your agent calls `get_video_context` for a compact summary and chapter map, runs `search_video` to jump straight to the relevant moments, and reads only the exact transcript window via `get_transcript` (`from` / `to`).

## Included skills (3)

Installing the plugin (or `npx skills add Illyism/scribiz-mcp`) gives your agent three workflows:

| Skill | What it does | Example prompt |
| --- | --- | --- |
| [`video-context`](skills/video-context/SKILL.md) | Context-first video reading: overview -> search -> targeted transcript quotes with exact timestamp links and prompt-injection safety | *"Summarize this YouTube talk and quote where they discuss latency with timestamp links"* |
| [`video-to-notes`](skills/video-to-notes/SKILL.md) | Converts lectures, podcasts, or coding demos into structured Markdown study notes, executive briefs, or step-by-step docs | *"Turn this 45-minute demo into step-by-step Markdown docs with timestamps"* |
| [`youtube-research`](skills/youtube-research/SKILL.md) | Compares claims across 2+ YouTube videos in a cited evidence table, or runs YouTube caption lookups and playlist/channel batches (with API key) | *"Compare these 3 YouTube reviews and table where they agree or disagree with timestamps"* |

## How to install

The hosted server at `https://scribiz.com/mcp` needs no account and no API key to start.

### Claude Code plugin (MCP server + 3 skills)

In Claude Code (2.1.275+):

```text
/plugin install scribiz --marketplace Illyism/scribiz-mcp
```

Or add the marketplace once, then install:

```text
/plugin marketplace add Illyism/scribiz-mcp
/plugin install scribiz@scribiz-mcp
```

Use either the plugin or `claude mcp add` below, not both. Other Agent Skills clients (Cursor, Codex, Antigravity, OpenCode, Windsurf) can install the 3 skills via:

```bash
npx skills add Illyism/scribiz-mcp
```

### Claude Code (MCP server only)

```bash
claude mcp add --transport http scribiz https://scribiz.com/mcp
```

Run `/mcp` inside Claude Code to verify the connection and tools.

### Claude Desktop and claude.ai

Open **Customize -> Connectors**, select **+ Add -> Add custom connector**, and enter:

- **Name:** `Scribiz`
- **URL:** `https://scribiz.com/mcp`
- **Authentication:** No sign in (or sign in via OAuth for Pro features)

### Cursor

Add to `~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "scribiz": { "url": "https://scribiz.com/mcp" }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "scribiz": { "type": "http", "url": "https://scribiz.com/mcp" }
  }
}
```

### Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.scribiz]
url = "https://scribiz.com/mcp"
```

## Try it

Ask your agent:

```text
Summarize https://www.youtube.com/watch?v=jNQXAC9IVRw, then find where they talk about the trunks and quote it with a timestamp link.
```

This is the 19-second public video "Me at the zoo". You will see `get_video_context`, then `search_video`, and a grounded answer with a clickable timestamp link.

## MCP tools

### Core read-only tools (no API key required)

| Tool | What it does |
| --- | --- |
| `get_video_context` | Title, duration, language, summary, chapters, and key moments with timestamp links (`brief` stays under ~2,000 tokens). |
| `search_video` | Ranked keyword search across the transcript, chapters, key moments, and on-screen notes with timestamp links. Free after first read. |
| `get_transcript` | Paginated verbatim transcript (`txt`, `md`, `srt`, `vtt`, or `json`) with `from`/`to` time bounds, optional pause removal, and filler-word removal. |
| `get_job` | Resumes an in-progress transcription job that returned `status: "processing"` and a `job_id`. |

### Additional tools with a Scribiz API key or OAuth

Connecting an account unlocks speaker labels, **Watch** on-screen OCR (`watch: true` for slides, terminals, and code), job history (`list_transcripts`, `list_jobs`, `delete_jobs`), and YouTube caption & playlist/channel batch tools (`preview_youtube_captions`, `get_youtube_captions`, `start_youtube_caption_batch`, `get_youtube_caption_batch`, `cancel_youtube_caption_batch`, `resume_youtube_caption_batch`).

Full schemas and parameters: [MCP tools reference](https://scribiz.com/docs/mcp/tools?ref=github-mcp).

## Free allowance and API keys

Without an account or key:

- **1 free video per day** (up to 2 hours, shared with the free web tool) plus **30 caption lookups per day**.
- **Previously processed videos** return instantly from cache at no cost.
- **Videos without captions** fall back to a model reading of the public link (approximate timestamps; no speaker labels or on-screen OCR).

A free Scribiz account includes **30 minutes/month** plus **30 YouTube caption credits** on sign-up. Generate a key in the [Scribiz dashboard](https://scribiz.com/dashboard?ref=github-mcp) and pass it as a bearer header:

```bash
claude mcp add --transport http scribiz https://scribiz.com/mcp --header "Authorization: Bearer YOUR_SCRIBIZ_KEY"
```

See [connection modes](https://scribiz.com/docs/mcp/connection-modes?ref=github-mcp) and [limits and cost](https://scribiz.com/docs/mcp/limits?ref=github-mcp).

## Privacy and security

- **What is sent where:** Your agent sends the public video URL and tool arguments to `scribiz.com`. Scribiz fetches public captions when available or processes the public video via Google's Gemini API for transcription, summaries, and (when Watch is enabled) low-resolution frame OCR. Nothing is uploaded from your local disk. See the [privacy policy](https://scribiz.com/privacy).
- **Prompt-injection protection:** All text extracted from a video is wrapped between `=== BEGIN UNTRUSTED VIDEO TEXT [id] ===` and `=== END UNTRUSTED VIDEO TEXT [id] ===` with `untrusted_content: true`. See [MCP security](https://scribiz.com/docs/mcp/security?ref=github-mcp).

## FAQ

### Does Scribiz work on videos without YouTube captions?
Yes. When captions are unavailable, Scribiz transcribes the public video link automatically and notes the timing accuracy in the tool output.

### Can the hosted MCP server read local video or audio files on my computer?
No. The hosted server at `https://scribiz.com/mcp` accepts public `http(s)` links only. For local files, upload them on the web at [scribiz.com](https://scribiz.com/?ref=github-mcp) or use the Apple Silicon Mac app at [scribiz.com/download](https://scribiz.com/download?ref=github-mcp).

### Do I need an API key to try it?
No. Connect `https://scribiz.com/mcp` (or install this plugin) and start immediately with the free daily allowance.

## Links

- [Scribiz Video MCP page](https://scribiz.com/video-mcp?ref=github-mcp)
- [MCP documentation](https://scribiz.com/docs/mcp?ref=github-mcp)
- [Web transcription tool](https://scribiz.com/?ref=github-mcp) and [Mac app](https://scribiz.com/download?ref=github-mcp)
- [Privacy policy](https://scribiz.com/privacy) and [Terms of service](https://scribiz.com/terms)

Built by [Ilias Ism](https://il.ly).
