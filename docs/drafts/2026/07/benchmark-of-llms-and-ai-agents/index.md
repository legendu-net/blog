---
title: Benchmark of LLMs and AI Agents
created: '2026-07-21T23:01:21.529121-07:00'
date: '2026-12-01T16:33:00-08:00'
authors:
  - bendu
label: benchmark-of-llms-and-ai-agents
license: CC-BY-4.0
tags:
  - AI
  - LLM
  - agents
  - benchmark
  - OpenCode
  - Antigravity
  - DeepSeek
  - Gemini
  - GPT
---

**Things on this page are fragmentary and immature notes/thoughts of the author. Please read with your own judgement!**

- [Models.dev - An open-source database of AI models](https://models.dev/)

- [Artificial Analysis Coding Agent Benchmarks](https://artificialanalysis.ai/agents/coding-agents?coding-agents-performance-chart=benchmark-score-by-eval)

- [Benchmarking Coding Agents on Databricks’ Multi-Million Line Codebase](https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase)

- [LLM Rankings](https://openrouter.ai/rankings)

## LLM Subscriptions

### Free

- [Gemini Free Tier](https://aistudio.google.com/)

  - **Gemini 4 Hydrogen** (`gemini-4-hydrogen`) can be accessed for free without Antigravity CLI via Google AI Studio (separate from Google AI Pro billing).
  - Strictly capped at **20 requests per day (RPD), 5 RPM, and 250K TPM**—viable only for lightweight scripts rather than agentic coding loops—and allows Google to use free-tier prompts for product improvement.

- [OpenCode Free Tier](https://opencode.ai/)

  - Automatically included in OmniRoute and no signup is required.
  - Installing the OpenCode CLI (`npm install -g opencode-ai`, v2 required) unlocks rotating built-in free models without a credit card or external API key. Direct API calls to OpenCode's inference endpoints require paid credits; free-tier access is locked to the official OpenCode client.
  - Enforces an unpublished dynamic daily request cap (~500–966 requests/day depending on upstream capacity) and a **200,000-token** context window limit (vs. 1M tokens on paid Go/Zen plans).
  - **DeepSeek V4.1 Flash Free** (`deepseek-v4.1-flash-free`) *(winner for active coding)*: strongest overall \$0 choice for interactive daily coding and code reviews—higher benchmark rank (70/100 on BenchLM), significantly faster generation speeds, superior multi-step debugging, code migration, and terminal/shell execution, with **zero data retention** on OpenCode's free tier.
  - **GLM 5.3 Flash Free** *(best for second-opinion reviews & UI)*: slower reasoning speed and throttled during long sessions, but writes cleaner diffs with fewer false positives during code review and supports video/file inputs for frontend QA.

- Felo Free Tier

  - Automatically included in OmniRoute and no signup is required.

#### Coding Agent CLI Free Quotas (as of 2026-12)

For interactive daily coding and code reviews at \$0 cost, **OpenCode CLI** with **DeepSeek V4.1 Flash Free** (`deepseek-v4.1-flash-free`) is the strongest overall choice (combining high software engineering performance, zero data retention, and ~500–966 daily requests within a 200K context cap). Among proprietary first-party CLIs, **Antigravity CLI (`agy`)** offers the most usable free tier (with a small weekly quota), **Codex CLI** provides only a limited ChatGPT Free allowance, and **Claude Code** has no free tier at all.

```{list-table} Coding Agent CLI Free Quota Comparison (as of 2026-12)
---
header-rows: 1
name: coding-agent-cli-free-quotas-table
widths: 20 10 30 40
---
* - Agent CLI
  - Free Tier?
  - Quota / Reset Window
  - Models & Notes
* - [OpenCode CLI](https://opencode.ai/)
  - Y[^ft-opencode]
  - Dynamic ~500–966 requests/day; 200K token context cap
  - Rotating built-in free models including **DeepSeek V4.1 Flash Free** (`deepseek-v4.1-flash-free`, zero data retention) and **GLM 5.3 Flash Free**; requires `opencode-ai` v2 CLI
* - [Antigravity CLI (`agy`)](https://antigravity.google/)
  - Y[^ft-agy]
  - Small weekly dynamic work-based quota + burst limits
  - Includes **Gemini 4 Hydrogen** and **Gemini 3.8 Flash** (third-party free models Claude 4.6 and GPT-OSS-120B were deprecated at the end of November 2026); check with `/usage` or `/quota`
* - [Codex CLI](https://github.com/openai/codex)
  - Y[^ft-codex]
  - Unpublished small daily/rolling allowance
  - Lighter/older models (unpublished exact list) via ChatGPT Free account
* - [Claude Code](https://github.com/anthropics/claude-code)
  - N[^ft-claude]
  - None
  - Requires Pro/Max plan or pay-per-token API
```

**Google Antigravity CLI Paid vs. Free Notes:** Keeping a paid **Google AI Pro** subscription provides a much larger `agy` quota refreshing every **5 hours** (shared across Gemini 4 Hydrogen, Neon, and Carbon where available on your plan; see [](#comparison-of-google-gemini-4-models)) plus access to Orchestrator and Claude Sonnet/Opus 5.5. Avoid custom `--agent` flags unless necessary, as they consume roughly **4x** the quota.

#### Practical Use Cases for Free Older-Model Quotas

- **Avoid on critical-path workflows**: Do not replace reliable paid/primary models in interactive or blocking tools (such as `ccm` for git/jj commit messages) with free older-model quotas—hitting an unexpected rate limit or weekly cap mid-workflow creates more hassle than the cost savings are worth.
- **Fallback routing**: Place free older models in a fallback tier behind a primary model in [OmniRoute](#ai-routing-services) or `ccm`.
- **Non-blocking batch jobs**: Offline classification, blog-post tagging/triage, or summarizing commit logs where hitting a rate limit simply pauses the batch.
- **Mechanical transformations**: Boilerplate generation, regex writing, docstrings, or HTML-to-MyST `list-table` conversions.
- **Pre-filtering / first-pass summarization**: Summarizing long logs or emails before escalating complex items to a frontier model.

### Cheap

- [DeepSeek](https://platform.deepseek.com/)

- [Qwen AI](https://qwen.ai/apiplatform)

- [OpenCode Go](https://opencode.ai/go)

- **GPT-6 Luna (API)** *(low-cost automated coding & CI/CD)*:

  - **Strengths:** Very low API pricing (\$0.10 per 1M input tokens, \$0.50 per 1M output tokens, 90% cached input discount) and a **1.05M token** context window; low bug rate on focused tasks (#1 of 7 tracked models on Cubic.dev Bug Bench) with fast turnaround on low/medium reasoning settings. Ideal for automated CI/CD pipelines, GitHub Actions, unit tests, and high-volume first-pass PR triage.
  - **Limitations:** Trails stronger models in complex multi-file refactoring, legacy codebases, and security-critical reviews (auth, cryptography, race conditions); requires a paid API key (not available for free).

### Recommended Combined Workflow (Free + Low-Cost)

```{list-table} Recommended Free and Low-Cost AI Coding Workflow (as of 2026-12)
---
header-rows: 1
name: recommended-coding-workflow-table
widths: 24 28 48
---
* - Role
  - Tool & Model
  - Best Fit
* - Primary Daily Driver ($0)
  - OpenCode CLI + DeepSeek V4.1 Flash Free
  - Feature implementation, multi-step debugging, code migration, terminal execution, and first-pass reviews with zero data retention
* - Secondary Review / UI Check ($0)
  - OpenCode CLI + GLM 5.3 Flash Free
  - Second-opinion code reviews (cleaner diffs, fewer false positives) and video/screenshot-based frontend QA
* - Heavy Context / Quota Overflow
  - Antigravity CLI (`agy`) + Gemini 4 Hydrogen / Neon / Carbon
  - Tasks exceeding OpenCode's 200K context limit or during peak-hour rate limits
* - Automated CI/CD Pipelines
  - GPT-6 Luna (API)
  - Standalone programmatic PR reviews, GitHub Actions, unit tests, and high-volume triage outside interactive CLI sessions
```

## References

- [Opencode Go plan is really worth it, or just like Google's AGY (antigravity).](https://www.reddit.com/r/opencode/comments/1v1ii2p/opencode_go_plan_is_really_worth_it_or_just_like/)

- [](#ai-agent-code-cli)

- [](#comparison-of-google-gemini-4-models)

- [](#develop-with-google-antigravity)

- [](#ai-routing-services)

[^ft-opencode]: Free tier requires the official OpenCode CLI (`npm install -g opencode-ai`, v2); no credit card or external API key needed, while direct API calls to OpenCode inference endpoints require paid credits.

[^ft-agy]: Individual (Free) tier at \$0/mo with no paid credit overflow; all concurrent `agy` sessions share the same account pool.

[^ft-codex]: Limited access via a ChatGPT Free account (no standalone permanent free API tier); paid Plus (\$20/mo) and Pro plans use rolling 5-hour and weekly windows.

[^ft-claude]: Requires a Claude Pro (\$20/mo) or Max (\$100–\$200/mo) subscription (sharing the 5-hour/weekly pool with Claude.ai) or an `ANTHROPIC_API_KEY` (with Haiku as the lowest-cost option).
