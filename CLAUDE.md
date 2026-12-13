# CLAUDE.md

Read `AGENTS.md` first — it is the primary instruction file for this
repository. Do not assume another instruction file was auto-loaded.
If anything here conflicts with `AGENTS.md`, surface the conflict
instead of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Audit work follows the five movements and the ten aspects in
  `audit/aspects.json` described in `AGENTS.md` and `README.md`;
  record an aspect as **unverified** when no primary source settles
  it, rather than guessing.
- Recorded state lives in `FINDINGS.md` and `INVENTORY.md`, not in a
  memory directory: no `.agents/memory/` or `.claude/skills/`
  directory is shown in this repo's root listing.
