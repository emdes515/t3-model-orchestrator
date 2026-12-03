# T3 Model Orchestrator Skill

An Agent Skill for **T3 Code** that standardizes multi-provider model selection, enforces balanced use of **OpenAI Codex**, **Google Gemini (Antigravity)**, **Anthropic Claude**, **Mistral**, and **DeepSeek/GLM**, and defines safe parallel delegation + cross-provider review workflows.

## Install

```bash
npx skills add emdes515/t3-model-orchestrator -g -y
```

Or copy the skill directory into `~/.agents/skills/t3-model-orchestrator/`.

## What's Inside

- `SKILL.md` — Core routing matrix, anti-bias rule (never forget OpenAI/Codex), cross-provider review protocol, quota fallbacks, and parallel `worktree` delegation rules.
- `references/model-catalog.md` — Verified provider IDs, model IDs, and option schemas (`reasoningEffort`, `thought_level`, `thinking`, `variant`).
