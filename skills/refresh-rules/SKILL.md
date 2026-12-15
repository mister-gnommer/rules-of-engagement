---
name: refresh-rules
ver: 2
description: Audit core rules, skills, or project rules against current official AI lab guidance (Anthropic, OpenAI, Google) and propose cited updates. Use only when the user invokes it or asks for it.
disable-model-invocation: true
---

# Refresh rules

Audit rules or skills against current official AI lab guidance, cut obsolete model scaffolding, and propose cited updates.

## 1. Resolve targets

Accept whatever the user points to: one or more skills, `core/` rules, all skills, or project rules (`AGENTS.md`, `CLAUDE.md`, project-local skills). If unspecified, ask.

Locate the local `rules-of-engagement` clone (`$REPO`) when targeting global rules/skills, stopping at the first hit:
1. Current directory, if its `origin` remote is `mister-gnommer/rules-of-engagement`.
2. Symlink target of `~/.claude/CLAUDE.md`, `~/.config/opencode/AGENTS.md`, `~/.codex/AGENTS.md`, or `~/.gemini/GEMINI.md`, up two levels.
3. `@` import path in `~/.claude/CLAUDE.md`, up two levels.

Never edit installed copies in `~/.agents/skills/` (`skills update` overwrites them).

Note the target type(s) (`core` system-prompt rules, `skill` files, or project rules) so research focuses on applicable guidance.

## 2. Research current guidance

Check `tmp/` (project `tmp/`, or `~/Prog/tmp/` outside a project) for a `yyyyMMdd-agent-guidance-brief.md` under 7 days old matching the target scope. If found and the user didn't ask for fresh research, reuse it and state its date.

Otherwise, dispatch parallel research subagents split by source tier (use fast, web-capable models; include the Surprises ladder in each brief):
1. **Primary — Anthropic:** official engineering blog and Claude / Claude Code docs (prompting, skills, tool use, agent harnesses).
2. **Primary — OpenAI:** official blog, cookbook, and GPT / Codex prompting and agent guides.
3. **Secondary / Tertiary:** Google (DeepMind / Gemini prompting & agent docs); Meta or other labs only when relevant to the target.
4. **Community pulse (low confidence):** Reddit, Hacker News, and practitioner engineering blogs — only empirical findings, evals, or concrete harness quirks/regressions; skip cargo-cult prompting tips and SEO/AI-slop posts.

Research requirements:
- Target the **newest publicly available frontier models** relative to today's date; discount dated advice and unverified anecdotes.
- If subagents lack web access in the current harness, run web search from the main agent (or via web-capable delegates) rather than relying on training data.
- Each researcher returns a concise brief: what changed in current models, scaffolding now considered noise/harmful, and recommended patterns — every item backed by **exact URL, date, and model generation**.

Merge into one tight brief (keeping Community pulse in a separate low-confidence section) and save to `tmp/yyyyMMdd-agent-guidance-brief.md` (warn the user if the project's `tmp/` is not gitignored).

## 3. Review targets

- **1–3 targets:** deep-review directly.
- **Many targets (e.g. all skills):** run a triage pass against the brief first (or parallel batches of 3–5 skills) to identify the highest-impact files, then deep-review the flagged set.

**Reviewer panel:**
- **Cross-provider available** (e.g. T3 `delegate_task` — check available providers once first): dispatch parallel reviewers across primary model families (Anthropic + OpenAI; add Google if helpful and distinct from the main agent).
- **Not available:** fall back to native subagents or main-agent review.

Pass each reviewer the distilled brief, the target file(s), the rules loaded alongside them (for a skill: `$REPO/core/` files and the project's `AGENTS.md`/`CLAUDE.md` if any; for `core/`: overlays and skills that refine the same topic), the Surprises ladder, and these rules:
- **Prune capability scaffolding, preserve user preferences:** target outdated model workarounds (defensive reminders, rigid step-by-step checklists, redundant formatting hacks, noisy triggers). Do **not** recommend deleting personal workflow conventions or hard safety rules (git rules, pinned deps, date/editor preferences, response format) just because models improved — only tighten wording if bloated.
- Back every finding with quoted lines from the target and a source from the brief (tier, lab, date, URL) — or an explicit token/clarity rationale if pure tightening.
- Treat **Community pulse** as corroboration or a flagged watch-out only — never cite it alone to add or remove a rule, and never let it override official lab guidance.
- **Cross-check co-loaded rules:** flag conflicts (a literal model obeying both produces odd output), duplicates, and rules sitting in the wrong file. Findings may target those files too.
- Classify each finding: `Remove` | `Tighten` | `Update` | `Move` (e.g. `core.md` ↔ tool overlay `claude.md`/`codex.md` or a skill).

## 4. Synthesize and propose

Merge reviewer outputs into one numbered list ordered by impact. Drop unsupported opinions. For each item show:
- **Target & quoted lines**
- **Action:** `Remove` | `Tighten` | `Update` | `Move`
- **Rationale & source:** source tier, lab, date, URL (or token-reduction note)
- **Model agreement:** consensus vs single-family view (if Anthropic and OpenAI disagree, flag whether the rule belongs in `core/claude.md` or `core/codex.md` instead of `core/core.md`)
- **Proposed diff**

## 5. Apply on approval

Wait for the user to approve all or selected items before editing any file.
- **Target in `$REPO` from another workspace:** stop at the proposal and diffs; do not edit `$REPO` across workspaces.
- **Target in this workspace:** apply approved diffs and bump `ver` by 1 on edited `$REPO/skills/*/SKILL.md` files whose `ver` matches `HEAD`. Never commit or push unless asked.
- For applied `$REPO` edits, note propagation: symlinked `core/` applies next session / `/compact` (`core/codex.md` needs `/sync-setup`); `skills/` needs commit, push, and `skills update` (or `/sync-setup`).
