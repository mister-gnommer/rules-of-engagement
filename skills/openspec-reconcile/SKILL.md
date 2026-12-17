---
name: openspec-reconcile
ver: 3
description: Keep active OpenSpec change artifacts aligned with code when applying PR comments, review feedback, or post-apply changes. Use whenever addressing review comments or modifying code in a repo with an active change under openspec/changes/ (excluding archive/).
---

# OpenSpec reconcile

When applying review comments or post-apply feedback on an active OpenSpec change, keep code and change artifacts in sync without asking the user to track which files need updating.

## 1. Locate the active change

Find the active folder under `openspec/changes/<change>/` (ignore `archive/`). If multiple active changes exist and the current branch/diff doesn't make it clear which one applies, ask before editing artifacts.

Read `proposal.md`, delta `specs/`, `design.md` (if present), and `tasks.md` before changing anything.

## 2. Evaluate each comment

- **Push back** if a comment is wrong, risky, or counterproductive — explain why and wait instead of applying it.
- **Defer** if a comment asks for a different problem outside `proposal.md`'s scope — don't expand the change silently; suggest a follow-up.
- Otherwise, decide silently whether artifacts need updating:
  - **Code + tests only** (leave `openspec/` untouched) when the fix brings code in line with what the spec already requires, or is purely internal (refactoring, naming, structure) without contradicting `design.md`.
  - **Update artifacts first, then code + tests** when the comment changes the contract or recorded design:
    - **Delta `specs/`** — observable behavior is added, changed, or removed (if the comment contradicts an existing requirement, the user wins: update the delta spec). Preserve OpenSpec delta headings (`ADDED`/`MODIFIED`/`REMOVED`/`RENAMED`) and scenario format.
    - **`design.md`** (if present) — an explicit technical decision recorded there no longer holds.
    - **`proposal.md`** — motivation, capabilities, or boundaries shifted.
    - **`tasks.md`** — add and check off a task only for distinct new deliverables; skip task churn for small fixes or bug patches.

Never edit `openspec/specs/` directly — main specs only update via OpenSpec sync/archive.

## 3. Verify and report

- Run the project's tests, lint, and typecheck.
- Verify code and active change artifacts match (use the project's OpenSpec verify workflow if available; otherwise cross-check against `proposal.md`, delta `specs/`, `design.md`, and `tasks.md`).
- **Keep classification internal:** do not show category labels or a triage table unless asked.
- Report plainly what changed, plus any pushbacks or deferred out-of-scope items. Briefly flag only when an existing spec requirement or design decision was reversed, so the user can catch unintentional reversals.
- When resolving PR review comments, bundle the round's fixes into one commit and push. Don't post PR replies unless asked; otherwise don't stage, commit or push unless asked.
