# SourceFinch for Claude Code

Monitor public web sources from Claude Code with [SourceFinch](https://sourcefinch.com): find a Verified source, set up a monitor, review what changed, export the evidence behind any value, and deliver changes to your own system by signed webhook.

The plugin bundles the SourceFinch MCP server with OAuth sign-in and adds:

| Skill / command | What it does |
|---|---|
| `monitor-source` | Catalog → rights check → monitor → baseline → schedule |
| `plan-monitoring` | Estimates recurring check volume against the workspace’s actual plan and trial limits |
| `review-changes` | Explains what changed since the last run or over a period |
| `export-evidence` | CSV/JSON exports, captured evidence, signed manifests and WACZ bundles |
| `setup-delivery` | Signed webhook destinations, tests and delivery receipts |
| `/sourcefinch:status` | Plan, usage and the health of your sources |

You need a SourceFinch account: [sign up free](https://sourcefinch.com/signup) (new workspaces get 14 days of Pro, no card). Sign in to SourceFinch in Claude’s connector settings.

SourceFinch respects site crawling rules and never bypasses logins, paywalls or bot challenges. See the [terms](https://sourcefinch.com/terms) and [privacy policy](https://sourcefinch.com/privacy).
