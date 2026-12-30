# Calametra Agent Skills

Official skill instructions and MCP setup for using Calametra with AI coding agents (Claude Code, Cursor, Codex, Antigravity).

## Quick Install

Copy `SKILL.md` into your agent's skills directory (for example `~/.agents/skills/calametra/SKILL.md` or `.claude/skills/calametra/SKILL.md`).

## Hosted MCP Endpoint

Point any MCP-capable agent at:

```json
{
  "mcpServers": {
    "calametra": {
      "url": "https://api.calametra.com/mcp",
      "headers": {
        "Authorization": "Bearer ${CALAMETRA_API_TOKEN}"
      }
    }
  }
}
```

## Documentation

- Docs: https://docs.calametra.com
- LLM index: https://docs.calametra.com/llms.txt
- SDK walkthrough: https://docs.calametra.com/guides/sdk-walkthrough/

## License

MIT
