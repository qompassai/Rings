# AGENTS.md

## What this repo is

Rings holds audit and validation tests for the Tiger Style language
guides: every prescription checked against current best practice,
aspect by aspect, with citations.

Tiger Style is Qompass AI's house standard for code: seventeen
language guides (Bash, C, C++, Go, Kotlin, Lua, Mojo, Nix, Odin, PHP,
Python, Rust, Scala, TypeScript, WGSL, Zig, and Aseprite scripting),
each pairing an operational skill summary with a full reference guide.
Rings is where those guides are themselves held to a standard.

## How an audit runs — the five movements

- **Earth** — inventory: every guide, every copy, every location,
  hashed. Know the ground before judging it.
- **Water** — consistency: each guide against itself; skill summary
  against full reference, copy against copy. Drift is a failure.
- **Fire** — currency: version pins, toolchain pairings, and tool
  recommendations against the tools' current official documentation.
  Staleness is found, dated, and cited.
- **Wind** — other traditions: each prescription against the
  language's official best practice. Where the official school is
  right and the guide is wrong, the finding says so; where the guide
  is deliberately stricter, the finding says that instead.
- **Void** — what is our own: improvements worth adopting are written
  up as proposals with evidence. Doctrine changes by decision, never
  by drift.

## Aspect matrix and verdicts

Every guide is audited on the same ten aspects, defined in
`audit/aspects.json`: error handling, bounded work, assertions &
contracts, memory & ownership, formatting, static analysis,
concurrency, testing, toolchain pins, and security.

Verdicts per aspect: **holds** · **stale** · **contradicted** ·
**improved-elsewhere** · **not-addressed** · **unverified** (no
primary source could settle it — stated, never guessed).

## Layout

- `audit/` — audit definitions, including `audit/aspects.json`.
- `results/` — audit results.
- `FINDINGS.md`, `INVENTORY.md` — findings and the guide inventory.
- `README.md` — charter, lineage, and the full aspect matrix.
- `flake.nix` — fleet-pinned reproducible dev environment; its
  devShell provides `git` and is exposed as a flake check. No other
  build, test, or run entry point is shown in the evidence.

## Conventions

- Findings cite primary sources; an aspect no primary source can
  settle is recorded as **unverified**, never guessed.
- Lineage (per README): Tiger Style descends from TigerBeetle's
  TigerStyle and NASA JPL's Power of Ten — determinism, bounded work,
  and doing it right the first time.
- No `.agents/memory/` or skills directory is shown in this repo's
  root listing; check before assuming one exists, and point work at
  `FINDINGS.md` / `INVENTORY.md` for recorded state.
