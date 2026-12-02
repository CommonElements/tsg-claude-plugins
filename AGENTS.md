# tsg-claude-plugins: agent instructions

Public Claude Code marketplace `tsg-plugins` (SourceFinch, Voydar, ParHard). Read `README.md` ("Releasing") and `HANDOFF.md`.

- Public repo: whatever merges to `main` ships to users. Validate first: `claude plugin validate .` and `claude plugin validate --strict plugins/<name>`.
- Version lives only in `plugins/<name>/.claude-plugin/plugin.json`. Never rename a published plugin.
- Store or directory submissions (`openai/`, `dist/`, registries) need Harry's approval.
- Work on a branch, PR, squash-merge.
