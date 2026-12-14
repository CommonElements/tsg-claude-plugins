---
name: port-briefing
description: Use when the user asks what is happening at a port, which ships called there, or how busy a canal or strait is ("arrivals at Rotterdam this week", "brief me on NLRTM", "port activity at Helsinki", "Suez transits"). Resolves the port to its UN/LOCODE, reads its profile, warnings and dated port calls, and states each coverage limit the Voydar connector flags.
---

# Port activity briefing (Voydar)

## 1. Resolve the port

Ports are identified by a five-character UN/LOCODE (for example `NLRTM` for Rotterdam). Given a name, call `voydar:search_entities` with `kinds: ["port"]` and confirm the right one when several match (many cities share names).

## 2. Port profile

Call `voydar:get_port` with `unlocode`. Use what it returns:

- **Harbour details** (NGA World Port Index) when present.
- **Navigational warnings**: give each warning's issuer and `asOf` date. When `stale` is true, say the list has not updated recently and do not call the warning in force.
- **AIS activity** (ships in port now, arrivals and departures in 24 hours, calls in 7 and 30 days): derived by Voydar from AIS. Report it when served, with the attribution the result carries; when it is listed under `withheld`, say so.
- **Reported turnaround** and **reported arrivals by origin** (only where the port authority publishes its calls): present them as "reported by <authority>, calculated by Voydar". Never compute an all-ships figure where the result withholds one.

## 3. Port calls

Call `voydar:get_port_calls` with `port`:

- Without `days`: the newest calls the authority has published, however old. Read `reportedPortCallsPeriod`; when `historical` is true, present them as dated historical records, never as recent activity.
- With `days` (or `from`/`to`): the dated calls in that window, paginated with `nextCursor`. How far back depends on the user's plan; if the tool reports `history_not_in_plan`, tell the user the limit plainly.

Group the calls by day or by vessel type, name notable vessels with their IMO, and mark each call as authority-reported or AIS-detected.

## 4. Canals and straits

For a canal or strait (Suez, Panama, Kiel, Bosphorus, Dover, Gibraltar, Singapore and others), call `voydar:get_chokepoint_transits`, optionally with `waterway`. Transit counts (24 hours, 7 days, 30 days, by direction, trend, queue) are a derived fact with a stated method and confidence; report them that way. Some waterways have little terrestrial AIS coverage: when counts are withheld, missing or flagged as low coverage, say so instead of reading a low count as low traffic.

## 5. Write the brief

1. One-sentence headline with the period it covers.
2. Arrivals and notable calls, each dated.
3. Warnings with their as-of dates.
4. Coverage limits: everything the tools listed under `withheld`, `noData` or `unavailable`, in plain words.
5. Sources and the `attribution` strings, plus the port's Voydar `page`.

If the server offers the `port_activity_brief` prompt, it follows the same shape.
