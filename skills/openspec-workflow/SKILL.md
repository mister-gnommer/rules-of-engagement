---
name: openspec-workflow
ver: 2
description: Use whenever working in a repo with an openspec/ directory, or running any /opsx or openspec command - exploring, proposing, applying, verifying, reviewing or archiving a change. Holds the user's stage gates, task rules, manual verification and PR contents.
---

# OpenSpec workflow

This adds to the `openspec-*` skills; where they conflict, this skill wins.

## Mental model
- The human owns intent; the agent owns keeping code and artifacts in sync.
- Code is the product; specs are the behavioral contract. `specs/` is accepted truth, `changes/` is work in progress.
- Never rewrite specs to excuse incorrect code.

## Flow
Each step ends at its last action; start the next step only when the user asks. Invoking a step (e.g. `/opsx:apply`) authorizes that step's commits, push and PR, except step 2.

1. **Propose.** Create a branch named after the change (`git switch -c <change>`) before proposing. If the problem is fuzzy, explore first. After proposing, run `openspec-review-proposal` (fresh-context subagent) unless the change is trivial, present the artifacts and the review report verbatim, and stop.
2. **Spec review (human).** The user skims and corrects, directly or through you. Committing the planning artifacts is their approval: commit them only when the user says they approve, and don't start apply until that commit exists.
3. **Apply.** Implement, tick tasks, commit in logical units. Finish with tests, lint and typecheck green.
4. **Verify and review.** Run verify, then an independent code review (a fresh-context subagent if available, otherwise a separate review pass). Fix findings and rerun checks and verify until no CRITICAL remains; fix or justify each WARNING. Commit, then open a PR with a proposal summary, the spec delta, verify results and the manual verification checklist.
5. **Human PR review.** The user comments on code without managing specs. Resolve feedback with `openspec-reconcile`, verify, and summarize the spec impact. Keep the change active until the PR is approved.
6. **Archive.** Run a final verify, archive, and commit the archive on the PR branch; the user merges.

## Tasks
Every task in `tasks.md` must be one the agent can do and check itself, so apply ends with all tasks ticked. Human-only work (trying it on a device, judging visuals, entering credentials, releasing) never goes into `tasks.md`.

Before handing a check to the user, automate it if you can: a test, a script, a screenshot or log capture, a browser check. Only what still needs a person goes to manual verification.

## Manual verification
- Planning: list human-only checks in a `## Manual verification` section of `design.md`, each with what to do and the expected result. If there are any, create `design.md` even when it would otherwise be skipped.
- Apply: human-only work discovered along the way goes to the PR checklist, not `tasks.md`.
- PR: restate the checks as a checklist, updated with what apply revealed (checks added, dropped or automated).
