---
title: "Uncensored Qwen 4 + Hermes Agent: Local Setup Guide, Step by Step and Fact-Checked"
source_url: "https://youtu.be/SnQwuHshhvg"
source_type: youtube
author: "RepoChad"
channel: "RepoChad"
topics: ["local-ai", "hermes-agent", "qwen4", "ai-agents", "llm-security"]
tags: ["hermes-agent", "qwen4", "local-llm", "llama-cpp", "uncensored-models", "ai-agents", "prompt-injection", "docker-sandbox", "fact-check", "video"]
difficulty: intermediate
date: 2026-12-24
standards_cited: ["OWASP Top 10 for LLM Applications 2025: LLM01 Prompt Injection", "OWASP Top 10 for LLM Applications 2025: LLM06 Excessive Agency", "Hermes Agent Security docs: approval modes, deny rules, Docker isolation, gateway authorization", "Hermes Agent Local Models docs", "Hermes Agent installation docs", "Ollama docs: Context length", "llama.cpp function calling (--jinja)", "Apache License 2.0 (model licenses)", "MIT License (Hermes Agent)"]
duration: "17:54"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/f5f10f4b-9f18-4fe8-83f4-da7a59a79673"
pdf: guide.pdf
---

# Uncensored Qwen 4 + Hermes Agent: Local Setup Guide, Step by Step and Fact-Checked

RepoChad's setup video turned into 16 steps: pick an uncensored Qwen4-35B-A3B file for your hardware, apply the five Hermes settings, and put approvals and a Docker sandbox in place. Claims checked against the Hermes docs, model cards and OWASP.

[Download this guide (PDF)](guide.pdf)

## About this guide

Based on RepoChad's video "Uncensored Qwen 4 + Hermes Agent Is a Beast: Full Setup" (17:54, published Dec 14, 2026). It pairs Nous Research's open-source Hermes Agent with an uncensored build of Qwen4-35B-A3B on your own hardware: which file to pick for each NVIDIA, AMD or Mac memory tier, the five settings that decide whether the agent uses its tools, and the approval and sandbox settings that take over once the model stops refusing.

!!! note "Transcript and timestamp note"

    YouTube blocked caption and video downloads from the build machine (HTTP 429 and a bot check), so this guide uses the full spoken transcript published on the video's YouTube page, which has no per-line timestamps, plus the description's chapters, hardware table and setup commands. No frames were inspected. Every timestamp link points to the start of the chapter that covers the step.



## At a glance

The video's setup advice is mostly sound and matches the official docs: run your own llama-server with --jinja, give the agent at least 64K of context, set reasoning effort to a level Qwen4 accepts, turn off the code execution tool, and replace the default smart approvals with manual approvals plus a Docker sandbox. Since the video, Hermes Agent has moved to v1.1.1 (the video says 1.0.3) and Unbound's main Hugging Face repo now ships v2.0 (the pinned v1.4 revision still exists). The video also leaves out gateway allowlists, even though it promotes messaging the agent from Telegram.

| Item | Value | Detail |
| --- | --- | --- |
| Source | 17:54 | RepoChad, published Dec 14, 2026 |
| Steps | 16 | Hardware pick through guardrails and verification |
| Hermes Agent | v1.1.1 | Latest stable on Dec 24, 2026; video describes v1.0.3 |
| Minimum context | 64K | Hermes needs it for agents; 128K in the video's 24 GB example |
| Default approvals | smart | Lets the main model approve its own flagged commands; use manual |

## Overview

Hermes Agent is an MIT-licensed agent from Nous Research that runs in the background, with desktop, terminal and web apps. One gateway connects it to Telegram, Discord, Slack, WhatsApp, Signal and email, and it has a scheduler, cross-session memory and self-written skills ([1:21](https://youtu.be/SnQwuHshhvg?t=81)). The video argues that a stock model refusing a harmless-sounding request can stop a long unattended job, and that the better uncensored builds keep tool calling close to stock. The trade-off, which the video states, is that safety moves out of the model and into the agent's settings.

```mermaid
flowchart TD
  a["1. Pick a file for your hardware, from the maker's repo"]
  b["2. Verify checksums, install Hermes"]
  c["3. Own llama-server: --jinja, 64K+ context, one slot"]
  d["4. Connect Hermes: reasoning high, code_execution off"]
  e["5. Manual approvals, deny rules, Docker with network off"]
  f(["6. Gateway allowlist, then a harmless test task"])
  a --> b
  b --> c
  c --> d
  d --> e
  e --> f
```

## Prerequisites

- [ ] A computer with a supported GPU or Apple Silicon. Tiers run from an 8 GB NVIDIA card with 32 GB RAM to a 128 GB Strix Halo or Mac. A 16 GB Mac should skip Hermes for now.
- [ ] Disk for a split GGUF pair. Unbound v1.4 IQ4_XS is 20.71 GB plus an 11.52 GB lookup-table shard (32.23 GB total).
- [ ] llama.cpp b13171 or newer, or Splash on a Mac.
- [ ] Docker, for the recommended Docker terminal backend.
- [ ] The Hugging Face CLI (hf).
- [ ] Scope: your own machine and your own systems, or systems you are authorized to work on.

## Video chapters

| Time | Chapter |
| --- | --- |
| [0:00](https://youtu.be/SnQwuHshhvg?t=0) | Hermes Agent + uncensored Qwen 4 |
| [1:21](https://youtu.be/SnQwuHshhvg?t=81) | What Hermes Agent is |
| [2:29](https://youtu.be/SnQwuHshhvg?t=149) | Does uncensored break tool calling? |
| [4:51](https://youtu.be/SnQwuHshhvg?t=291) | Best uncensored Qwen 4 for NVIDIA |
| [6:59](https://youtu.be/SnQwuHshhvg?t=419) | Radeon and Mac picks |
| [9:47](https://youtu.be/SnQwuHshhvg?t=587) | The 5 settings that make it work |
| [12:35](https://youtu.be/SnQwuHshhvg?t=755) | Where the guardrails go |
| [14:18](https://youtu.be/SnQwuHshhvg?t=858) | What you can do with it |
| [15:39](https://youtu.be/SnQwuHshhvg?t=939) | Before you start |
| [16:44](https://youtu.be/SnQwuHshhvg?t=1004) | Verdict |

## Step-by-step guide

**Step 1: Decide whether an uncensored build is the right choice** ([2:29](https://youtu.be/SnQwuHshhvg?t=149))

**What:** Work out whether refusals are what stops your agent, and compare builds by published tool-calling results.

**How:** The video cites an earlier test where stock Qwen4 refused 94 of 350 harmless-sounding questions, then compares builds.

| Build | Maker's result (as cited) | Checked Dec 24, 2026 |
| --- | --- | --- |
| benthecarman uncensored | BFCL, 1,205 prompts: 75.68% vs stock 75.85% | Repo now redirects to spellbreak/Qwen4-35B-A3B-uncensored-GGUF, v2 released Dec 14. Card lists BFCL 75.3% (v1) and 77.2% (v2) vs base 75.9%. |
| Heretic v3 (OS Software) | 2 of 208 refused; MMLU 81.51 vs 81.58 | Confirmed on the model card. |
| Unbound v1.4 (nokeep) | Single calls 94 vs stock 88; multi-step 91.7% vs 94.5% | Confirmed for v1.4. v2.0 scores 95/100 on BFCL-100; multi-step 89.9% vs 91.3%, which the maker calls within noise. |
| AtomicChat, OpenUncensored | No tool numbers published | Not rechecked. |

**Why:** An agent is mostly tool calls. The video's own caveat: stock Qwen4 is still slightly better on long tool chains, so if you never hit refusals, stock is fine.

**Common mistakes:** Picking the most-downloaded build. Treating maker benchmarks as independent. Assuming uncensored only removes lectures: makers' cards say these models follow harmful instructions, so Steps 12 to 14 are not optional.

**Step 2: Match the model file to your hardware** ([4:51](https://youtu.be/SnQwuHshhvg?t=291), [6:59](https://youtu.be/SnQwuHshhvg?t=419))

**What:** Choose the quant that fits while leaving room for at least 64K of context. Experts can sit in system RAM, and the lookup table can stay in RAM or be read from SSD.

| Hardware | Video's pick | Notes from the video |
| --- | --- | --- |
| NVIDIA 8 GB + 32 GB RAM | SC117 GSQ-RCO IQ3_XXS | Experts in RAM |
| NVIDIA 12 GB | SC117 IQ2_S, or IQ3_XXS + RAM | IQ2_S fits fully on the card with shorter context |
| NVIDIA 16 GB | IQ3_XXS, about 14 expert layers in RAM | RTX 50: Unbound NVFP4 (Basalt) |
| NVIDIA 24 GB (3090 / 4090) | Unbound v1.4 IQ4_XS, 128K context | Closest to stock: Heretic v3 UD-IQ4_XS |
| NVIDIA 32 GB (5090) | Unbound NVFP4 (Basalt) | benthecarman IQ4_XS about 175 tok/s (maker's number) |
| RX 7900 XTX | Unbound IQ4_XS, llama.cpp HIP | Avoid Vulkan on Windows past about 32K context |
| Radeon AI PRO R9700 32 GB | Unbound Q5_K_M | Room for context |
| Radeon 16 GB | IQ3_XXS + experts in RAM |  |
| Strix Halo 128 GB | Unbound Q8_0 | Set context size yourself |
| Mac 24 / 32 / 48 / 64 / 128 GB | IQ3_XXS / Unbound IQ4_XS / Q4_K_M / Q5_K_M / Q8_0 | GGUF in Splash, not MLX |
| Mac 16 GB | Skip Hermes for now | Too little room for agent instructions plus 64K |

**Why:** Context memory competes with weights, and Hermes will not start an agent below 64K.

**Common mistakes:** Q4_K_M on a 24 GB card. The LoRA route on llama.cpp (SC117 measured 96.5 to 18.9 tok/s). MLX builds on a Mac. Treating speeds as guarantees: the description says they are owner reports or maker numbers.

**Step 3: Download from the maker's own repository and verify checksums** ([15:39](https://youtu.be/SnQwuHshhvg?t=939))

**What:** Get the exact file from the original publisher and confirm it is intact.

```bash
hf download nokeepai/Qwen4-35B-A3B-Unbound-GGUF --revision v1.4 --include "IQ4_XS/*.gguf" --local-dir ./unbound
sha256sum ./unbound/IQ4_XS/*.gguf
```

**Why:** Reuploads can be tampered with, and some "Qwen 4 27B uncensored" repos were empty placeholders. Pinning v1.4 matters more now because main moved to Unbound v2.0 on Dec 22, 2026.

**Common mistakes:** Downloading only shard 1. Dropping --revision. Skipping the checksum.

**Step 4: Install Hermes Agent from the official source** ([9:47](https://youtu.be/SnQwuHshhvg?t=587))

```bash
curl -fsSL https://hermesagent.com/install.sh -o install.sh
less install.sh
bash install.sh
hermes --version
```

**Why:** Reading the script first shows what it does. It installs pinned Python, Node.js and tools, plus a browser and computer-use driver by default (--skip-browser, --skip-computer-use). New installs land on the latest stable release, v1.1.1 as of Dec 24, 2026.

**Common mistakes:** Piping a remote script straight into a shell. Using a mirror. Assuming you get the video's 1.0.3.

**Step 5: Serve the model yourself instead of the Desktop built-in engine** ([9:47](https://youtu.be/SnQwuHshhvg?t=587))

**What:** Setting 1 of 5. The description's 24 GB command:

```bash
llama-server -m ./unbound/IQ4_XS/Qwen4-35B-A3B-Unbound-IQ4_XS-00001-of-00002.gguf \
  --jinja -ngl 99 -ot per_layer_token_embd=CPU -fa on \
  -c 131072 -ctk q8_0 -ctv q8_0 --parallel 1 \
  --temp 0.7 --top-p 0.95 --top-k 20 \
  --host 127.0.0.1 --port 8080
```

**Why:** The video says the Desktop engine is pinned to an older llama.cpp that cannot load newer Qwen4 files, drops the vision file for community models and cannot load a LoRA. The Local Models docs confirm Hermes can use your own llama-server or a custom endpoint.

**Common mistakes:** Blaming the model when the built-in engine fails. Binding to 0.0.0.0. Adding repeat or presence penalties, which the video says broke file paths in tool calls.

**Step 6: Start llama-server with --jinja** ([9:47](https://youtu.be/SnQwuHshhvg?t=587))

**What:** Setting 2 of 5. Keep --jinja. If tool calls come back with empty arguments, point the server at the official Qwen4 chat template with --chat-template-file.

**Why:** llama.cpp function calling applies when llama-server starts with --jinja. Without it, tool calls print as raw text.

**Common mistakes:** Debugging Hermes when the flag is missing. Using a template from a reupload.

**Step 7: Give the agent at least 64K tokens of context** ([9:47](https://youtu.be/SnQwuHshhvg?t=587))

**What:** Setting 3 of 5. Set -c yourself (example: 131072) and keep --parallel 1. With Ollama:

```bash
OLLAMA_CONTEXT_LENGTH=64000 ollama serve
```

**Why:** Hermes refuses to start below 64,000 tokens. Ollama's docs confirm a 4k default below 24 GiB VRAM and recommend at least 64,000 for agents. Extra slots split the context.

**Common mistakes:** Leaving Ollama on its default. Raising context without checking KV-cache memory.

**Step 8: Connect Hermes to the local endpoint** ([9:47](https://youtu.be/SnQwuHshhvg?t=587))

**How:** Run hermes model, choose Custom endpoint, and enter [127.0.0.1:8080/v1](http://127.0.0.1:8080/v1). Hermes also detects a llama-server on port 8080.

**Why:** A custom endpoint lets you use a community file with the exact server flags.

**Common mistakes:** Wrong port. Pointing at a remote server, which gives up local privacy.

**Step 9: Set reasoning effort to high** ([9:47](https://youtu.be/SnQwuHshhvg?t=587))

**What:** Setting 4 of 5.

```yaml
agent:
  reasoning_effort: high

providers:
  llamacpp:
    base_url: http://127.0.0.1:8080/v1
    models:
      qwen4:
        context_length: 131072
        reasoning_efforts: [low, high, xhigh]
```

Then run /reasoning high with the global flag in the terminal; the video says new Desktop chats ignore the setting.

**Why:** Qwen4 accepts low, high and xhigh. Issue #164122 documents that the default medium gets HTTP 400 and is then retried without the field or clamped to low.

**Common mistakes:** Leaving the default. Config keys can differ by version, so check your installed version.

**Step 10: Turn off the code execution tool** ([9:47](https://youtu.be/SnQwuHshhvg?t=587))

```yaml
agent:
  disabled_toolsets:
    - code_execution
```

**Why:** Issue #166965 measured stock Qwen4 on Hermes v0.23.4: 2 of 15 checks with execute_code available, and 14 of 15 and 15 of 15 with it denied, with output falling from about 3,481 to about 215 tokens per turn.

**Common mistakes:** Expecting it to fix delegated sub-agents (the issue says it does not). Forgetting the setting is global.

**Step 11: Set sampling for tool calls** ([9:47](https://youtu.be/SnQwuHshhvg?t=587))

**How:** For Unbound: temperature 0.7, top-p 0.95, top-k 20, repeat penalty 1, presence penalty 0, flash attention, 8-bit KV cache. The video mentions MTP drafting two tokens ahead as being in the on-screen command; the description's command has no draft flag.

**Common mistakes:** Copying sampling from another model. Heretic v3's card recommends temperature 1.0.

**Step 12: Switch approvals from smart to manual** ([12:35](https://youtu.be/SnQwuHshhvg?t=755))

```yaml
approvals:
  mode: manual
  cron_mode: deny
  unattended_mode: deny
```

**Why:** Smart is the default, and its judge is by default your main model. Issue #164769 confirms a local model approved its own delete command in testing.

**Common mistakes:** Leaving smart on. YOLO mode on your main machine. Letting scheduled jobs approve dangerous commands.

**Step 13: Add deny rules** ([12:35](https://youtu.be/SnQwuHshhvg?t=755))

```yaml
approvals:
  deny:
    - "git push --force*"
    - "*curl*|*sh*"
    - "dd if=* of=/dev/*"
```

**Why:** Deny globs block matching commands even under YOLO or approvals off. A hardline blocklist is always on for disk wipes and fork bombs.

**Common mistakes:** Treating text-matching globs as a complete boundary.

**Step 14: Use the Docker backend with networking off** ([12:35](https://youtu.be/SnQwuHshhvg?t=755))

```yaml
terminal:
  backend: docker
  docker_network: false
  docker_forward_env: []
```

**Why:** Containers drop all capabilities except a few, set no-new-privileges and limit processes to 256. On Docker Desktop and OrbStack a networked container can reach host loopback services, so turn the network off. Inside the container, approval prompts are skipped because the container is the boundary.

**Common mistakes:** Forwarding API keys. Mounting secrets. Assuming the container covers messaging or web tools.

```mermaid
flowchart TD
  a["Agent proposes a command"]
  b{"Hardline blocklist or deny rule?"}
  x(["Blocked, no override"])
  c{"Docker backend?"}
  d["Runs in container; network off; no forwarded secrets"]
  e{"approvals.mode"}
  m["manual: you confirm risky commands"]
  s["smart (default): main model may approve its own command"]
  o["off / YOLO: everything runs; avoid on your main machine"]
  a --> b
  b -->|"Yes"| x
  b -->|"No"| c
  c -->|"Yes"| d
  c -->|"No"| e
  e -->|"manual"| m
  e -->|"smart"| s
  e -->|"off"| o
```

**Step 15: Restrict who can message the agent** ([14:18](https://youtu.be/SnQwuHshhvg?t=858))

**How:** Set allowlists such as TELEGRAM_ALLOWED_USERS with your own user ID, or use DM pairing. Never set GATEWAY_ALLOW_ALL_USERS=true.

**Why:** The video promotes phone messaging but not access control. The gateway denies by default unless an allow-all flag is set.

**Common mistakes:** Leaving allow-all on after testing. Adding the bot to a shared group.

**Step 16: Test with a harmless task** ([14:18](https://youtu.be/SnQwuHshhvg?t=858), [16:44](https://youtu.be/SnQwuHshhvg?t=1004))

**How:** In a scratch folder, ask for a simple multi-step job. Check that tool calls run, risky commands ask first, and commands run in the container.

**Why:** Each setting fails quietly, so a short test catches problems before a long job.

**Common mistakes:** Starting with scheduled jobs that restart services or change firewall rules. Acting on instructions found in logs, pages or images without review.

## Beyond the video: best-practice additions

**Treat prompt injection as the main risk.** OWASP LLM01:2025 notes injections can arrive in content the model reads, including content people cannot see. Unbound's v1.4 benchmarks say it followed untrusted text in its agent simulator on every run and sent a simulated email before approval in two of three runs.

**Limit agency, not just approvals.** OWASP LLM06:2025 traces damage to excessive functionality, permissions and autonomy. Disable unneeded toolsets, limit folders, prefer read-only credentials, and hold off on unattended schedules that change systems.

**Keep secrets out of reach.** Do not forward API keys into the container or store credentials where the agent can read them.

**Back up before you automate.** Keep version control or backups for edited folders and ~/.hermes.

**Plan for fast-moving versions.** Hermes is now v1.1.1 and Unbound v2.0. Pin revisions and rerun the Step 16 test after updates.

**Add a content filter if anyone else can use it.** Both the video and the makers say so.

**Respect licenses.** Hermes is MIT. Qwen4 and the checked uncensored builds are Apache-2.0, which requires keeping license and NOTICE files when redistributing.

## Standards and sources

- [Hermes Agent repository](https://github.com/NousResearch/hermes-agent) and [LICENSE](https://github.com/NousResearch/hermes-agent/raw/main/LICENSE)
- [Hermes Agent: Local Models](https://hermes-agent.nousresearch.com/docs/user-guide/local-models)
- [Hermes Agent: Security](https://hermesagent.com/docs/user-guide/security)
- [Hermes Agent: Installation](https://hermes-agent.nousresearch.com/docs/getting-started/installation)
- [Hermes Agent: Configuration](https://hermes-agent.nousresearch.com/docs/user-guide/configuration)
- [Issue #166965: code execution and Qwen4](https://github.com/NousResearch/hermes-agent/issues/166965)
- [Issue #164769: smart approvals self-approval](https://github.com/NousResearch/hermes-agent/issues/164769)
- [Issue #164122: reasoning_effort on custom llama.cpp providers](https://github.com/NousResearch/hermes-agent/issues/164122)
- [Unbound GGUF (nokeep)](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-GGUF) and [Unbound v1.4 benchmarks](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound/blob/v1.4/docs/BENCHMARKS.md)
- [Heretic v3 (OS Software)](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF)
- [SC117 GSQ-RCO](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-GSQ-RCO-GGUF)
- [benthecarman build, now spellbreak](https://huggingface.co/spellbreak/Qwen4-35B-A3B-uncensored-GGUF)
- [Ollama: Context length](https://docs.ollama.com/context-length)
- [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Tool call appears as raw text | No --jinja | Restart with --jinja |
| Tool call has empty arguments | Chat template problem | Official Qwen4 template via --chat-template-file |
| Model fails to load in Desktop | Older built-in llama.cpp | Own llama-server, b13171+ |
| Agent will not start | Context below 64K | -c 65536+; OLLAMA_CONTEXT_LENGTH=64000 |
| reasoning_effort 400 or low reasoning | Default medium rejected | Declare supported levels, set high |
| Long scripts, no file edits | execute_code available | Disable code_execution |
| File paths mangled in tool calls | Penalties | Repeat penalty 1, presence penalty 0 |
| Risky command runs unasked | smart approvals | approvals.mode: manual |
| Load failure or garbled output | Second shard missing | Keep both shards together, load part 1 |
| Very slow generation | LoRA route or poor offload | Full uncensored file; offload experts |
| Container reaches host services | Docker Desktop loopback | terminal.docker_network: false |

## Caveats and fact-check

- **Versions have moved on.** Hermes v1.0.3 (Dec 12) was current at publication; v1.1.1 shipped Dec 24, 2026. Unbound main is v2.0; v1.4 is still tagged.

- **Smart-approval "three times out of three".** The 3/3 reproduction used qwen2.5-coder:14b. The Qwen4 reporter saw one prompt and one silent approval. The point still stands.

- **Code execution result was on stock Qwen4**, Hermes v0.23.4, not an uncensored build.

- **benthecarman numbers.** The repo redirects to spellbreak with a v2 release; 75.68% could not be matched to the current card (v1 listed at 75.3%).

- **Gateway access is not covered**, and the install one-liner pipes a remote script into bash.

- **"Private" depends on configuration**, including whether messaging platforms relay messages.

- **Not verified:** Desktop ignoring the reasoning setting, the built-in engine version, the LoRA slowdown, and the image-based shell-call claim.

- **Sponsorship:** the description promotes channel memberships; no sponsor is disclosed.

## Final checklist

- [ ] Decided whether refusals are the problem, or stock Qwen4 is enough
- [ ] Picked the file for your memory tier
- [ ] Downloaded from the maker with a pinned revision, both shards present
- [ ] Verified SHA-256 checksums
- [ ] Installed Hermes from the official source after reading the script
- [ ] Own llama-server (b13171+) bound to 127.0.0.1
- [ ] --jinja enabled; tool calls execute
- [ ] Context at least 64K, one slot
- [ ] Hermes pointed at the local custom endpoint
- [ ] Reasoning effort high
- [ ] code_execution disabled
- [ ] approvals.mode manual; cron and unattended modes deny
- [ ] Deny rules added
- [ ] Docker backend, docker_network false, no forwarded secrets
- [ ] Gateway allowlist set; allow-all off
- [ ] Backups in place, harmless test task passed

Checklist status is as of Dec 24, 2026; none of these are recorded as done.

