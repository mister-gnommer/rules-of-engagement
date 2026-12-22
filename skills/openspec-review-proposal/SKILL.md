---
name: openspec-review-proposal
ver: 4
description: Unbiased, fresh-context review of active OpenSpec planning artifacts (proposal, delta specs, design, tasks) before apply. Checks KISS/YAGNI, timing, simpler alternatives, gaps, and consistency with the codebase and project guides. Use after /opsx:propose or whenever reviewing an OpenSpec change before coding.
---

# OpenSpec proposal review

**Review only. Do not modify files or git state. Produce a report the user can act on before `/opsx:apply` — keeping the human in the loop prevents auto-fixes from adding complexity.**

The goal is a plan good enough to start coding, not a perfect document. Details that are cheap to settle while coding can wait.

## Execution

Prefer a fresh read-only subagent over self-review so the proposing session's context and rationalizations do not bias the review:

- **In a main session** (when subagents are available): dispatch one read-only subagent using the global subagent rules (include the Surprises ladder in the brief). Pass ONLY:
  1. The user's original problem statement in 1–3 plain sentences (what was asked for, not the proposed solution).
  2. The active change path (`openspec/changes/<change>/`).
  3. This skill.
  4. *(Optional)* Primary reference inputs the user supplied (UI sketches, wireframes, mockups, HTML prototypes, external specs) — omit if none.
  5. *(Rerun)* What changed since the last review; findings left unfixed, with their labels, marked `accepted` (the user chose to live with it; add their reason if given) or `open`; and fixed **[BLOCKER]**s, one line each. Leave out other fixed findings.
  Omit chat history, exploration notes, and author rationale. Present the subagent's report verbatim; if you disagree with a finding, add a clearly separated note afterward grounded in technical facts (not "we already decided this") rather than editing or dropping it.
- **When already running as the review subagent** (or when subagents are unavailable / inline review was requested): perform the review directly.
- **On a rerun:** review the changed parts as usual, and report only new **[BLOCKER]**s elsewhere. Repeat `open` items with their old label and leave `accepted` ones out, unless new facts change the risk. Last, check that each fixed blocker is really gone. Review everything from scratch again only if the user asks.

## What to review

Read `proposal.md`, delta `specs/`, `design.md` (if present), `tasks.md`, and any passed reference inputs. Cross-check claims against the actual codebase, `openspec/specs/`, and project guides (`AGENTS.md`, `CLAUDE.md`, `openspec/config.yaml`, ADRs, or equivalent constitution docs) — do not review the markdown in a vacuum.

### 1. Pragmatic senior-engineer check (KISS / YAGNI — look here first)
Judge the whole change against the original problem statement:
- **Over-engineering & YAGNI:** Does the proposal build more than the problem needs (speculative abstractions, extra config/flags, premature generality, "while we're here" additions)?
- **Timing ("is this the right moment?"):** Which parts can wait until the need is proven, or be split into a later change?
- **KISS / simpler path:** Is there a meaningfully easier way to get most of the value using existing codebase patterns, standard libraries, or already-installed dependencies? Name the concrete alternative; drop vague "simplify this" comments.

### 2. Gaps, consistency, and OpenSpec craft
- **Project rules & settled approaches:** Does the proposal contradict `AGENTS.md`, `openspec/config.yaml`, ADRs, or established repo patterns/guides?
- **Cross-artifact consistency:** Do `proposal.md`, delta `specs/`, `design.md`, `tasks.md`, and any passed reference inputs agree? Flag requirements with no tasks, tasks inventing unrequested scope, or conflicts with `openspec/specs/`.
- **Codebase fit & hidden assumptions:** Verify referenced files, APIs, types, and constraints exist and behave as assumed. Flag a missing failure case only when it affects core behavior, data integrity, or security; don't grow the spec with unlikely edge cases.
- **Spec & task hygiene:** Flag untestable/vague scenarios, implementation details leaking into behavioral specs, human-only checks placed in `tasks.md`, and padded manual verification items that can be automated or omitted.
- **Irreversible risks:** Highlight breaking contracts, data migrations, security/auth exposure, or lock-in that is cheap to fix now and expensive after coding.

Verify every finding against the artifacts, guides, or code; drop anything speculative or unconfirmed. List every blocker you find now rather than leaving some for a later round. An empty list is a good result.

## Report format

Start with **Big picture** (2–4 sentences): does this solve the actual ask at the right size, or is it overbuilt?

Then a single numbered list (so the user can say "apply #1 and #3, skip #2"), ordered by impact:
- **[BLOCKER]** — Coding this plan as written would go wrong: it solves the wrong problem, misses a required outcome, is far bigger than the ask, contradicts the codebase, specs or a mandatory project rule, or carries a serious risk that is hard to undo.
- **[CUT / QUESTION]** — Worth trimming or deciding before apply: a clearly simpler alternative, a part that can wait, or an ambiguity that would change the implementation.
- **[NOTE]** — Can proceed as is, at most 3, 1–2 sentences each: a known limited risk or a hygiene issue.

For each item: file/section, the problem, why it matters, and a concrete cut/fix (optional for notes).

End with a verdict:
- ✅ **Ready for human review** — Right-sized and coherent; notes are fine
- ⚠️ **Review with cuts/questions** — Sound direction, but worth trimming or deciding before apply
- ❌ **Rethink before applying** — Has blockers
