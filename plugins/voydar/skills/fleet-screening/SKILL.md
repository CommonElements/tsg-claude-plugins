---
name: fleet-screening
description: Use when the user wants every vessel of a shipping company screened against sanctions lists, or asks whether a company's fleet has sanctioned ships ("screen Maersk's fleet", "does this operator run any designated tankers", "counterparty fleet check"). Resolves the company, reviews its fleet by role, screens the fleet by IMO in one call through the Voydar connector, and explains which vessels were left unscreened.
---

# Company fleet screening (Voydar)

## 1. Resolve the company

Call `voydar:search_entities` with the company name and `kinds: ["company"]`. Company names are often shared or similar across groups and jurisdictions: show the candidates (legal name, jurisdiction) and confirm which entity the user means. Starting from a ship instead, call `voydar:get_vessel` and take the owner, manager or operator from its companies section.

## 2. Review the company and fleet

Call `voydar:get_company` with the `entityId`. Note the legal entity (name, jurisdiction, LEI and its status) and the fleet grouped by role (owner, manager, operator), with the evidence and its date. Tell the user how many current vessels it lists before screening, because screening uses one credit per vessel.

## 3. Screen

Call `voydar:screen_company_fleet` with the `entityId` (and `lists` to narrow). Report from its result:

- **Fleet size**: `currentVessels` and `distinctImos`.
- **Screened**: how many vessels were screened, and each vessel with active or past designations (list, programme, dates, `sourceUrl`).
- **`notScreenedOverCap`**: vessels beyond the 50 screened in one call. They were not checked; offer to screen them with `voydar:screen_vessels` in further batches.
- **`withoutImo`**: current fleet entries with no IMO number. Screening is by identifier, so these were not checked; list them and say so.
- Anything under `withheld` or `noData` for the fleet.

A plan may screen only one vessel per call. If the tool reports that limit, say so plainly and share the link it returns.

## 4. Word the result exactly

- Matches are by the vessel's IMO or MMSI, never by name and never by the company's own name. "No designation" for every screened vessel does not mean the company is clear: the company itself, its owners and unscreened vessels are not covered.
- Tell the user to verify every match at the list publisher's `sourceUrl`.
- This is screening support, not legal advice. Compliance decisions need human review.
- Show the `attribution` strings and link the company's Voydar `page`.

If the server offers the `fleet_screening` prompt, it follows the same shape.
