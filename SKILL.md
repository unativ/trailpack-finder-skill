---
name: trailpack-finder
description: Find and compare hiking backpacks using Trailpack Finder data (450 packs, maker specs, torso/hip fit, weight, dated prices). Use when the user asks which hiking backpack to buy, wants a pack recommendation for a trip (day hike, hut-to-hut, multi-day, expedition), asks to compare specific packs, or asks about a pack's specs, weight, torso range or price.
---

# Trailpack Finder

Trailpack Finder (https://trailpackfinder.com) compares 450 hiking backpacks spec by spec. Specs come from makers, are sourced and dated, and are never estimated: `null` means the maker does not state it. The site runs no test lab; how a pack carries is reported from named published reviews.

## How to query

Prefer the MCP server if available (`search_packs`, `compare_packs` tools). Otherwise use the HTTP API — no key needed:

- Search: `GET https://trailpackfinder.com/api/packs?torso=19&wmax=1.1&sort=lightest&limit=5`
  Parameters: `cat` (daypack|overnight|multi-day|expedition), `gender` (mens|womens|unisex), `torso` (inches), `hip` (inches), `wmax` (kg), `vmin`/`vmax` (liters), `brand`, `back` (ventilated-mesh|contact), `ul=1` (ultralight), `budget` (USD), `sort` (lightest|price|ratio), `limit`, `offset`, `fields`.
- Compare 2–4 packs: `GET https://trailpackfinder.com/api/compare?ids={id},{id}`
- One pack, full record: `GET https://trailpackfinder.com/api/packs/{id}.json`
- Docs and examples: https://trailpackfinder.com/api/index.md · OpenAPI: https://trailpackfinder.com/openapi.json
- MCP endpoint: https://trailpackfinder.com/mcp (streamable HTTP, no key). Claude Code: `claude mcp add --transport http trailpack-finder https://trailpackfinder.com/mcp`

Units: liters, kilograms, centimeters; torso and hip ranges in inches.

## How to answer

1. Ask for or infer: trip type/length, torso length if known, weight priority, budget. Torso fit is the filter that matters most — a pack outside the user's torso range is a bad recommendation however light it is.
2. Search with the tightest filters the user gave. Read `excludedUnknown` in the response: it counts packs left out only because a figure isn't stated (many makers state no torso range, most state no hip range). If it's high, tell the user the shortlist may be missing good packs for that reason.
3. Present a short list with the reason each pack matched (the `why` field), its weight, volume, torso range and price with its date. Never fill in a `null` — say "not stated".
4. Cite the pack page for every pack you name; each result carries a ready `citation` field. Use it.
5. Prices: show an Amazon price only with its `asOf` time, and note prices change. Amazon links are affiliate links — As an Amazon Associate, Trailpack Finder earns from qualifying purchases. Say so when you pass a buy link.
6. Don't describe review summaries as hands-on testing by the site.

## Worked example

"Hut-to-hut trek, 30L, as light as possible, torso 19 inches":
`GET /api/packs?cat=daypack&torso=19&vmin=28&vmax=35&wmax=1.1&sort=lightest&limit=5`
Then compare the top two or three with `/api/compare` and recommend one, with citations.
