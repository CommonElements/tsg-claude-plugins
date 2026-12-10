# Voydar for Claude

Maritime intelligence from [Voydar](https://www.voydar.com) inside Claude: vessel profiles and tracks, port calls and arrivals, company fleets and ownership, and sanctions screening, each with its sources.

The plugin bundles the Voydar MCP server with OAuth sign-in and adds:

| Skill / command | What it does |
|---|---|
| `track-vessel` | Resolve a ship, profile, recent track and port calls |
| `monitor-vessels-and-ports` | Follow a ship or port on request and review your Voydar alerts |
| `port-briefing` | Port arrivals, harbour details and warnings; canal and strait transit counts |
| `company-fleet` | Legal entity, corporate structure and fleet by role, with evidence |
| `sanctions-check` | Screening against OFAC SDN, UK, Canada and EU lists, plus a sourced vessel brief |
| `/voydar:usage` | Plan, credits and commercial-use status |

Sign in with a Voydar account from Claude’s connector settings. Lookups use your plan’s API credits and history limits. Following and reading your own alerts use no API credits. Alert delivery depends on your settings and membership. If a follow starts an eligible Plus trial, Voydar reports it and its end date. Check your current limits before deciding whether a paid plan fits. Data restricted by its source is reported as withheld.
