# Paperclip

> **A 12-agent local LLM platform that cut AI costs ~98%.**

**Part of [Stackeroo](https://stackeroo.app)** · **[Read the full case study →](https://stackeroo.app/labs/paperclip)**

---

## The problem

Running six AI-powered SaaS products concurrently on bootstrapped infrastructure means every dollar of AI cost matters. The first version of the Stackeroo pipeline paid cloud API fees on every task, regardless of complexity — a content draft used the same frontier model as a complex legal analysis, and a simple classification went through the same expensive path as novel reasoning.

Three failure modes:

- **Cost scaling linearly with usage** — every new user made the AI bill worse, with no efficiency gains from scale
- **External dependency risk** — a single rate-limit or outage could take all six products down simultaneously
- **Latency variance** — 200–5000ms per call, making sub-second SLAs impossible on user-facing features

## The insight

> **`local vs cloud isn't binary — it's a routing problem.`**

A 9-billion-parameter open-weight model (Qwen) running locally on an RTX 4070 can handle roughly 80% of tasks previously sent to frontier cloud models: classification, extraction, summarization, template expansion, simple reasoning, pattern matching, schema validation.

The remaining 20% — novel reasoning, long-context synthesis, anything with legal or financial consequence — still benefits from cloud frontier models. But routing those tasks *selectively* preserves quality where it matters without paying cloud prices for the easy 80%.

## The architecture

12 specialized agents, each owning a domain:

- **9 local-first agents** — research, code review, content generation, data validation, extraction, classification, summarization, outreach personalization, fraud scoring → route primarily to Qwen 9B on RTX 4070
- **3 cloud-first agents** — planning, complex reasoning, long-context synthesis → route primarily to Claude Sonnet / Opus
- **Shared memory store** for context passing between agents (output of one agent becomes input to another with no custom integration code)
- **Central router** evaluates each task across 4 dimensions before dispatch
- **Automatic fallback chain** when the primary model fails (timeout, rate limit, malformed response)

## The routing logic

Every task enters through a central router that evaluates four dimensions:

1. **Complexity class** — classification / extraction / summarization route local; multi-step reasoning / novel problem solving route to cloud
2. **Latency budget** — sub-500ms SLAs bias local; 5+ second tolerance allows either
3. **Cost ceiling** — per-task cost cap enforced; early-exit if budget chews through
4. **Quality requirement** — compliance / legal / financial tasks bias toward cloud frontier models

The router's decision runs in ~1ms — just Python conditionals, not another LLM call.

## Results

- **~98%** reduction in per-query AI costs vs pure-cloud baseline
- **~80%** of query volume handled by local Qwen inference
- **~20%** routed to cloud for genuinely complex tasks
- **Sub-100ms latency** on the local path for warm inference
- **Improved resilience** — cloud outages no longer cascade across products

The savings funded infrastructure for the next phase of Stackeroo — instead of paying cloud APIs, that budget went into local GPU capacity, the video generation pipeline, and the shared data layer.

## Tech stack

| Layer | Technology |
|---|---|
| Orchestration | Python async task queue, custom routing layer |
| Local inference | Qwen 9B via OpenCode on NVIDIA RTX 4070 |
| Cloud inference | Claude Sonnet / Opus via Anthropic API |
| State | Shared memory store with scoped agent access |
| GPU coordination | Mutex layer shared with [quant-stack-video](https://github.com/aaronishere2025-bot/quant-stack-video) |
| Deployment | Docker Compose on Hetzner VPS, Stackeroo monorepo |

## Note on this repo

This is a **highlight repo** showing architecture and key technical decisions. The production codebase is private. The full long-form case study lives at **[stackeroo.app/labs/paperclip](https://stackeroo.app/labs/paperclip)**.

---

*Part of the [Stackeroo](https://stackeroo.app) stack · 2025–Present*
