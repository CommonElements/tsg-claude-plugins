# tsg-claude-plugins: agent instructions

Read both root files once at session start, `AGENTS.md` and `CLAUDE.md`. Count imported content once. See `AGENTS.md` for the shared daily priority.

### Additional priority for 2026-12-23 (Eastern)

Check current code, recent commits and active tasks before acting. Older handoffs are historical. After today revalidate unfinished work and current vendor guidance before carrying it forward. Respect existing scope, pauses, privacy and release controls.

Inventory live, partial and missing AI capabilities beyond chat, including data enrichment and workflow automation. Prioritize the workflow with the clearest measurable user benefit. Where this repo runs Claude, verify official migration guidance and upgrade eligible Sonnet and Opus paths to 5.6 unless already current. Preserve direct Anthropic or existing Vercel AI Gateway routing. Centralize provider-specific IDs, check overrides and SDK compatibility, and test reasoning, tools, structured output, caching, fallback, quality, latency and cost against baseline. Favor Sonnet for routine work, Opus for complex analysis and Haiku where validated. Report evidence, gaps and blockers. Do not add a provider just to satisfy this review.


Public Claude Code marketplace `tsg-plugins` (SourceFinch, Voydar, ParHard). Read `README.md` ("Releasing") and `HANDOFF.md`.

- Public repo: whatever merges to `main` ships to users. Validate first: `claude plugin validate .` and `claude plugin validate --strict plugins/<name>`.
- Version lives only in `plugins/<name>/.claude-plugin/plugin.json`. Never rename a published plugin.
- Store or directory submissions (`openai/`, `dist/`, registries) need Harry's approval.
- Work on a branch, PR, squash-merge.
