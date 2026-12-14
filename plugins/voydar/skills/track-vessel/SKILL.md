---
name: track-vessel
description: Use when the user asks where a ship is now, where it has been, or what it has been doing ("where is the Ever Given", "track IMO 9811000", "last port of call for this tanker"). Resolves the vessel to an IMO or MMSI, reads its current status and last position with the fix age, then its recent track and dated port calls through the Voydar connector, with sources and attribution.
---

# Where is this vessel? (Voydar)

## 1. Resolve the vessel

- Given an IMO number, an MMSI or a Voydar vessel link, use it directly.
- Given a name, call `voydar:search_entities` with `kinds: ["vessel"]`. Show the candidates (name, IMO, MMSI) and ask which one when more than one fits. A name match is not an identification: confirm the IMO before stating facts about a ship.

## 2. Current status

Call `voydar:get_vessel_status` with the IMO or MMSI. Report:

- **Last position**: latitude and longitude, speed, course, navigational status, the position time in UTC, and the **fix age** (now minus the position time, for example "reported 3 h 20 min ago at 14:05 UTC on 12 March"). Name the source of the position.
- **In port now**: the port and arrival time when the result says so.
- **ETA**: only when one is served; it is derived by Voydar, so give its method and confidence.
- **Latest reported port call**: give its date. When `recent` is false, present it as a dated historical record, never as where the ship is or was lately.
- **Active sanctions designations**: the count; for detail, use the sanctions-check skill.

## 3. Movement over time (when the user wants more than "where is it now")

- `voydar:get_vessel_track` with `hours` (default 24) or `from`/`to` (at most 7 days per call). Summarize the path: start and end positions with times, ports or waters passed, speed changes, gaps between fixes. Every plan covers the last 24 hours; longer windows depend on the plan's history and cost more credits, so ask before reaching far back.
- `voydar:get_port_calls` with `vessel`. Without `days`, it returns the newest reported calls on record, which can be years old: read `reportedPortCallsPeriod` and each call's `recent` flag before calling anything recent. With `days` (or `from`/`to`), it returns the dated history in that window. Say whether each call is authority-reported (`evidenceClass: "reported"`) or AIS-detected (`"derived"`, with its method).

## 4. Present it honestly

- Give dates and times on every position and call. Positions from terrestrial AIS can be hours or days old for ships far from shore; say how old the fix is rather than implying it is live.
- AIS positions and AIS-detected port calls appear only where Voydar is permitted to serve them. Show the `attribution` strings the result carries wherever you show the data (AISstream positions carry "AIS data: AISstream.io").
- Anything listed under `withheld` exists but may not be served through the API: say it is withheld and why, and never estimate it. `noData` means nothing is on record.
- Link the vessel's Voydar `page` so the user can see the map and history.

## 5. Follow-ups

- For ownership, inspections, emissions and sanctions in one write-up, use the sanctions-check skill (vessel due-diligence brief).
- To get alerts when the ship arrives or departs, use the follows-and-alerts skill, and only if the user asks.
- If a tool reports a plan limit (history beyond the plan, credits used up), tell the user plainly what the limit is and share the link the tool returns.
