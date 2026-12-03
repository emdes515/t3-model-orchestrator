# Verified T3 Orchestrator Model Catalog

Reference inventory of providers and models verified via `orchestrator_capabilities` in T3 Code. Always re-check `orchestrator_capabilities` at the start of a new environment/thread.

## Active Child-Capable Providers (`canRunChildTask: true`)

### 1. OpenAI / Codex (`providerInstanceId: "codex"`)
- `gpt-6.2-sol` — Primary flagship for hard engineering, security, Firebase Rules, backend logic, and strict code reviews.
  - `options`: `{"reasoningEffort": "low" | "medium" | "high" | "xhigh" | "max" | "ultra", "serviceTier": "default" | "priority"}`
- `gpt-6.2-astra` — High-speed reasoning/coding model (`priority` default).
  - `options`: `{"reasoningEffort": "low" | "medium" | "high" | "xhigh" | "max" | "ultra", "serviceTier": "priority" | "default"}`
- Additional models: `gpt-6.1-terra`, `gpt-6.1-sol`, `gpt-6-astra`, `gpt-6-sol`, `gpt-6-luna`, `gpt-5.6-luna`.

### 2. Google / Antigravity (`providerInstanceId: "antigravity"`)
- `gemini-4-hydrogen` — Primary flagship for UI/UX architecture, bespoke SVG generation, visual polish, and SpecKit planning.
  - `options`: `{"thought_level": "low" | "medium" | "high" | "xhigh"}` (default `"high"`).

### 3. Mistral Vibe (`providerInstanceId: "acpRegistry_mistral_vibe"`)
- `zai-glm-5-3-flash-vibe-free` — Fast, zero-cost Mistral-hosted model ideal for independent cross-provider reviews, math/data checks, and quick audits.
  - `options`: `{"thinking": "low" | "high" | "max", "mode": "ask" | "accept-edits" | "smart-approve" | "auto-approve"}`

### 4. OpenCode (`providerInstanceId: "opencode"`)
Routes both free endpoints and OpenRouter models (`options`: `{"variant": "t3:default" | "low" | "medium" | "high" | "xhigh" | "max"}` depending on model):
- **Anthropic Claude (via OpenRouter — use when `claudeAgent` CLI is unavailable):**
  - `openrouter/anthropic/claude-sonnet-5.5` (recommended Claude workhorse)
  - `openrouter/anthropic/claude-sonnet-4.6`
  - `openrouter/anthropic/claude-fable-5.2`
  - `openrouter/anthropic/claude-opus-4.1`
  - `openrouter/anthropic/claude-haiku-5.5`
- **Google Gemini (via OpenRouter — fallback when Antigravity quota is reached):**
  - `openrouter/google/gemini-3.1-pro-preview`
  - `openrouter/google/gemini-3.5-flash`
  - `openrouter/google/gemini-3.5-flash-lite`
- **Mistral (via OpenRouter):**
  - `openrouter/mistralai/devstral-2512` (Devstral 2 — agentic coding)
  - `openrouter/mistralai/codestral-2508` (Codestral)
  - `openrouter/mistralai/mistral-large-2512` (Mistral Large 3)
- **OpenAI (via OpenRouter fallback):**
  - `openrouter/~openai/gpt-sol-latest`, `openrouter/~openai/gpt-astra-latest`, `openrouter/~openai/gpt-luna-latest`
- **Fast Free / Low-Cost Workers:**
  - `opencode/deepseek-v4.1-flash-free` (`variant`: `"low" | "high" | "max"`)
  - `modal/zai-org/GLM-5.3-Flash` (`variant`: `"t3:default" | "low" | "high" | "max"`)
  - `openrouter/z-ai/glm-5.3-prime`
  - `openrouter/deepseek/deepseek-v3.2`, `openrouter/deepseek/deepseek-r1-0528`

## Unavailable / Disabled Providers (Do Not Target Directly)
- `claudeAgent` (`claude-opus-5-5`, `claude-sonnet-5-5`, `claude-fable-5-2`, `claude-haiku-5-5`): `canRunChildTask: false` when `claude` CLI is not installed on `PATH` — route Claude tasks through `opencode` (`openrouter/anthropic/...`) instead.
- `cursor`, `grok`, `fx`, `kiro`, `muse`, `pi`: `canRunChildTask: false` (disabled).
