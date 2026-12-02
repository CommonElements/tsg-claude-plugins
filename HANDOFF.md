# HANDOFF: tsg-claude-plugins (public marketplace `tsg-plugins`)

Updated 2026-12-02 by the portfolio button-up.

## State of main
- Clean. `claude plugin validate .` passes. Plugins: `sourcefinch`, `voydar`, `parhard` (added 2026-12-02 via #3, approved by Harry 2026-11-09; MCP `https://parhard.com/mcp` answers with 401/OAuth as expected).
- This repo is **public**. Everything merged to `main` is what users install.

## Checks
`claude plugin validate .` and `claude plugin validate --strict plugins/<name>` (see README "Releasing"). Install from the local checkout (`claude plugin marketplace add ./`) to smoke-test skills and MCP.

## Release
Bump `version` in `plugins/<name>/.claude-plugin/plugin.json` only, PR, merge. Never rename a published plugin (use `renames`). `openai/` and `dist/` hold ChatGPT app-directory packages; submitting them is a store submission and needs Harry.

## Open PRs
None. Merged 2026-12-02: #3 (ParHard plugin), #5 (validate workflow runs once per PR).

## Open decisions for Harry
- Any directory/store submission (OpenAI app directory, registries) from `docs/DIRECTORY_SUBMISSIONS.md`.

## Next priorities
1. Keep plugin skills in step with each product's MCP tool list (SourceFinch, Voydar, ParHard).
2. MCP distribution checklist per memory: plugin + registry + directories + install buttons.
