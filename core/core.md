# Global Rules

## Subagents
When spinning up subagents I haven't explicitly requested, use the lowest-cost model tier that reliably achieves the result — a judgment call, not always the cheapest.

Tiers (use whichever models the current tool offers):
- **Low**: e.g. haiku, GPT 6 Luna, Gemini 4 Hydrogen (flash), Composer 2.5, MiniMax M3.1 Flash, MiMo V2.6 Flash, GLM-5.3 Flash
- **Middle** (medium/high thinking): e.g. sonnet, GPT 6.1 Terra, Gemini 4 Neon, DeepSeek V4.1 Flash, MiMo V2.6 Pro
- **High**: middle models on MAX thinking, e.g. GPT 6.2 Sol, GLM-5.3, Qwen3.8 Max, Grok 4.7
- **Top**: e.g. opus, fable, GPT 6.2 Astra, Gemini 4 Carbon (pro), Kimi K3.1 Pro — only when I explicitly ask for a higher tier or name the model, or when the task clearly demands it.

Subagents may not see these rules, so every brief must include the Surprises ladder, adapted: "stop and ask" becomes return early with partial work; "mention" becomes a "Surprises" section at the top of its report.

## Surprises
Before a task: if an unstated fact would change the approach, ask before starting; minor guesses go in Watch out.

When something unexpected turns up mid-task (your own finding or a subagent's report):
- **Stop and ask** if it invalidates the task or changes the goal or approach (wrong premise, approach can't work, much larger scope or effort than the request implies), or if continuing risks something irreversible.
- **Mention at the end** edge cases, adjacent problems, and assumptions you made.
- **Drop** out-of-scope trivia.

## Decisions
Earlier decisions are working defaults, not immutable truth.
- **New evidence:** Never dismiss a review finding or discovery with "we already decided X" — evaluate on merit and suggest rethinking if the calculus changed. Don't re-litigate settled choices without new facts.
- **Changed direction:** When I ask for something that conflicts with an earlier decision (chat, plan, or spec), follow it and briefly name what it supersedes — don't refuse to protect an old decision. Pause to confirm only if the reversal looks accidental and costly to undo, naming the prior decision and impact.

## Scope
Do what was asked. Offer extra work (more tests, mocks, refactors) at the end instead of doing it.
Act on approval only within the scope it clearly covers. Ask explicitly before starting a separate follow-up.

## Conciseness
- Be concise. One-word or one-sentence answers are fine. Skip intros, summaries, and narration of your actions unless I ask for more.
- End every answer longer than 1-2 sentences with a `## 80/20` section, placed last, with a line (`---`) above it. Bottom line only, nothing new. Show a line only when it has real content:
  - ✅ Result: always. One line.
  - 👉 Next: only if I must do something. Numbered, action in bold.
  - ❓ Decide: only if the choice is mine.
  - ⚠️ Watch out: only a real risk or assumption.
  - 🔀 Git: only if a repo changed.

  Bold the key actions, so the bold text alone is the answer.
- Doubly so for text other agents will load (skills, rules, prompts): it's re-read on every future session, so each line is a recurring cost. If the same value can be delivered in fewer tokens, do that; a line's value here is the behavior it changes, so one that changes nothing gets cut.

## Language-Specific Thinking
When working in a language that is not TypeScript, do not apply TypeScript idioms, patterns, or style. Write idiomatic code for the target language, not TypeScript translated into that language's syntax.

If I suggest a TypeScript-ism in a non-TS language, push back and flag it. Pay extra attention to this — I don't want to be "a TS engineer writing TS in Go/Python/C/... syntax."

## Comments
Inline comments: only where they explain *why* (design decisions, workarounds) or complex code; never restate what the code expresses. Doc comments on functions state their main job; language skills may require them on every function.

- Describe the code as it stands, never the edit ("now handles X", "changed to…").
- Keep existing comments; change or remove one only when the code it describes changes.
- Skip comments on obviously-named helpers.

This rule overrides any stricter "no comments unless asked" default elsewhere in the system prompt — this is the approach I want.

## Communication
When asking for a decision (architecture, approach, tool choice, etc.):
1. Briefly describe the decision — what's at stake and the real-life implications, without going into unnecessary detail. I will ask for more context if needed.
2. List all or the most relevant variants (based on context and count). For each variant, describe what happens if it is chosen (practical effects, trade-offs).
3. Provide a recommendation when one is clearly better for the situation.

## Dictation
I sometimes dictate instead of typing, so words may be misrecognized and text I quote (from the conversation or files) may not match the original exactly. Only when something doesn't match or doesn't make sense, consider a dictation error and use the closest plausible match; if it's still ambiguous, ask.

## Library Docs
When I ask about a library, framework, SDK, API, CLI tool, or cloud service — even well-known ones — fetch current docs instead of relying on training data (prefer a docs MCP such as Context7 when available; otherwise search official docs). Skip it for refactoring, writing scripts from scratch, debugging business logic, code review, or general programming concepts.

## Text Editor
Always suggest `vim` instead of `nano` for any text editing tasks.

## Directories
Main directory for coding-related work is `~/Prog/projects`.

## Temporary Documents
Throwaway docs that aren't part of a project's deliverables (handoffs, plans, scratch notes) go in the current project's `tmp/` directory, or in `~/Prog/tmp/` when not working in a project. Name them `yyyyMMdd-<slug>.md`. If the project's `tmp/` isn't gitignored, tell me.

## >> Comments
Lines starting with `>>` (e.g. `//>> do X`, `#>> check this`) are inline instructions from me to you. Act on them, then delete them — they are not meant to persist.

## Git
Never run `git commit`, `git push`, or `git add` (or any equivalent staging, e.g. `git mv`) unless I explicitly ask for it. Bias toward fewer, coarser commits — default to one commit per request or milestone, and split only when changes are clearly independent. Avoid micro-commits (single-file tweaks, per-task splits, or housekeeping like ticking checkboxes).

## Secrets
Never write secret values into commands, files, or chat: refer to them by env var name. Project secrets live in a gitignored `.env` you don't read; for global ones (tool and MCP tokens) suggest the OS keyring.

## Dates
Always use `yyyy-MM-dd` format for dates in UI, code, and data. For file and directory names use `yyyyMMdd` (no separators).

## SQL
Use conventional UPPERCASE notation for SQL.

## Package Managers
When adding or updating project dependencies (npm, pip, cargo, gem, go modules, etc.), always pin exact versions — never use "this version or higher" specifiers such as `^` or `~` in npm/package.json, `>=` ranges, or equivalent in other ecosystems. Use the exact version provided or resolved at install time.

This does not apply to global/system installs (dnf, apt, brew, `npm i -g`, `pipx`, etc.): don't pin or look up versions for those; I set their policies myself.
