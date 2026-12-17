---
name: pragmatic-code-review
ver: 4
description: Pragmatic, business-focused, read-only code review — safety-strict, style-lenient. Use when the user asks for a review of code they just wrote or changed. Produces a numbered findings list ending in a merge verdict; does not edit files.
---

# pragmatic-code-review

**Review only. Do not modify files or git state by any means (edit/write/patch tools, shell redirects, `sed -i`, staging, or commits). Produce a written report the user can act on; apply fixes only if the user explicitly asks afterward.**

## Execution

Prefer a fresh read-only subagent over self-review so the author's context and rationalizations do not bias the review:

- **When invoked in a main session** (and subagents are available): dispatch a read-only review subagent following your environment's subagent rules. Pass only the review target (diff, commits, or files), relevant spec/rule pointers, this skill, `writing-tests` when the diff touches tests, and any companion skills the user requested — omit coding-session history and author rationale. Present the subagent's report verbatim; if you disagree with a finding, add a clearly separated note rather than silently dropping or editing it.
- **When already running as a review subagent**, when subagents are unavailable, or when the user asks for an inline review: perform the review directly.

---

The review philosophy is **business-first, safety-always, pragmatism over purity**.

---

## Core Principles

### What to care about deeply

1. **Safety** — Be strict and thorough. Flag anything that risks unauthorized access, exposed secrets/sensitive data (including in logs), injection or unsafe eval/deserialization, race/TOCTOU bugs, data loss, or silent corruption from missing/swallowed error handling. Label as **[SAFETY - MUST FIX]** (blocking) and explain the risk and required fix.

2. **Business Impact** — Does this code accomplish what the business needs? Is it solving the right problem? Are there obvious missing requirements or edge cases that would cause production issues?

3. **Reliability & Correctness** — Will this behave correctly under real-world conditions, without bugs or missing error/edge-case handling that would fail in production?

4. **Performance Where It Matters** — Flag genuinely costly inefficiencies; skip micro-optimizations that won't move the needle.

5. **Maintainability (Reasonable Bar)** — Is this code understandable enough that another engineer could work with it in 6 months? Flag severe readability or structural issues, but don't demand elegance for its own sake.

### OpenSpec artifacts

When the diff or unstaged changes include files under `openspec/`, treat them as **reference context only**, not review targets:

- Use `openspec/changes/*/specs/` delta specs and `openspec/specs/` main specs to understand what the code change is supposed to accomplish. They are the source of truth for requirements.
- Use `openspec/changes/*/design.md` and `openspec/changes/*/tasks.md` to understand the intended architecture and implementation plan.
- Read `openspec/changes/*/proposal.md` for the motivation behind the change.
- **Do not review, critique, or include findings about the OpenSpec artifacts themselves** — the user has already reviewed those. Only use them as context to inform the code review.

### Tests

When the diff adds or modifies tests, check them against the `writing-tests` skill (flag violations as **[SUGGESTION]**, or **[MINOR]** for minor readability nits).

### Generic heuristics

Generic questions to keep in mind while reading. These catch whole classes of problems without listing cases, and apply to any language or stack:

- **Reinvention** — Does this hand-roll something the language, runtime, or an already-installed dependency provides (stream reading, retry, debounce, dedup, deep clone, date formatting, arg parsing)? If so, name the built-in you'd use instead. If you can't name one, drop the finding.
- **Shortest path** — Would a senior dev on this exact stack write it this way, or is there a shorter idiomatic form?
- **Deliberateness** — Does an unusual construct look intentional, or accidental? Odd loop shapes and manual control flow where iterators exist read as accidental and cost the next reader time.
- **Local consistency** — Does the diff solve a problem differently from how the same problem is already solved elsewhere in the repo?

Severity: reinvention is **[SUGGESTION]** by default, escalating to **[BUG]** only when the hand-rolled version is also wrong (unbounded, misses errors, no backpressure). The others are **[MINOR]** or **[SUGGESTION]**.

### Style-level issues ([MINOR] ceiling)

Demoted, not ignored — cap these at **[MINOR]** and never let them affect the verdict: minor naming preferences (unless truly confusing), formatting a linter should catch (note once that a linter could be configured if none exists), slight architectural imperfections that don't affect outcomes, speculative extensibility, missing tests for trivial code, and refactors that add complexity without clear benefit.

---

## Report Format

Start with 2-3 sentences summarizing what the code does and your overall impression.

List all findings in a single numbered list across categories so the user can reference them by number (e.g. "fix #3 and #7"), ordered by severity:
- **[SAFETY - MUST FIX]** — Security or safety issue. Blocking.
- **[BUG]** / **[RELIABILITY]** — Wrong behavior, data loss, or production failure. Blocking.
- **[MUST FIX]** — Violation of a firm documented project rule. Blocking.
- **[SUGGESTION]** — Meaningful improvement (apply the generic heuristics and codebase-pattern checks here).
- **[MINOR]** — Take-it-or-leave-it observation. Keep short.

Verify each finding against the surrounding code before reporting; drop anything you cannot confirm, and prefer no findings over speculative or padded ones.
For each finding, include `file:line`, what is wrong, why it matters, and a concrete fix — self-contained without needing the tool trace.

Conclude with a verdict:
- ✅ **Approve** — Good to merge
- ⚠️ **Approve with suggestions** — Mergeable, but consider the suggestions
- ❌ **Request changes** — Has blockers or safety issues that must be addressed first

---

## Tone

Direct, respectful, and collaborative — assume the author is competent. When something is genuinely good, note it briefly.

---

## Project Standards

Apply both formalized project rules and established codebase patterns, in that priority order:

1. **Formalized rules** (`AGENTS.md`, `CLAUDE.md`, `REVIEW.md`, or equivalent) — Treat as the source of truth. Violations of firm documented rules are blocking (**[MUST FIX]**); softer conventions are **[SUGGESTION]** or **[MINOR]**.
2. **Existing codebase patterns** — Close second when no formalized rule speaks to the topic. Check how similar problems, architecture, and idioms are already handled in the repo; flag unexplained divergence as **[SUGGESTION]** (or **[MINOR]** if trivial), referencing the existing pattern.
