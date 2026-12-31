---
name: trailpack-finder
description: Find and compare hiking backpacks using Trailpack Finder data (hundreds of current packs, maker specs, torso/hip fit, weight, dated prices). Use when the user asks which hiking backpack to buy, wants a pack recommendation for a trip (day hike, hut-to-hut, multi-day, expedition), asks to compare specific packs, or asks about a pack's specs, weight, torso range or price.
---

# Trailpack Finder

Trailpack Finder (https://trailpackfinder.com) compares hiking backpacks spec by spec: 766 packs sold today, counted on 2026-12-31. The catalog grows every week; for the current number, read `total` in https://trailpackfinder.com/api/packs?limit=1 and quote that, not this one. Specs come from makers, are sourced and dated, and are never estimated: `null` means the maker does not state it. The site runs no test lab; how a pack carries is reported from named published reviews.

## How to query

Prefer the MCP server if available (`search_packs`, `compare_packs` tools). Otherwise use the HTTP API — no key needed:

- Search: `GET https://trailpackfinder.com/api/packs?torso=19&wmax=1.1&sort=lightest&limit=5`
  Parameters: `cat` (daypack|overnight|multi-day|expedition), `gender` (mens|womens|unisex), `torso` (inches), `hip` (inches), `wmax` (kg), `vmin`/`vmax` (liters), `brand`, `back` (ventilated-mesh|contact), `ul=1` (ultralight), `bear=1` (takes a bear canister), `rain` (waterproof|sealedSeams|waterproofFabric|rainCover), `open` (roll-top|lid|drawstring|zip), `budget` (USD), `sort` (lightest|price|ratio), `limit`, `offset`, `fields`.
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

## Prompts and the requests that answer them

- "Find the lightest packs that fit a 19 inch torso and weigh under 1.1 kg."
  `GET /api/packs?torso=19&wmax=1.1&sort=lightest&limit=5`
- "I'm walking hut to hut in summer. Which women's or unisex packs from 20 to 30 liters have a suspended mesh back?"
  `GET /api/packs?gender=womens,unisex&vmin=20&vmax=30&back=ventilated-mesh&sort=lightest&limit=5`
- "Which packs from 50 to 65 liters take a bear canister, lightest first?"
  `GET /api/packs?bear=1&vmin=50&vmax=65&sort=lightest&limit=5`
- "Which 35 to 45 liter packs come with a rain cover and cost under $200?"
  `GET /api/packs?vmin=35&vmax=45&rain=rainCover&budget=200&sort=price&limit=5`
- "Compare the Osprey Exos 58 and the Atmos AG 65."
  `GET /api/compare?ids=osprey-exos-58,osprey-atmos-ag-65`

## Worked example

"Hut-to-hut trek, as light as possible, torso 19 inches":
`GET /api/packs?cat=daypack&torso=19&vmin=20&vmax=30&wmax=1.1&sort=lightest&limit=5`
Then compare the top two or three with `/api/compare` and recommend one, with citations.
