# git_exercise

This repo is configured for building [n8n](https://n8n.io) workflows with Claude Code,
using [czlonkowski](https://github.com/czlonkowski)'s **n8n-mcp** server and **n8n-skills** pack.

## What's installed

### n8n-mcp (MCP server)
Configured in [`.mcp.json`](./.mcp.json). It runs `npx n8n-mcp` over stdio and gives Claude
access to 2,150+ n8n nodes with their documentation, properties, and operations.

Currently set to **documentation-only mode** (no n8n instance required). To enable **full
management mode** (create/update/execute workflows on your own n8n instance), add your
instance URL and API key to the `env` block in `.mcp.json`:

```json
"N8N_API_URL": "https://your-n8n-instance.com",
"N8N_API_KEY": "your-api-key"
```

For a local n8n instance, use `http://localhost:5678`.

Source: https://github.com/czlonkowski/n8n-mcp

### n8n-skills (Claude Code skills)
15 expert skills installed under [`.claude/skills/`](./.claude/skills/). They teach Claude
to build flawless n8n workflows — expression syntax, node configuration, the n8n-mcp tools,
validation, error handling, AI agents, sub-workflows, Code nodes, self-hosting, and more.
Start with `using-n8n-mcp-skills`, which routes to the right specialist skill.

Source: https://github.com/czlonkowski/n8n-skills

## Getting started

Reload/restart Claude Code so it picks up the MCP server and skills, then ask it to build
an n8n workflow — the skills activate automatically.
