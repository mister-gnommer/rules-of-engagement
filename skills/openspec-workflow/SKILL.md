---
name: openspec-workflow
ver: 5
description: Use whenever working in a repo with an openspec/ directory, or running any /opsx or openspec command - exploring, proposing, applying, verifying, reviewing or archiving a change. Holds the user's stage gates, task rules and PR contents.
---

# OpenSpec workflow

This adds to the `openspec-*` skills; where they conflict, this skill wins.

## Mental model
- The human owns intent; the agent owns keeping code and artifacts in sync.
- Code is the product; specs are the behavioral contract. `specs/` is accepted truth, `changes/` is work in progress.
- Never rewrite specs to excuse incorrect code.

## Flow
Each step ends at its last action; start the next step only when the user asks. Invoking a step (e.g. `/opsx:apply`) authorizes that step's commit, push and PR, except step 2; ad-hoc requests outside a step still need explicit commit approval.

1. **Propose.** Create a branch named after the change (`git switch -c <change>`) before proposing. If the problem is fuzzy, explore first. After proposing, run `openspec-review-proposal` (fresh-context subagent) unless the change is trivial, present the artifacts and the review report verbatim, and stop.
2. **Spec review (human).** The user skims and corrects, directly or through you. Committing the planning artifacts is their approval: commit them only when the user says they approve, and don't start apply until that commit exists.
3. **Apply.** Implement, tick tasks, and finish with tests, lint and typecheck green. Commit at the end as one commit (split into 2–3 coarse commits only for large changes — never per-task or checkbox-only).
4. **Verify and review.** Run verify, then `pragmatic-code-review`. Fix verify CRITICALs and fix or justify WARNINGs; from the code review, fix blockers only and list the rest in the PR. Rerun checks and verify after fixes. If review blockers were fixed, rerun the review once; if blockers remain, stop and report to the user. Commit any fixes together, then open a PR with a proposal summary, the spec delta, verify results, open review findings, and (only if any exist) a manual verification checklist.
5. **Human PR review.** The user comments on code without managing specs. Resolve feedback with `openspec-reconcile`, verify, and summarize the spec impact. Keep the change active until the PR is approved.
6. **Archive.** Run a final verify, archive, and commit the archive on the PR branch; the user merges.

## Tasks
Every task in `tasks.md` must be something the agent can complete and verify itself, so apply ends with all tasks ticked. Never put human-only work (physical device, subjective visual check, entering credentials, releasing) into `tasks.md`.

Default to **no manual verification** — most changes don't need any. Automate checks wherever practical (tests, scripts, log/screenshot/browser checks), and never invent manual steps just to fill a checklist. Only if something genuinely requires a human:
- **Planning:** add a `## Manual verification` section to `design.md` (what to do + expected result; create `design.md` only if needed). Otherwise omit it.
- **Apply & PR:** carry only genuinely remaining human-only checks into the PR checklist (adding any discovered during apply, dropping anything you automated). If none remain, omit the checklist from the PR.
