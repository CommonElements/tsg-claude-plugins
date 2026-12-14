---
name: sanctions-changes
description: Use when the user asks what changed on the sanctions lists, which vessels were newly designated or delisted recently, or wants a compliance-team update on vessel sanctions ("new OFAC vessel designations this month", "any delistings in the last two weeks", "did anything change for my ships"). Reads recent designation and delisting events through the Voydar connector, then screens the user's own vessels by identifier.
---

# Sanctions change monitoring (Voydar)

## 1. Read what moved

Call `voydar:get_sanctions_changes` with `days` (default 30, at most 90), and `lists` if the user cares about specific lists. Each event gives the list, whether the vessel was designated or delisted, the date, the listed name, IMO, MMSI, flag, programme and the list's `sourceUrl`.

Changes count only from when Voydar began tracking each list; a list's first load is not a change. Say this when the user asks about a period that may predate tracking.

## 2. Summarize

- Group by list, then by designated and delisted, newest first.
- Give each vessel's listed name with its IMO (or MMSI when no IMO is listed) and the date.
- Link each event's `sourceUrl` and tell the user to verify each change at the list publisher before acting on it.
- When nothing changed in the window, say so with the window's dates.

## 3. Check the user's own vessels (when they have a list)

If the user gives vessels they care about, or asks whether the changes affect them:

1. Resolve names to IMO numbers with `voydar:search_entities`; confirm when several match.
2. Call `voydar:screen_vessels` with those identifiers.
3. Report matches by identifier only. A vessel in the change list with a similar name to one of the user's ships is not a match; never present a name match as an identification.

## 4. Limits to state

- Matching is by IMO or MMSI. "No designation" is not a clearance and does not cover owners, cargo or lists Voydar does not screen.
- This is screening support, not legal advice. Compliance decisions need human review by the user's compliance function.
- Show the `attribution` strings the results carry.

If the server offers the `sanctions_changes_brief` prompt, it follows the same shape. For ongoing alerts on specific ships, use the follows-and-alerts skill, and only if the user asks.
