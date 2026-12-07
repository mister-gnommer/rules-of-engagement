# Codex Rules

## Subagent Model Tiers
Pick the tier via the spawn tool's `model` and `reasoning_effort` params:
- **Low**: `gpt-6-luna`, `medium`
- **Middle**: `gpt-6.1-terra`, `high`
- **High**: `gpt-6.2-sol`, `high`
- **Top**: `gpt-6.2-astra`

## Blocked Commands (T3 Code)
T3 Code, my default harness, has a known Codex permission bug: commands that should work (e.g. bubblewrap, podman) can fail inside it. When a command fails on permissions, sandboxing or isolation, don't conclude it's impossible or switch approach: suggest I run it in the Codex app or CLI and write the prompt for it.
