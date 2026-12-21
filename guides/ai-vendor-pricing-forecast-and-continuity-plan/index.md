---
title: "AI Vendor Pricing Forecast and Continuity Plan: OpenAI, Anthropic and SpaceXAI (December 2026)"
source_url: "https://developers.openai.com/api/docs/pricing"
source_type: other
author: "ContractorKeith"
channel: "Generals of Chaos"
topics: ["ai-pricing", "vendor-lock-in", "ai-coding-agents", "developer-tooling"]
tags: ["openai", "anthropic", "xai", "grok", "claude-code", "codex", "pricing", "prompt-caching", "vendor-lock-in", "litellm", "self-hosting", "evals"]
difficulty: advanced
date: 2026-12-21
standards_cited: ["OpenAI API pricing", "Claude API pricing and model reference", "Claude adaptive thinking and fast mode docs", "Grok API pricing", "The X Subscription: plans and usage", "Claude Help Center: Agent SDK with your Claude plan", "Claude Code settings reference"]
duration: "8 pages"
pdf: guide.pdf
---

# AI Vendor Pricing Forecast and Continuity Plan: OpenAI, Anthropic and SpaceXAI (December 2026)

**PDF:** [Download this guide (PDF)](guide.pdf)

This is an original Generals of Chaos (GoC) analysis, not a guide built from a video or post. Part 1 forecasts how OpenAI, Anthropic and SpaceXAI (xAI) will change pricing and features over the next 6 to 24 months. Part 2 is the plan GoC is following so that a price or feature change at one vendor is a configuration change and not an outage.

Prices are per 1M tokens, input / output, standard tier, read from each vendor's own pages on December 21, 2026. Every claim we could not confirm on a vendor page is listed under [What we did not verify](#what-we-did-not-verify).

!!! note "Confidence tags"
    Predictions carry one of three tags. `[High Confidence]` means the mechanism already exists and only the rollout is in question. `[Medium Confidence]` means the incentive is clear but nothing is announced. `[Speculative / Watchlist]` means a pattern at one vendor that could spread.

## Bottom line

1. **Most of the lockdown has already happened.** Raw reasoning is not returned by Anthropic on any model, async discounts are being re-cut at OpenAI, and SpaceXAI sells its speed tier only inside its own coding product. The useful work is to stop depending on gated things and to make switching cheap.
2. **List token prices are falling, not rising.** Front-loading API generation to beat a price rise loses money.
3. **What is shrinking is allowance per subscription dollar.** A team that runs most of its agents through subscription-authenticated command-line tools is exposed there, not on the API rate card.
4. **The first loss is usually local.** Claude Code deletes transcripts after 30 days by default. On the workstation we audited, the setting was unset and the oldest transcript was 30 days old.

## Part 1: Monetization forecast (6 to 24 months)

### Verified list prices

| Tier | OpenAI | Anthropic | SpaceXAI |
| --- | --- | --- | --- |
| **Flagship** | `gpt-6.3-astra` $8 / $40 | Fable 5.2 $8 / $40 | `grok-4.7` $2 / $6 |
| **Mid** | `gpt-6.2-sol` $2 / $10; `gpt-6.1-terra` $1 / $5 | Opus 5.5 $4 / $20; Sonnet 5.5 $2 / $10 | none listed |
| **Small** | `gpt-6-luna` $0.10 / $0.50 | Haiku 5.5 $0.10 / $0.50 | none listed |
| **Cached input** | 5% of input (10% on Luna) | $0.20 on Fable 5.2 and Opus 5.5; $0.10 on Sonnet 5.5 | 25% of input |
| **Long context** | Above 272K input tokens the whole request bills at long rates (Astra $16 / $60) | 1M at list price; Haiku 5.5 bills $0.50 / $2.50 beyond 100K | At 200K prompt tokens the whole request bills $4 / $12 |
| **Speed tier** | Fast at 2x; Ultrafast at 6x from 2027-03-01 on GPT-6.2 Astra and Sol | Fast at 2x on Opus 5.5 ($8 / $40) and Fable 5.2 ($16 / $80) | Fast at 2x, 1.5x on long context, in Grok Build only |
| **Async discount** | Batch at about half; background requests 30% off (2-hour window) or 40% off (8-hour window) | Batch at 50% | none listed |

Two things stand out. The flagships and the small models now carry identical prices at OpenAI and Anthropic, which is what a commodity looks like. And every vendor charges 2x for speed.

### Where the margin is moving

| Layer | Direction | Evidence |
| --- | --- | --- |
| Base tokens | Deflating each generation | Opus 5.5 at $4 / $20 replaced Opus 5 at $5 / $25; Fable 5.2 at $8 / $40 replaced 5.1 at $10 / $50 |
| Thinking tokens | Billed as output, hidden, increasingly mandatory | Opus 5.5, Sonnet 5.5 and Fable reject a request to disable thinking; the default display returns empty text |
| Speed | A separate tier at 2x to 6x | See the table above |
| Hosted loops and tools | Fees per call and per session on top of tokens | xAI bills $5 per 1,000 web search or code execution calls; Anthropic's hosted agents bill session runtime |
| Cache | A 75 to 97% discount that only applies if you stay put | Anthropic caches are scoped to one model; switching model or speed forfeits them |
| Subscriptions | Pools, variable draw rates, harness restrictions | Detailed per vendor below |

The cache is the least noticed lock-in. A long agent session reads most of its input from cache. Move it to another model mid-thread and that input bills at full price.

### OpenAI

**What is true today**

- **Latency is a product ladder.** Ultrafast, Fast, Standard, background at 2 or 8 hours, then Batch.
- **Flex is missing from the newest models.** The pricing page says GPT-6.3 Astra, GPT-6.2 Astra and GPT-6.2 Sol do not support Flex processing.
- **Self-serve fine-tuning is closed to new jobs** since December 15, 2026.
- **Vertical configurations exist.** The pricing page lists GPT-6.3 Astra for Law and healthcare configurations with promotional pricing.

**Predictions**

- **Flex does not return on new flagships.** Background at 30 to 40% off becomes the cheap lane for work that needs an answer the same day, and Batch stays for bulk. `[High Confidence]`
- **Speed becomes the main margin lever.** A 6x tier has a published start date. `[High Confidence]`
- **Customization moves to enterprise contracts and vertical configurations.** Closing self-serve fine-tuning is the first step. `[High Confidence]`
- **Codex allowance on ChatGPT plans becomes metered credits.** `[Medium Confidence]`
- **Tolerance for third-party harnesses on Codex plans ends once share is won.** Press reports say OpenAI allows them today while Anthropic restricts them. `[Medium Confidence]`

### Anthropic

**What is true today**

- **Raw chain of thought is never returned on any model.** The default display is `omitted`; you must ask for `summarized` to get a summary.
- **Distillation defense is live.** Thinking blocks work only with the model, conversation and account that produced them, and refusal categories include `reasoning_extraction` and `frontier_llm`.
- **Harness freedom is narrowing.** Forcing a specific tool call returns an error on current models, and a history-editing check requires harnesses to append to a conversation and never rewrite it. That raises the cost of custom compaction and of switching models mid-thread.
- **Flagship access has conditions.** Fable requires 30-day data retention, and Mythos requires a verified organization.
- **Headless subscription use is unresolved.** Anthropic's help page says a planned change to Agent SDK usage was paused on June 15, 2026, and that the Agent SDK and `claude -p` still draw from subscription limits. An October 7 update adds monthly API credits for Max, Ultra and Team plans when run with an API key.

**Predictions**

- **Headless usage gets metered separately from interactive limits.** The change was announced once and the API credit path now exists. `[Medium Confidence]`
- **Hosted agents become the favored surface,** with memory stores, credential vaults and scheduled runs as the state you cannot move. `[High Confidence]`
- **Classifier refusals keep broadening.** Treat a refusal as an outage class that needs a fallback route. `[High Confidence]`
- **Weekly subscription limits tighten by draw rate, not by price.** `[Medium Confidence]`
- **A long-context surcharge returns on flagships,** matching OpenAI at 272K and xAI at 200K. `[Speculative / Watchlist]`

### SpaceXAI

**What is true today**

- **One weekly pool per seat** covers eligible Grok and Grok Build usage. The usage page says rates vary by product, so different activities draw different amounts.
- **Third-party models sit outside the pool.** They draw from prepaid credit from the first request and are not offered on the Plus plan.
- **Team seats do not share pools.** They share only the prepaid balance.
- **Fast is not on the public API.** It is sold only inside Grok Build and billed through the plan.
- **Server-side tools bill per call:** $5 per 1,000 web search or code execution calls and $2.50 per 1,000 file search calls, on top of tokens.

**Predictions**

- **Pool draw rates get repriced without a headline price change.** Variable rates exist for this. `[High Confidence]`
- **Fast stays exclusive to the bundle.** Speed is the reason to be in the product. `[High Confidence]`
- **Third-party models lose parity inside Grok Build,** through a markup or missing features. `[Medium Confidence]`
- **API tokens stay cheap as a loss leader for the bundle.** `[Medium Confidence]`

### Cross-vendor matrix

| | OpenAI | Anthropic | SpaceXAI |
| --- | --- | --- | --- |
| **Primary monetization lever** | Latency tiers and vertical configurations | Hidden thinking tokens, headless metering, hosted agent runtime | Weekly pool with variable draw rates |
| **Highest-risk feature for gating** | Third-party harnesses on Codex plans; cheap same-day async | Agent SDK and `claude -p` on subscription limits | Third-party models and Fast inside Grok Build |
| **Lock-in mechanism** | Server-side conversation state; customization by contract | Thinking tied to model and account; model-scoped cache; hosted agent state | One login for coding, chat and X; speed only in the bundle |
| **Impact on GoC** | **Medium**: Codex is a main worker seat | **High**: the orchestrator and most workers run on Claude, headless | **Low**: Grok is a research seat only |

## Part 2: Extraction and continuity plan

### What a workstation audit showed

We audited one Linux workstation. Do the same on every machine that runs agents.

| Store | Size | Oldest entry | Finding |
| --- | --- | --- | --- |
| Claude Code transcripts in `~/.claude/projects` | 1.1 GB, 382 files | 30 days | Deleted at the 30-day default; `cleanupPeriodDays` was unset |
| Codex sessions in `~/.codex/sessions` | 886 MB | 3.5 months | No backup |
| Grok state in `~/.grok` | 578 MB | not checked | No backup |
| Orchestrator thread state | 13 GB | not checked | No backup |

Instructions already lived in one `AGENTS.md` per repository, skills in a dotfiles repository, and session logs in a shared worklog repository. No gateway was installed. `llama-server` and `opencode` were installed, and a second machine served a local model.

### Step 1: Stop losing traces

1. **Raise transcript retention.** Set `cleanupPeriodDays` in the shared Claude Code settings, for example `3650`, and install it on every machine.
2. **Snapshot the raw stores nightly** to a backup disk you control.
3. **Keep raw transcripts out of Git.** They are large, change constantly and contain secrets.
4. **Put the distilled layer in Git.** Write one JSONL line per decision: repository, date, decision, rejected alternatives, evidence.

!!! warning "You cannot archive raw reasoning"
    What you can keep is the session log: prompts, tool calls, outputs, and thinking summaries where you asked for them. Plan around that.

### Step 2: Make reasoning an output

1. **Require every worker brief to return "decisions and rejected alternatives".** Output text is the one thing no vendor can hide.
2. **Have the ship step write an architecture decision record.** Backfill records for your main repositories from the archived transcripts while they exist.
3. **Do not train on vendor output or prompt models to reveal their reasoning.** Vendor terms restrict training competing models on outputs, and Anthropic refuses requests it classifies as reasoning extraction. Your accounts are a single point of failure. Use traces for retrieval, worked examples and evaluations.

### Step 3: Front-load only what expires

1. **Spend unused weekly subscription pool, never API money.** Pools expire; list prices fall.
2. **Generate durable assets that do not depend on a model:** test suites, acceptance scripts for repositories that lack them, and evaluation tasks. Speculative scaffolds rot.
3. **Use Batch for the transcript distillation pass.** About 2.5 GB of logs is on the order of 600M tokens before filtering. At a small model's batch rate of $0.05 per 1M input tokens, that is roughly $30.

### Step 4: Strip vendor lock-in from configuration

1. **Move model names into one seat-map file.** Ours sat in prose in three per-tool overlays, and one still named retired models.
2. **Generate each tool's MCP configuration from one canonical file.**
3. **Commit agent memory files to a private repository.** They often live only under a tool's home directory.
4. **Run the account exports.**

| Target | Action |
| --- | --- |
| claude.ai chats, Projects and artifacts | Account data export; copy Project instructions into your dotfiles |
| ChatGPT chats and custom GPTs | Data export; copy GPT instructions and files by hand |
| Grok and X account | Request the data download |
| API consoles | Pull usage and cost reports monthly |
| Fine-tuning and evaluation datasets | Download every training and evaluation file now |

### Step 5: Build the fallback lane

1. **Know what a gateway does not cover.** It routes API-key traffic only. Subscription tools bypass it, so it is the fallback lane, not the main lane.
2. **Take subscription telemetry from the local session logs,** which record token usage per message.
3. **Run LiteLLM in a container** for one endpoint, per-machine keys, fallbacks and spend logs. Add OpenRouter as a second route to hosted open-weights models.
4. **Use the native Anthropic endpoint for Claude agent work.** Translating to an OpenAI-compatible format drops thinking replay and cache control.
5. **Fall back at task boundaries, never mid-thread.** Another model cannot read the thread's thinking blocks, and the cache is forfeited.
6. **Keep an open-source harness as a tested seat.** We use `opencode` on API keys and open-weights models.
7. **Treat local models as a floor.** They cover bounded tasks, not orchestration.

### Step 6: Measure before you switch

1. **Build an evaluation set from your own merged pull requests.** Use 20 to 30 tasks. Each is an issue plus a base commit, with the repository's acceptance script as the grader.
2. **Record pass rate, wall time, tokens and dollars per seat.**
3. **Rerun it on every model release and every pricing change.**
4. **Apply a break-even rule monthly.** Keep a subscription only while the month's usage priced at API rates exceeds the plan price.

### 30-day roadmap

| Week | Action | Why now |
| --- | --- | --- |
| **1** | Set `cleanupPeriodDays` on every machine | You lose a day of history daily |
| **1** | Nightly snapshot of the local stores | No copy exists |
| **1** | Run the account exports; commit memory files | Free, and irreversible if skipped |
| **1** | Write the usage parser and get a baseline spend per vendor and seat | Every later decision needs it |
| **2** | Add a decision record to the ship step; backfill from archived transcripts | Turns hidden reasoning into text you own |
| **2** | Cut the evaluation set from merged pull requests | Prerequisite for weeks 3 and 4 |
| **2** | Spend idle weekly pool on tests and acceptance scripts | Pools expire |
| **2** | Batch-distill the transcript archive into decision JSONL | Cheap at small-model batch rates |
| **3** | Single seat-map file; generated MCP configurations | Removes per-vendor edits |
| **3** | Deploy LiteLLM with keys for all three vendors plus OpenRouter | The fallback lane exists before it is needed |
| **3** | Run the evaluation set across current seats | Baseline for switching |
| **4** | Run the evaluation set on `opencode` with local and open-weights models | Shows which task classes survive offline |
| **4** | Unplug each vendor for a day and record what broke | Finds hidden dependencies |
| **4** | Write routing triggers, such as "headless metering enforced: move workers to API keys or another vendor" | Turns a price shock into a configuration change |

### Decisions to make first

- **API budgets.** The fallback lane needs funded keys at all three vendors.
- **Plan changes.** Hold them until the week 1 baseline exists.
- **The gateway.** It is a new always-on service that someone has to own.

## What we did not verify

- **OpenAI and xAI reasoning visibility.** We confirmed Anthropic's behavior in its API reference. We did not re-read OpenAI's or xAI's reasoning documentation for this report.
- **Third-party harness restrictions on Claude subscriptions.** Press reports describe blocks from April 4, 2026, later extended to more harnesses. Anthropic's help page says third-party app usage still draws from subscription limits. We could not reconcile the two.
- **Codex credits and weekly limit changes.** These come from press and community reports.
- **Batch completion windows at OpenAI.** The pricing page shows Batch at about half of Standard but does not state the window.
- **Other machines.** The audit covered one workstation.

## Sources

Vendor pages, read December 21, 2026:

- [OpenAI API pricing](https://developers.openai.com/api/docs/pricing)
- [Claude API pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Claude models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Claude adaptive thinking](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking)
- [Claude fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode)
- [Grok API pricing](https://docs.grok.com/docs/pricing)
- [The X Subscription: plans and usage](https://docs.grok.com/x-subscription/usage-limits)
- [Claude Help Center: use the Claude Agent SDK with your Claude plan](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)
- [Claude Code settings reference](https://code.claude.com/docs/en/settings-reference). The 30-day default was read from the Claude Code 2.1.352 client.

Press and community reports:

- [The Register: Anthropic on third-party harnesses and Claude subscriptions](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access)
- [VentureBeat: Claude subscriptions and OpenClaw](https://venturebeat.com/technology/anthropic-cuts-off-the-ability-to-use-claude-subscriptions-with-openclaw-and)
- [The New Stack: Claude harness restrictions](https://thenewstack.io/anthropic-claude-harness-restrictions/)
- [Axios: Anthropic tightens Claude limits and OpenAI courts defectors](https://axios.com/2026/05/14/anthropic-claude-price-openai-tokens)
- [OpenAI community: Sol price reduction, Codex credits](https://community.openai.com/t/20-price-reduction-for-gpt-5-6-sol-api-codex-credits-and-chatgpt-work/1391726/3)
- [xAI: The X Subscription announcement](https://x.ai/news/x-subscription)
