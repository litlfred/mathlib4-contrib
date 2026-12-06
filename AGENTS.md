# AGENTS.md — mathlib-contrib

A **folio-assistant-sci harnessed** repository: Mathlib-style contributions built on mathlib4 (a Lean library, `Contrib/`, to be added), narrated as a folio under `folio/`, staged for upstream, and separate from the QOU corpus (owner ruling 2026-11-28).

The harness layers (folio-assistant-sci, folio-assistant-core, cat-harness, cat-harness-tools, bootstrap, bootstrap-tools) are mounted at the refs in `index.lock.json`, declared in `index.config.json`; the instance's own declaration is `mathlib-contrib.json`. Mounts are gitignored. Mirrors litlfred/mathlib4's setup.

## Start of a session
1. Mount the harness: run the commands in `jq -r '.hooks.SessionStart[].hooks[].command' .claude/settings.json` (this hook only runs if the session starts in this checkout). Never report beans, QA or Lean unavailable before doing this.
2. Ask the graph for skills (`skill_list`, `skill_fetch`) rather than reading copies. The rules of the harness win over this file.

## Rules for this repo
- Nothing is opened on upstream mathlib4 without the owner's say-so. Every addition is its own issue and PR; comment on the PR for each push.
- Contributions must be generic: no QOU, Bring-surface or physics assumptions. State over a generic commutative ring where it holds; keep divided powers where they enter.
- Never edit another repo's `Mathlib/` from here. Lean here compiles against pinned Mathlib; say plainly when something was not compiled against Mathlib.
- No empirical values in proofs. No `sorry`, `True` placeholders or axioms standing in for proofs; honest gaps go in beans.
- fsh-guts is the recycle bin: never delete content, move it there.
- The owner is disabled and types with difficulty: ask with tappable cards, short complete reports.
