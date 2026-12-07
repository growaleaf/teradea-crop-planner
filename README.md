# Harvest Moon: Echoes of Teradea Crop & Mutation Planner

Static page. Shows all 160 crops and soil mutations in Harvest Moon: Echoes of Teradea &mdash; family, soil, best season, days to grow, harvests, shipping price, seed price, and derived profit per harvest and per day. Filter by family, soil or season, search by name, or sort by any column. A family view shows a base crop and every one of its regional mutations side by side.

## Data

Parsed from `../source.html` (page 1, 104 items) and `../source_p2.html` (page 2, 56 items) &mdash; bloxodes.com/wiki/harvest-moon-echoes-of-teradea/crops and /crops/page/2, fetched 2026-12-07 &mdash; via `../parse.py` into `../parsed.json`, then converted into `data.js` by `../build_data.py`.

All 160 rows parsed; 21 crop families, each family 2+ members (a base crop plus at least one soil mutation). 5 crops (Desert Herb, Desert Corn, Desert Lettuce, Desert Dragon Pineapple, Sand Kale) have no seed price in the source (the source lists `-`) &mdash; they are obtained only by growing their parent crop, never bought &mdash; so their profit columns show a dash rather than a guessed number.

Profit per harvest is shipping price minus seed price for one harvest. Profit per day divides that by days to grow, counting only the first harvest &mdash; it understates crops that regrow (the Harvests column states the regrow interval, e.g. "2, regrows in 2 days"), which keep earning from the same seed afterward.

## Files

- `index.html` &mdash; the page
- `data.js` &mdash; the 160 crops, also usable from Node via `module.exports`
- `test.js` &mdash; known-answer tests, run with `node test.js`

## Caveat

Single source, game version unstated. Shipping price, seed price and growth days may change with game updates. Verify in game before committing real playtime.
