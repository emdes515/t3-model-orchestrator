---
name: t3-model-orchestrator
description: Select optimal AI providers and models (OpenAI Codex, Google Gemini, Anthropic Claude, Mistral, DeepSeek/GLM) and orchestrate parallel subagent delegation in T3 Code. Use before delegating any task, when planning multi-agent work, performing cross-provider code reviews, or handling model quota fallbacks.
---

# T3 Model Orchestrator

Systematic model selection, anti-bias routing, and parallel delegation protocol for T3 Code (`delegate_task`).

## 1. Mandatory Pre-Flight

1. **Discover live models first:** Call `orchestrator_capabilities` once per thread before the first `delegate_task`. Never guess or rely on stale model IDs.
2. **Never forget OpenAI / Codex:** Do not default exclusively to your own model family. Actively route backend, security, architecture audits, hard debugging, and critical TypeScript/data logic to **`codex` (`gpt-6.2-sol` / `gpt-6.2-astra`)**.
3. **Pass skill paths explicitly:** External providers (`codex`, `opencode`, `acpRegistry_mistral_vibe`) do not auto-load your local skills. Always include exact absolute `SKILL.md` paths in the `task` prompt.

## 2. Task-to-Model Routing Matrix

Choose the lowest-cost tier that reliably solves the task, while enforcing provider diversity:

| Task Type | Primary Provider & Model | Recommended Options | Why & When to Use |
| :--- | :--- | :--- | :--- |
| **Critical Code, Backend, Security, Audits, Hard Bugs** | `codex` → `gpt-6.2-sol` | `{"reasoningEffort": "high"}` (or `"xhigh"`) | Strongest deterministic reasoning for TypeScript, Firebase Rules, server logic, edge-case fixing, and rigorous code review. |
| **Fast High-IQ Implementation (OpenAI)** | `codex` → `gpt-6.2-astra` | `{"reasoningEffort": "medium", "serviceTier": "priority"}` | Rapid multi-file TypeScript/React implementation when `gpt-6.2-sol` `high` is overkill. |
| **UI/UX, SVG Artwork, Design Systems, SpecKit** | `antigravity` → `gemini-4-hydrogen` | `{"thought_level": "high"}` (or `"xhigh"`) | Best spatial/visual taste, bespoke SVG craft, Tailwind/CSS layout, and product/SpecKit planning. |
| **Copywriting, Long-Context Synthesis, Nuanced Review** | `opencode` → `openrouter/anthropic/claude-sonnet-5.5` (or `claude-sonnet-4.6` / `claude-opus-4.1`) | `{"variant": "high"}` | Natural Polish/English prose, editorial polish, and independent architectural review. *(Note: use `opencode`, because local `claudeAgent` CLI may not be installed.)* |
| **Fast Free Cross-Provider Review & Audits** | `acpRegistry_mistral_vibe` → `zai-glm-5-3-flash-vibe-free` | `{"thinking": "high", "mode": "auto-approve"}` | Zero-cost, fast independent reviewer for diffs, math/data sanity checks, and PDF/UI audits. |
| **Mistral Coding / Refactoring** | `opencode` → `openrouter/mistralai/devstral-2512` (or `codestral-2508`, `mistral-large-2512`) | `{"variant": "t3:default"}` | Specialized coding/refactoring alternative when diversifying load. |
| **Simple Scripts, Formatting, Boilerplate, Unit Tests** | `opencode` → `opencode/deepseek-v4.1-flash-free` or `modal/zai-org/GLM-5.3-Flash` | `{"variant": "low"}` or `{"variant": "high"}` | Fast, free execution for well-scoped, low-risk tasks. |

For the full verified provider/model inventory and disabled-provider notes, read [references/model-catalog.md](references/model-catalog.md).

## 3. Cross-Provider Review Rule

Never let the same model family both author and approve non-trivial changes:
- **Code written by `gemini-4-hydrogen`** → Review with `codex/gpt-6.2-sol` or `acpRegistry_mistral_vibe/zai-glm-5-3-flash-vibe-free` or `opencode/anthropic/claude-sonnet-5.5`.
- **Code written by `codex/gpt-6.2-sol`** → Review with `antigravity/gemini-4-hydrogen`, `opencode/anthropic/claude-sonnet-5.5`, or `acpRegistry_mistral_vibe/zai-glm-5-3-flash-vibe-free`.
- **UI / Visual / PDF artifacts** → Audit page-by-page or viewport-by-viewport (`320px`, `390px`, `1440px`) with a second provider before declaring done.

## 4. Quota & Failure Fallbacks

If a provider hits rate limits or quota exhaustion (`Individual quota reached`):
- `antigravity/gemini-4-hydrogen` exhausted → Route implementation to `codex/gpt-6.2-sol` (`reasoningEffort: "high"`) or `opencode/anthropic/claude-sonnet-5.5`; route UI checks to `opencode/google/gemini-3.1-pro-preview`.
- `codex/gpt-6.2-sol` throttled → Fallback to `codex/gpt-6.2-astra` or `opencode/anthropic/claude-sonnet-5.5`.
- `opencode/*-free` throttled → Fallback to `acpRegistry_mistral_vibe/zai-glm-5-3-flash-vibe-free` or `codex/gpt-6.2-astra`.

## 5. Parallel Delegation & Token Hygiene

1. **Isolation:** Use `isolation: "worktree"` whenever two delegates edit files concurrently or when the root workspace has uncommitted changes.
2. **Async, No Polling:** Always call `delegate_task` with `mode: "async"` and a unique `clientRequestId`. End your turn and wait for T3 wakeup — never poll `task_status` in a loop.
3. **Strict Return Contract:** Require every delegate to return at most **5–8 lines**: changed file paths, concise summary, and exact verification commands/results (`tsc`, tests, lint, build).
4. **Verify Before Merge:** Push from the worktree, open/merge the PR cleanly from the root repo, and run final verification on a clean detached `origin/main` checkout.
