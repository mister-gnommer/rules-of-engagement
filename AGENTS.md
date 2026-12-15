# RULES OF ENGAGEMENT

## description

This repo, even if public, is used by the creator mainly as a way to coordinate
and sync agent setup among different places (work/priv laptop, different
projects and harnesses). It holds:

- `skills/` — skills, installed and updated with the `skills` CLI
  (`skills add mister-gnommer/rules-of-engagement`).
- `core/` — global always-applied rules, read from a local clone at
  `~/Prog/projects/rules-of-engagement` (never fetched from the web).
- `lists/` — what the creator uses everywhere: third-party skills
  (`skills.md`), MCP servers (`mcps.md`) and what agents are kept away
  from (`hardening.md`). Read only by the `sync-setup`
  skill from the local clone; kept outside `skills/` so installing
  `sync-setup` doesn't push these lists on anyone.
- `bin/` — helper scripts, symlinked into `~/.local/bin`. `mcp-headers`
  feeds MCP tokens from the OS keyring to Claude Code and Codex, so tokens
  never sit in agent configs. OpenCode can't run a helper; it reads tokens
  from env vars set by an `opencode()` shell wrapper (terminal launches only).
  `openspec-gate` is a pre-tool hook for Claude Code, Codex and Antigravity:
  while an OpenSpec change's planning artifacts are uncommitted, it blocks
  edits outside `openspec/` and limits shell commands to a read-only
  allowlist, so agents stop for human review after proposing.

## tooling

CLIs (`skills`, `add-mcp`, ...) are installed globally at pinned versions
(`npm i -g skills@<ver> --before=<yyyy-MM-dd>`) and called directly, never
via `npx`. Without a global install, `npx` fetches the latest release, so a
compromised publish would run on the next sync; a global install freezes the
version until it's upgraded on purpose, after reviewing the new release.
`--before` keeps transitive deps off fresh (not yet vetted) releases too.

This only pins the CLIs. `skills update` still pulls the latest content of
third-party skills, which agents then follow — review those diffs. A source
pinned as `owner/repo#<tag>` stays on that tag.

Under nvm, global packages are per Node version: reinstall after switching.

## core/ layout

- `core.md` — tool-agnostic rules. Word them without naming a tool
  ("the agent", not "Claude"). Keep it tight: length dilutes the rules.
- `claude.md`, `codex.md` — per-tool overlays, only for rules that really
  differ between tools (subagent model tiers, ...).

OpenCode has no overlay: v2 loads only one global file and has no include
mechanism (the `instructions` key in `opencode.json` is parsed but not loaded
as of v2.0.14). So its specifics (e.g. model names in subagent tiers) live
in `core.md`, worded as model-family examples, not tool rules.

Wiring (native mechanisms, no build step):

| tool        | wiring                                                                                |
| ----------- | ------------------------------------------------------------------------------------- |
| Claude Code | `~/.claude/CLAUDE.md` → symlink to `core/claude.md`, which `@`-imports `core/core.md` |
| OpenCode    | `~/.config/opencode/AGENTS.md` → symlink to `core/core.md`                            |
| Codex       | `~/.codex/AGENTS.md` → symlink to `core/core.md`; `core/codex.md` content goes to `developer_instructions` in `~/.codex/config.toml` |
| Antigravity | `~/.gemini/GEMINI.md` → symlink to `core/core.md`; `~/.gemini/config/skills` → symlink to `~/.agents/skills` |

Because of the symlinks, edits in `core/` apply immediately (Claude Code on
the next session or `/compact`, OpenCode on the next request). Moving the
clone breaks them, as does changing the absolute `@` path in `claude.md`.

## editing skills and rules

When adding or editing a skill or `core/` rule, check it against the other
`core/` files and skills on the same topic. Flag conflicts (a literal model
obeying both produces odd output) and duplicates.

## versioning

No tags/semver: a new version is any pushed commit changing a skill folder.
`skills` detects updates via folder hashes; git history is the changelog.

### `ver` field in header

Each skill has `ver` in its mdc header - as described above it is not needed,
but it is useful for human readability.

Agents should keep `ver` bumped (once per commit, not per edit):

- If the agent makes (or helps make) skill changes, bump `ver` automatically,
  without asking.
- If the user only asks to commit and `ver` looks stale, ask whether to bump
  it — never change it on your own in that case.

`core/` files have no `ver`; git history is enough.
