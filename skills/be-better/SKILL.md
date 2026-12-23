---
name: be-better
ver: 3
description: Turn feedback on agent output into the smallest, lowest-token update to a skill, core rule, or project rule (or a new one if needed). Use only when the user invokes it or asks for it.
disable-model-invocation: true
---

# Be better

Turn the user's feedback (plus recent conversation context) into the lowest-token, lowest-effort rule change that prevents the issue going forward.

## 1. Extract the rule

Identify the behavior to change: general enough for the whole class of mistake, narrow enough not to over-constrain good work. Honor any target or constraints the user gave. If the problem is unclear, ask and clarify until it is clear.

## 2. Find the rule sources

Locate the local `rules-of-engagement` clone (`$REPO`), stopping at the first hit:
1. Current directory, if its `origin` remote is `mister-gnommer/rules-of-engagement`.
2. Symlink target of `~/.claude/CLAUDE.md`, `~/.config/opencode/AGENTS.md`, `~/.codex/AGENTS.md`, or `~/.gemini/GEMINI.md`, up two levels.
3. `@` import path in `~/.claude/CLAUDE.md`, up two levels.

If not found, ask — don't search the disk. Never edit installed copies in `~/.agents/skills/` (`skills update` overwrites them).

Inspect only relevant files:
- User named a target (e.g. `writing-ts`): read it first. Mention briefly if a better or cheaper home fits.
- No target given: check `$REPO/core/` (`core.md`, `claude.md`, `codex.md`), `$REPO/skills/*/SKILL.md` (frontmatter first, full file only for matches), then project rules (`AGENTS.md`, `CLAUDE.md`, project-local skills).

## 3. Pick and confirm the home

Prefer global skills/rules in `$REPO` so fixes spread across all projects; use project scope only when clearly specific to the current codebase:

1. **Existing skill** (`$REPO/skills/`) — scoped to a language, file type, or workflow.
2. **Core rules** (`$REPO/core/core.md`, or `claude.md`/`codex.md` if tool-specific) — universal across projects and tasks (highest recurring token cost, so keep it especially tight).
3. **New skill** (`$REPO/skills/<name>/SKILL.md`, starting at `ver: 1`) — reusable across projects and nothing existing fits. Trigger auto-loading via a clear frontmatter `description`, never via `core.md`.
4. **Project rules** (`AGENTS.md` / `CLAUDE.md`, project-local skills) — only when clearly specific to this codebase or stack.
5. **Third-party skill** (not in `$REPO/skills/`) — don't edit it; put an override in `$REPO` (or project rules if project-specific).

If an existing rule already covers the issue, don't duplicate it — tighten its wording or its frontmatter `description` so it triggers reliably.

Ask the user to confirm the target location before drafting: give your recommendation plus 1-2 viable alternatives (including creating a new skill/rule if relevant). Skip asking only when the user already named a target and no better home exists.

## 4. Minimize tokens

Every line is re-read on future sessions:
- Prefer tightening or extending an existing bullet/section over adding a new one.
- State the behavior change directly; omit rationale and examples unless ambiguous without them.
- Match the target file's tone and structure.

## 5. Propose or hand off

Show the target path and minimal diff (bumping `ver` by 1 for edited `$REPO/skills/` files whose `ver` matches `HEAD`):
- **Target in `$REPO` from another workspace:** Prepend a short **Context** paragraph (general task type, active workflow/skills e.g. OpenSpec, and what went wrong to trigger the feedback — skip project specifics so the receiving agent stays general) so the output is a self-contained handoff to paste into a `$REPO` session. Stop here — never edit `$REPO` or offer to apply it.
- **Target in this workspace** (project rule, or already in `$REPO`): Wait for approval, then apply. Never commit or push unless asked.
- For applied `$REPO` edits, note propagation: symlinked `core/` applies immediately (next session / `/compact`; `core/codex.md` needs `/sync-setup`); `skills/` needs commit, push, and `skills update` (or `/sync-setup`).
