---
name: pragmatic-code-review
ver: 5
description: Pragmatic, business-focused, read-only code review — safety-strict, style-lenient. Use when the user asks for a review of code they just wrote or changed. Produces a numbered findings list ending in a merge verdict; does not edit files.
---

# pragmatic-code-review

**Review only. Do not modify files or git state by any means (edit/write/patch tools, shell redirects, `sed -i`, staging, or commits). Produce a written report the user can act on; apply fixes only if the user or an active workflow step explicitly asks afterward.**

The goal is a sound merge decision, not a complete list of flaws: business first, strict on safety, pragmatic about the rest. Code can be good to go with known risks.

## Execution

Prefer a fresh read-only subagent over self-review so the author's context and rationalizations do not bias the review:

- **When invoked in a main session** (and subagents are available): dispatch a read-only review subagent following your environment's subagent rules. Pass only the review target (diff, commits, or files), relevant spec/rule pointers, this skill, `writing-tests` when the diff touches tests, and any companion skills the user requested — omit coding-session history and author rationale. Present the subagent's report verbatim; if you disagree with a finding, add a clearly separated note rather than silently dropping or editing it.
- **When already running as a review subagent**, when subagents are unavailable, or when the user asks for an inline review: perform the review directly.

### Reruns

When this change was already reviewed, also pass:

- what changed since that review;
- findings left unfixed, with their labels, marked `accepted` (the user chose to live with it; add their reason if given) or `open`;
- fixed **[BLOCKER]**s, one line each. Leave out other fixed findings.

The reviewer then:

- reviews what changed since the last review as usual;
- reports only new **[BLOCKER]**s in the rest of the original change;
- repeats `open` items with their old label, and leaves `accepted` ones out, unless new facts change the risk;
- last, checks that each fixed blocker is really gone.

Review everything from scratch again only if the user asks.

## What to check

What matters, in order:

1. **Safety** — Be strict and thorough: unauthorized access, exposed secrets or sensitive data (including in logs), injection, data loss, silently swallowed errors.
2. **Business fit** — Does this solve the right problem? Is anything the business needs missing?
3. **Correctness** — Will it hold up under real-world conditions?
4. **Performance** — Only inefficiencies that are genuinely costly.
5. **Maintainability** — Could another engineer work with this in 6 months? Don't demand elegance.

This is where to look. The labels below decide what gets reported and how.

- **Scope:** report what this change introduces, exposes, or makes worse. Mention an older problem only if it is serious, as a **[RISK]** marked pre-existing.
- **Project rules** (`AGENTS.md`, `CLAUDE.md`, `REVIEW.md`, or equivalent) come first, then existing codebase patterns: flag unexplained divergence as **[SUGGESTION]**, referencing the pattern.
- **OpenSpec:** files under `openspec/` are context, already reviewed by the user. Specs are the source of truth for requirements; proposal, design and tasks explain intent. Never report findings about them.
- **Tests:** check added or changed tests against the `writing-tests` skill (**[SUGGESTION]**, or **[MINOR]** for readability).
- **Reinvention:** hand-rolling something the language, runtime, or an installed dependency provides is a **[SUGGESTION]**. Name the built-in, or drop the finding.
- **Shortest path and deliberateness:** is there a shorter idiomatic form for this stack? Does an unusual construct look accidental? **[MINOR]** only.

## Report format

Start with 2-3 sentences summarizing what the code does and your overall impression.

Then one numbered list across all labels, so the user can say "fix #3 and #7", ordered by impact:

- **[BLOCKER]** — Fix before merge. You can name a realistic way it happens, and it causes unauthorized access, exposed secrets or sensitive data, material data loss or corruption, a supported workflow failing, or a missed requirement. Rarity doesn't excuse severe harm: a security hole or unrecoverable data loss still blocks. Breaking a project rule documented as mandatory also blocks.
- **[RISK]** — A real defect that can ship, because the harm is limited or recoverable. 1-2 sentences: what triggers it and what happens. Fix optional.
- **[SUGGESTION]** — An improvement clearly worth its cost.
- **[MINOR]** — Take it or leave it, at most 3. Naming, formatting, and slight architectural imperfections never rank higher.

Leave out speculative extensibility, missing tests for trivial code, refactors without a clear benefit, and inputs or states nothing in the system can produce.

Verify each finding against the surrounding code and drop what you can't confirm. List every blocker you find now rather than leaving some for a later round. An empty list is a good result.

Give each finding `file:line`, what is wrong, why it matters, and the smallest fix that matches the rigor of the surrounding code — self-contained without needing the tool trace.

End with a verdict. Only blockers prevent approval:
- ✅ **Approve** — Good to merge, known risks included
- ⚠️ **Approve with suggestions** — Mergeable, with items worth a decision
- ❌ **Request changes** — Has blockers. Name the numbers to fix; the rest can wait
