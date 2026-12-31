# Trailpack Finder skill for AI agents

A skill that teaches an AI agent to find and compare hiking backpacks using [Trailpack Finder](https://trailpackfinder.com) data: maker specs, torso/hip fit ranges, weights and dated prices for 766 packs sold today (counted on 2026-12-31; `total` in [this answer](https://trailpackfinder.com/api/packs?limit=1) is the current number). Specs are sourced and never estimated.

## Install

Copy `SKILL.md` into your agent's skills directory (for example `~/.claude/skills/trailpack-finder/SKILL.md` for Claude Code), or point your agent at this repository.

## Try it

- "Find the lightest hiking packs that fit a 19 inch torso and weigh under 1.1 kg."
- "Which packs from 50 to 65 liters take a bear canister?"
- "My torso is 16 inches. Which packs from 45 to 60 liters fit me, and in which size?"
- "I like the Osprey Exos 58. What else should I look at?"
- "Compare the Osprey Exos 58 and the Atmos AG 65."

More, with the request behind each: [SKILL.md](SKILL.md). With today's counts: https://trailpackfinder.com/llms.txt

## Or connect the MCP server directly

No key needed, streamable HTTP:

```sh
claude mcp add --transport http trailpack-finder https://trailpackfinder.com/mcp
```

Tools: `search_packs`, `find_fit`, `lightest_packs`, `get_alternatives`, `compare_packs`, `search_guides`, `read_guide`. The guides are also MCP resources. Also listed in the official MCP Registry as `io.github.unativ/trailpack-finder`.

## Or use the HTTP API

```sh
curl "https://trailpackfinder.com/api/packs?torso=19&wmax=1.1&sort=lightest&limit=5"
```

Docs: https://trailpackfinder.com/api/ · OpenAPI: https://trailpackfinder.com/openapi.json · Agent guide: https://trailpackfinder.com/llms.txt

Amazon links on Trailpack Finder are affiliate links. As an Amazon Associate, Trailpack Finder earns from qualifying purchases.
