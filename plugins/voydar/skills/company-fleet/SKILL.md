---
name: company-fleet
description: Use when the user asks who owns, manages or operates a ship, what fleet a shipping company runs, or how a company is structured ("who owns this ship", "what fleet does this operator run", "ownership chain for IMO 9811000"). Looks up the legal entity (GLEIF/LEI), corporate structure and the vessels the company owns, manages or operates, with evidence, through the Voydar connector.
---

# Company, fleet and ownership lookup (Voydar)

1. **From a company name:** call `voydar:search_entities` with `kinds: ["company"]`, confirm the right entity when several match (names are often shared across groups and jurisdictions), then call `voydar:get_company` with its `entityId`.
   **From a vessel:** call `voydar:get_vessel` with the IMO or MMSI; its companies section lists the owner, manager and operator with evidence. Then call `voydar:get_company` on the one the user cares about.
2. Report the legal entity (legal name, form, jurisdiction, addresses, LEI and its status), the corporate structure (parent and subsidiaries where known), and the fleet grouped by role (owned, managed, operated), with the source behind each link.
3. Distinguish **reported** relationships (from a registry or filing) from inferred ones, and give the evidence date. Where the ownership chain is incomplete, say where it stops; never fill gaps from memory.
4. List anything under `withheld` or `noData`, show the `attribution` strings and link the company's Voydar `page`.
5. To screen the whole fleet against sanctions lists, use the fleet-screening skill.
