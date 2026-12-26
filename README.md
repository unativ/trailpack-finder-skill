# Trailpack Finder skill for AI agents

A skill that teaches an AI agent to find and compare hiking backpacks using [Trailpack Finder](https://trailpackfinder.com) data: 450 packs with maker specs, torso/hip fit ranges, weights and dated prices. Specs are sourced and never estimated.

## Install

Copy `SKILL.md` into your agent's skills directory (for example `~/.claude/skills/trailpack-finder/SKILL.md` for Claude Code), or point your agent at this repository.

## Or connect the MCP server directly

No key needed, streamable HTTP:

```sh
claude mcp add --transport http trailpack-finder https://trailpackfinder.com/mcp
```

Tools: `search_packs`, `compare_packs`. Also listed in the official MCP Registry as `io.github.unativ/trailpack-finder`.

## Or use the HTTP API

```sh
curl "https://trailpackfinder.com/api/packs?torso=19&wmax=1.1&sort=lightest&limit=5"
```

Docs: https://trailpackfinder.com/api/ · OpenAPI: https://trailpackfinder.com/openapi.json · Agent guide: https://trailpackfinder.com/llms.txt

Amazon links on Trailpack Finder are affiliate links. As an Amazon Associate, Trailpack Finder earns from qualifying purchases.
