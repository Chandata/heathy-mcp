# Heathy — nutrition data (MCP server)

[![heathy-mcp MCP server — quality and maintenance score on Glama](https://glama.ai/mcp/servers/Chandata/heathy-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Chandata/heathy-mcp)

Nutrition for **more than 1,200 plant foods** (whole foods, their flours, common plant oils
and cocoa powder) and **39 Ayurvedic herbs**, drawn from **30 food-composition tables covering 26 countries** plus West Africa,
the Pacific and FAO's global biodiversity table — including **IFCT 2017 (India)**.
`lookup_food` is free to anyone; searches, rankings, herbs, recipes and nutrition-claim
checks are part of the [Heathy app](https://app.heathy.org).

**Endpoint:** `https://mcp.heathy.org/mcp` — Streamable HTTP (JSON-RPC 2.0)
**Website:** <https://heathy.org> · **Contact:** hello@heathy.org
**Operated by** CCT Technologies Ltd (England & Wales, company no. 06337577)
**`lookup_food` is free** — no key, no sign-up.

> This repository contains no server code — only the manifest, these notes and a
> `Dockerfile`. The server is hosted; there is nothing to install. The `Dockerfile`
> only bridges stdio to the hosted endpoint, for directories that inspect servers in
> a container.

---

## What makes it different

Most nutrition APIs hand back a single number from a single national table. This one
returns the number *and its provenance*:

- the **median** across the datasets that have the food,
- **how many** sources contributed and **which** ones,
- the **min–max spread** between them, and every source's own value.

So an agent can cite a figure instead of asserting it, and can tell when the sources
disagree. Guava vitamin C, for example, comes back as `222 mg` — the median of
**13 tables**, ranging `68–273` — with 20 national values listed side by side.
That spread is real: soil, cultivar and analytical method differ between countries,
and it is worth knowing before stating a figure as fact.

**Indian foods are covered from IFCT 2017**, so questions about karela, horse gram or
millets are answered from Indian data rather than a US substitute.

### How far the cross-checking goes

Be aware of coverage when you use the data:

- **Fewer than half the foods** are held by two or more tables — up to 26 for common
  produce.
- **More than half** come from a **single table**. Their `sources` count is `1`; there is
  nothing to cross-check them against. Use `min_sources` on `nutrient_ranking` to
  keep these out of a ranking; they are then listed beside it.
- Some tables' licences allow their figures to be **shown but not averaged**. Those
  values appear under `by_source` but are not folded into the median, which is why
  `sources` can be lower than the number of values listed.

## Connecting

Add to any MCP client that supports remote servers:

```json
{
  "mcpServers": {
    "heathy": {
      "type": "streamable-http",
      "url": "https://mcp.heathy.org/mcp"
    }
  }
}
```

No API key, no signup, for `lookup_food`. A service card describing the server is at
<https://mcp.heathy.org/.well-known/mcp/server-card.json>.

## Tools

### `lookup_food`

Full per-100 g nutrient profile for a whole plant food, flour, common plant oil or cocoa
powder, with provenance.

| Argument | Type | |
|---|---|---|
| `food` | string | **required** — slug, common name, or regional alias |
| `nutrients` | string[] | optional — limit to specific nutrients rather than the full profile |

The full profile covers about 130 nutrients, plus a research tier marked
`tier: "research"` (thin coverage, or a restatement of another nutrient).

What comes back when the name is not an exact match:

- **An everyday name** ("potato", "kela", "besan") opens the food most national tables
  carry. When the match was loose, the answer says so in `matched_from`, with the other
  foods it could have meant.
- **Everyday nutrient names** ("fiber", "omega 3", "calories", "vit c") are understood. A
  name that is not is listed in `unrecognised_nutrients`; the rest of the answer is returned.
- **A cooked or prepared form** ("lentils boiled", "brown rice cooked") is refused, and the
  reply names the unprepared food that is held. The unprepared figures are not returned in
  its place: per 100 g they are a different food. Estimated cooked values are part of
  the Heathy app (`lookup_cooked_food`).
- **A food that is not held** — animal foods, other foods made from plants (tofu, pasta,
  sugar), refined wheat flours — gets a reply saying which of those it is.
- **"oil" on its own** gets a reply saying several plant oils are held, each under its own name.

### In the Heathy app

Since 0.8.0 the other tools are part of the [Heathy app](https://app.heathy.org) and
answer only its own assistant, **Ask Heathy**, for subscribers. An outside client sees
`lookup_food` alone in `tools/list`, and a call to one of these gets a short reply saying
so. No subscriber handles a key.

| Tool | What it answers in the app |
|---|---|
| `search_foods` | A name to a food or herb, including Hindi, Sanskrit and botanical aliases |
| `nutrient_ranking` | "Highest in iron / vitamin C / calcium", with thinly sourced values kept out on request. Plant oils and cocoa powder are not ranked |
| `herb_monograph` | Ayurveda and European herbal tradition: traditional use and research kept apart, with a safety section every time |
| `check_claim` | Which GB/EU and US nutrition claims the published data supports for a raw whole food, unfortified flour, plant oil or cocoa powder |
| `search_recipes`, `get_recipe` | Nearly 200 original raw vegan recipes, nutrition computed from the same data |
| `health_topic` | The nutrients behind a goal or condition, and what the evidence does and does not support |
| `lookup_cooked_food` | Estimated per-100 g values for 23 boiled foods, from USDA retention factors and cooking yields |

## Examples

| Call | Result |
|---|---|
| `lookup_food("guava", ["vitamin-c"])` | 222 mg · median of 13 tables · range 68–273 |
| `lookup_food("besan", ["protein"])` | `chickpea-flour` · 22.39 g · 3 tables |
| `lookup_food("lentils boiled")` | refused — names `lentil-whole-brown`, held unprepared |
| `lookup_food("karela")` | bitter gourd, from IFCT 2017 and other tables |

## Response shape

Every tool returns the same envelope:

```jsonc
{
  "data":        { /* the payload */ },
  "attribution": ["USDA FoodData Central …", "IFCT 2017, ICMR–NIN …"],
  "source_url":  "https://heathy.org/food/guava-flesh-only-raw/",
  "disclaimer":  "Informational only — not medical advice.",
  "license":     "https://heathy.org/terms/"
}
```

Each response includes `attribution`, `disclaimer` and `source_url`; herb responses
also include a `safety` block with cautions, pregnancy guidance and drug interactions.
The terms at <https://heathy.org/terms/> ask that figures you republish carry the
attribution.

## Data sources

**Americas** — USDA FoodData Central (Foundation Foods and SR Legacy) · Canadian
Nutrient File · TACO (Brazil) · INCMNSZ (Mexico) · ARGENFOODS (Argentina)

**Europe** — UK CoFID · ANSES-Ciqual (France) · BLS (Germany) · Frida (Denmark) ·
Matvaretabellen (Norway) · Livsmedelsverket (Sweden) · Fineli (Finland) · NEVO
(Netherlands) · CREA (Italy) · Swiss FCDB · NutriData (Estonia)

**Asia** — **IFCT 2017 (ICMR–NIN, India)** · MEXT (Japan) · China CFCT · Korea MFDS ·
Singapore SG FoodID · Pakistan FCT · Sri Lanka FCT

**Africa and Oceania** — FAO/INFOODS WAFCT (West Africa) · Kenya KFCT · Ethiopia
EFCT · Australia AFCD (FSANZ) · Pacific Nutrient Database

**Global** — FAO/INFOODS BioFoodComp · open-licence (CC BY) research papers for foods
no national table covers · Phenol-Explorer (polyphenol content, shown but not averaged)

Full credits and licence terms: <https://heathy.org/sources/>

## Licence and terms

The files in this repository (documentation, manifest and Dockerfile) are released under
the [MIT licence](LICENSE). That licence covers this repository only. Composition figures
come from the published tables above, each under its own terms, and are credited per
response and at the link above. The reconciliation, recipes, herb monographs and
original content are © Heathy — see <https://heathy.org/terms/>. Use of the hosted
service at mcp.heathy.org is governed by those terms.

**Not medical advice.** The data is informational and does not diagnose or treat
anything. A 100% raw-vegan diet does not supply adequate vitamin B12 or vitamin D.
