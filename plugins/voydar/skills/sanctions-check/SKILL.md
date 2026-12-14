---
name: sanctions-check
description: Use when the user asks whether a specific ship is sanctioned, wants a list of IMO numbers screened, needs a due-diligence brief on one vessel, or wants to browse a sanctions list's designated vessels. Screens by IMO or MMSI through the Voydar connector, reports designations with their source links, and keeps the wording to what an identifier match supports.
---

# Sanctions screening and vessel due diligence (Voydar)

## 1. Collect identifiers

Screening matches by identifier only (the listed IMO or MMSI), never by name. Resolve names to IMO numbers with `voydar:search_entities` first and confirm the right ship with the user when several match.

## 2. Screen

Call `voydar:screen_vessels` with up to 50 identifiers (optionally `lists` to narrow). For each vessel report:

- Active designations: list, programme, designation date and the `sourceUrl`.
- Past (delisted) designations, with dates.
- Which lists were screened (the result names them).

A plan may screen only one vessel per call. If the tool reports that limit, tell the user plainly and offer to screen the vessels one by one or share the link the tool returns.

## 3. Word the result exactly

- A match means a designation on that list carries that IMO or MMSI. Tell the user to verify every match at the list publisher's `sourceUrl` before acting.
- "No designation" means no designation on the screened lists carries that identifier. It is not a clearance, and it does not cover owners, managers, cargo, charterers or other lists.
- A similar name on a list is never an identification. Do not report one as a match.
- This is screening support, not legal advice. Decisions to refuse, block or report a party need human review by the user's compliance function.

## 4. Due-diligence brief on one vessel

Also call `voydar:get_vessel` (identity, companies with evidence, inspections and detentions, emissions, other names) and `voydar:get_port_calls` with `vessel` (give dates; mark historical calls as historical). Structure the brief as: identity, ownership, sanctions, inspections, emissions, recent movements, sources. Show the `attribution` strings and list anything under `withheld` instead of guessing it. If the server offers the `vessel_due_diligence` or `vessel_brief` prompt, it follows the same shape.

## 5. Browse a list

To see every vessel currently designated on one list, call `voydar:list_sanctioned_vessels` with `list` and page with `nextCursor`. Each page uses credits; ask before paging through a long list.

## Related

- What changed on the lists recently: the sanctions-changes skill.
- Every vessel of one company: the fleet-screening skill.
