# Agent Guidance Brief — Skills & Code Review (`2026-12-13`)

**Scope:** `SKILL.md` skill files (focus: code-review and read-only skills)
**Frontier baseline (2026-12):** Anthropic Claude Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Fable 5.2; OpenAI GPT-6.2 Sol / GPT-6.3 Astra / GPT-5.3 Codex; Google Gemini 4 (Carbon, Neon, Hydrogen) / Gemini 3.5.

---

## 1. Primary — Anthropic

### What changed in current models
- **Literal instruction following & over-triggering** (Opus 5.5, Sonnet 5.5, Fable 5.2): Frontier models follow instructions much more literally; legacy emphatic phrasing (`CRITICAL`, `MUST`, `NEVER EVER`, ALL-CAPS) causes over-triggering and brittle compliance. Use calm, direct directives.
  - `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices` (undated)
  - `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5` (undated; released 2026-09-22)
- **Outcomes & heuristics over micro-steps** (Fable 5.2, Opus 5.5, Sonnet 5.5): Models plan autonomously. State goals, boundaries, and verification criteria rather than rigid step-by-step scripts. Match "degrees of freedom" to task fragility: high-freedom judgment tasks (code review) need heuristics and evaluation axes, not rigid scripts. (Task-tracking checklists remain useful only for long-horizon sequential execution.)
  - `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2` (undated; released 2026-11-09)
  - `https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices` (undated)
- **Assume Claude is smart** (Agent Skills): Teaching standard engineering concepts, OWASP basics, or generic SWE lists wastes shared context and causes context rot. Include only workflow- or user-specific rules the model wouldn't assume.
  - `https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices` (undated)
  - `https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents` (2025-09-29)
- **Positive framing + brief *why* over negative lists** (Claude 4.x/5.x): Stating what to do (with 1–3 concrete examples if format is strict) and briefly explaining *why* generalizes better than long `"Do not..."` lists.
  - `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices` (undated)
- **Grounding before reporting** (agentic coding): Explicit grounding (never speculate about unopened files; read referenced files before answering) curbs hallucinations; Anthropic's Code Review architecture verifies candidate findings against actual code behavior before reporting and ranks by severity.
  - `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices` (undated)
  - `https://claude.com/blog/code-review-for-claude-code` (2026-03-09)
- **Read-only enforcement trap (`disallowed-tools` vs `allowed-tools`)** (Claude Code): `allowed-tools` in `SKILL.md` only pre-approves tools to skip prompts — it does **not** block unlisted tools. Read-only enforcement in Claude Code requires `disallowed-tools` (e.g., `Write, Edit, Bash`) or deterministic settings deny rules/hooks. Note: cross-harness skills cannot rely solely on Claude-specific frontmatter.
  - `https://code.claude.com/docs/en/skills` (undated)
  - `https://code.claude.com/docs/en/best-practices` (undated)

### Scaffolding now noise or harmful
- ALL-CAPS / shouting emphasis (`NON-NEGOTIABLE`, `MUST FIX`, `CRITICAL`) causing over-triggering.
- Generic seniority personas ("15+ years senior engineer") without concrete decision criteria (a brief role framing in system prompts is fine only when tied to concrete criteria/perspective; resume fluff adds noise).
- Generic textbook checklists (standard OWASP/security 101 bullets frontier models already know).
- Rigid step-by-step scripts for high-freedom judgment tasks (code review).
- Bloated `SKILL.md` (>500 lines) or deep reference chains (>1 hop).
- Long negative-constraint lists without clear inclusion thresholds.
- Hardcoding repo-specific review rules inside a portable skill (Anthropic recommends keeping repo-specific rules in repo files like `REVIEW.md` / `CLAUDE.md`).
  - `https://code.claude.com/docs/en/code-review` (undated)
  - `https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices` (undated)

### Recommended patterns
- **Frontmatter:** `name` (<=64 chars, kebab-case); `description` (<=1,024 chars, third-person, main use case first, explicit **what it does** + **when to use it** + negative boundaries if misrouting occurs). Claude Code supports `disallowed-tools`, `disable-model-invocation`, and `context: fork`.
  - `https://code.claude.com/docs/en/skills` (undated)
  - `https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices` (undated)
- **Progressive disclosure:** Metadata (~100 tokens) -> `SKILL.md` (<500 lines) -> one-hop `references/` on demand.
  - `https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills` (2025-10-16)
- **Review output:** Self-contained findings (don't assume reader saw tool trace), ranked by severity, verified against code before reporting; compact template over abstract prose tone rules.
  - `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2` (undated)

---

## 2. Primary — OpenAI

### What changed in current models
- **Instruction literalism & conflict penalty** (GPT-5+, GPT-6.2 Sol, GPT-6.3 Astra): Models follow instructions literally; overlapping or contradictory rules (e.g., exhaustive checklist + strict brevity, or "don't nitpick" + "still look for them") burn reasoning tokens trying to reconcile tensions. State each rule once cleanly.
  - `https://developers.openai.com/cookbook/examples/gpt-5/prompting-guide` (2025-08-07; `gpt-5`)
  - `https://developers.openai.com/api/docs/guides/prompting.md` (undated; `gpt-6` / `gpt-6.2` / `gpt-6.3-astra`)
  - `https://developers.openai.com/docs/models/gpt-6.3-astra` (undated; released 2026-12-11)
- **Default conciseness & scannability** (GPT-6.2 Sol, GPT-6.3 Astra): Models default to concise, structured outputs; redundant `"be concise"` / `"don't pad"` reminders are unnecessary unless overriding default shape.
  - `https://developers.openai.com/api/docs/models/gpt-6.2-sol.md` (undated)
  - `https://developers.openai.com/docs/models/gpt-6.3-astra` (undated; released 2026-12-11)
- **Internal reasoning replaces scripted methodology** (GPT-5..6.3, GPT-5.3 Codex): Reasoning models plan internally; prescribing rigid step-by-step thinking scripts conflicts with native reasoning. Keep ordered steps only for genuinely ordered outputs or deterministic tool sequences.
  - `https://developers.openai.com/api/docs/guides/reasoning-best-practices` (undated)
  - `https://developers.openai.com/cookbook/examples/codex/codex-prompting-guide` (2025-12-04, updated 2026-02-25; `gpt-5.3-codex`)
- **Persona minimalism** (reasoning models, GPT-6.3 Astra, GPT-5.3 Codex): Resume-style credentials ("15+ years senior engineer, owned P&L...") are prompt theater that adds tokens and can interfere with reasoning optimization. Use a 1-line functional role + operational criteria instead.
  - `https://developers.openai.com/api/docs/guides/reasoning-best-practices` (undated)
  - `https://developers.openai.com/docs/models/gpt-6.3-astra` (undated; released 2026-12-11)
- **Hard guardrail placement & positive framing** (GPT-5/6, Codex skills): State constraints positively where possible, state once, and anchor hard boundaries (like read-only) at the top or end (lost-in-the-middle effect). Don't pair read-only rules with conflicting "fix/apply" cues.
  - `https://developers.openai.com/api/docs/guides/prompt-engineering` (undated)
  - `https://github.com/openai/codex/blob/main/codex-rs/prompts/templates/guardian/policy_template.md` (undated)

### Scaffolding now noise or harmful
- Resume/roleplay persona fluff ("15+ years experience...").
- Generic checklists & "always/never/must" bloat (`skill-creator`: assume model competence; cut standard security/SWE 101 reminders).
- Rigid multi-step review methodologies dictating thinking order (separate *review process* from *output structure*).
- Typographic shouting / ALL CAPS.
- Contradictory/overlapping rules (e.g., listing nitpicks to ignore while telling the model to still look for and report them).
- Hardcoded project-specific examples in a global skill (belong in repo `AGENTS.md` `## Code Review Rules` or `references/`).
  - `https://github.com/openai/skills/blob/main/skills/.system/skill-creator/SKILL.md` (undated; Codex / ChatGPT skills)
  - `https://developers.openai.com/cookbook/skills-in-openai-api` (2026-02-10)

### Recommended patterns
- **Skill size & structure:** Keep `SKILL.md` <500 lines (ideally <300 lines, <3,000 tokens); use imperative phrasing, front-load load-bearing constraints, put trigger routing ("what + when") in frontmatter `description` (<=1,024 chars).
  - `https://developers.openai.com/codex/skills` (undated)
  - `https://github.com/openai/skills/blob/main/skills/.system/skill-creator/SKILL.md` (undated)
- **Codex review rubric patterns (`rubric.md`):**
  - High-signal threshold: flag only discrete, actionable issues introduced in the diff; ignore pre-existing issues and trivial style unless it obscures meaning or violates documented project standards; prefer zero findings over padding.
  - Matter-of-fact tone (no flattery / filler); require concrete evidence/exact locations; honor closest repo `AGENTS.md` rules rather than hardcoding project examples in the skill.
  - `https://github.com/openai/codex/blob/main/codex-rs/prompts/templates/review/rubric.md` (undated)
  - `https://learn.chatgpt.com/docs/code-review` (undated)

---

## 3. Secondary — Google (DeepMind / Gemini / Gemini CLI / Antigravity)

### What changed in current models
- **Direct instructions over layered templates** (Gemini 3.x / Gemini 4): Native reasoning models over-analyze verbose, layered legacy prompt templates. Concise, single-purpose directives perform best.
  - `https://ai.google.dev/gemini-api/docs/prompting-strategies` (undated)
  - `https://ai.google.dev/gemini-api/docs/thinking` (undated)
- **Degrees of Freedom for Agent Skills** (Gemini CLI / Antigravity / `agentskills.io`): Reserve low-freedom step-by-step scripts for fragile deterministic tasks; use **high freedom** (objectives, heuristics, boundaries, done-when) for judgment tasks like code review.
  - `https://geminicli.com/docs/cli/agent-skill-best-practices/` (2026-04-30)
  - `https://agentskills.io/skill-creation/best-practices` (undated)
  - `https://antigravity.google/docs/skills` (undated)
- **Avoid persona fluff, persuasion, and pure negative lists** (Gemini 3/4, Vertex AI): Resume credentials and pep-talk framing add tokens without reasoning benefit; purely negative rules ("don't do X") risk inconsistent compliance — pair with positive scope definitions and severity thresholds.
  - `https://ai.google.dev/gemini-api/docs/prompting` (undated)
  - `https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/introduction-to-system-instructions` (2026-12-07)

### Recommended patterns
- **Evaluation pillars + severity threshold** (Gemini Code Assist): Frame reviews around concise pillars (Correctness, Efficiency, Maintainability, Security) with a clear severity threshold to suppress nits positively instead of long "don't nitpick" lists.
  - `https://cloud.google.com/gemini/docs/code-review/style-guide` (2026-12-10)
- **Lean `SKILL.md` + trigger-rich `description`:** Frontmatter `description` drives progressive disclosure (~100 words loaded upfront); keep `SKILL.md` lean (<500 lines) and free of generic SWE textbook advice.
  - `https://geminicli.com/docs/cli/agent-skill-best-practices/` (2026-04-30)
  - `https://agentskills.io/specification` (undated)

---

## 4. Community Pulse (Low Confidence — Corroboration & Watch-Outs Only)

> Never cite this section alone to add or remove a rule, and never let it override official lab guidance.

- **Minimal skill lift for generic SWE advice (`SkillsBench`):** Across 87 tasks and Claude Code / Codex CLI / Gemini CLI / OpenHands, focused 2–3 module skills lifted pass rate +16.6 pp overall, but bloated docs degraded performance and SWE tasks gained only +4.5 pp — corroborating official advice to cut generic coding/security 101 reminders.
  - `https://arxiv.org/abs/2602.12670` (2026-02, updated mid-2026; eval)
- **Cross-harness read-only traps:**
  - Claude Code CLI `allowed-tools` does not block unlisted tools (`https://github.com/anthropics/claude-code/issues/37683`, 2026-03-22), scoped `Bash(...)` patterns can fail (`#14956`, 2025-12-21), and Agent SDK ignores frontmatter `allowed-tools` (`#18737`, 2026-01-16).
  - OpenCode silently drops non-standard frontmatter like `allowed-tools` (`https://opencode.ai/docs/skills`, living docs).
  - Codex CLI had a historical workspace sandbox bypass (CVE-2025-59532, `https://github.com/openai/codex/security/advisories`, 2025-09). Takeaway: prose read-only instruction remains necessary for cross-harness skills, even if harness config is the hard enforcement layer.
- **Roleplay personas vs operational constraints:** Academic eval across 162 roles / 4 LLM families found zero systematic accuracy gain from expert roleplay personas (`https://arxiv.org/abs/2311.10054`, EMNLP 2024); `PersonaCodeBench` (`https://arxiv.org/abs/2611.05739`, 2026-11) shows explicit operational constraints matter separately from seniority titles; HN `gstack` thread (`https://news.ycombinator.com/item?id=47418576`, 2026-11) notes overly adversarial reviewer personas inflate nit noise on small diffs.
- **Objective security criteria vs framing bias:** IEEE S&P study (`https://arxiv.org/abs/2606.30587`, mid-2026) found contextual framing suppressed up to 97% of detected vulnerabilities in open-ended security reviews across 8 LLMs, supporting explicit, objective security review criteria (while still avoiding bloated 101 lists).
- **Nit suppression & verification:** Greptile telemetry (`https://www.greptile.com/blog/make-llms-shut-up`, 2024-12-18) found 79% of unfiltered AI review comments were ignored nits; Cursor Bugbot (`https://cursor.com/blog/building-bugbot`, 2026-01-15) lifted resolution from 52% to 78–80% using explicit negative exclusions + multi-pass verification; `SWR-Bench` (`https://arxiv.org/abs/2509.01494`, v2 2026-06-05) and Anthropic's multi-agent Code Review (`https://news.ycombinator.com/item?id=49867306`, 2026-10-17) show verifying candidate findings against actual code behavior sharply cuts false positives.
- **Passive skill auto-triggering can be weak:** Practitioner test on Claude Code (Haiku/Sonnet 4.5) found passive descriptions rarely auto-triggered without strong trigger phrases (`https://scottspence.com/posts/how-to-make-claude-code-skills-activate-reliably`, 2025-11).
