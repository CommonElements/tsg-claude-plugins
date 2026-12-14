# Voydar for Claude Code

Maritime intelligence from [Voydar](https://www.voydar.com) inside Claude Code: where a ship is and where it has been, port activity, company fleets and ownership, sanctions screening and recent sanctions changes, official trade and freight statistics, and your own follows and alerts. Every answer names its sources, shows the attribution each source requires, and says plainly what is withheld because its source does not permit redistribution.

## What it adds

The plugin connects Claude Code to the Voydar MCP server (`https://www.voydar.com/mcp`) and adds skills that turn its tools into workflows:

| Skill / command | What it does |
|---|---|
| `track-vessel` | Where a ship is now (with how old the fix is), its recent track and dated port calls |
| `port-briefing` | Port profile, warnings with their dates, dated port calls, canal and strait transits, coverage limits |
| `company-fleet` | Legal entity, corporate structure and fleet by role, with evidence |
| `fleet-screening` | Screen a company's whole fleet against sanctions lists, and what was left unscreened |
| `sanctions-check` | Screen vessels by IMO or MMSI, and a sourced due-diligence brief on one vessel |
| `sanctions-changes` | Recent designations and delistings, then a check of your own vessels |
| `trade-and-freight` | Trade flows, commodity series and freight indices, each kept to its own source |
| `follows-and-alerts` | Follow or unfollow ships and ports and read your alerts, only when you ask |
| `/voydar:usage` | Plan, credits and commercial-use status |

Sanctions results are matched by identifier only and are screening support, not legal advice: verify every match at the list publisher's link.

## Install

From inside Claude Code:

```
/plugin marketplace add CommonElements/tsg-claude-plugins
/plugin install voydar@tsg-plugins
```

On Claude Code v2.1.275 or later you can do it in one step: `/plugin install voydar --marketplace CommonElements/tsg-claude-plugins`.

Then run `/mcp`, choose the voydar server and sign in with your Voydar account (OAuth) when asked. Where Voydar allows public lookups without an account, they run at tight limits; some tools need you to sign in, and your own follows and alerts always do. Lookups use your Voydar plan's API credits; `/voydar:usage` shows what is left. Plan details are at https://www.voydar.com/pricing.

## What data is sent

When Claude calls a Voydar tool, the plugin sends that tool's arguments (for example a ship name, IMO or MMSI number, UN/LOCODE, company id, HS code, or a follow request) to `www.voydar.com` over HTTPS, with your sign-in token when you are signed in. Nothing else is sent: no files, code or conversation text beyond those arguments. The plugin runs no local code and installs nothing. Voydar's handling of that data is described in its [privacy policy](https://www.voydar.com/privacy) and [terms](https://www.voydar.com/terms).
