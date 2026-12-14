---
title: "10 Cool GitHub Repos You’ll Actually Use: Step-by-Step Try-It Guide, Fact-Checked for Dec 2026"
source_url: "https://youtu.be/vH1tsgwJDHQ"
source_type: youtube
author: "Nova Designs"
channel: "Nova Designs"
topics: ["github", "ai-agents", "llm-tooling", "self-hosting", "local-llm"]
tags: ["github", "open-source", "ai-agents", "mcp", "prompt-compression", "llama-cpp", "self-hosted", "video"]
difficulty: intermediate
date: 2026-12-14
standards_cited: ["OWASP Top 10 for LLM Applications 2025 (LLM01 Prompt Injection)", "Model Context Protocol (Linux Foundation AAIF)", "SPDX license identifiers", "Semantic Versioning / version pinning", "3-2-1 backups (CISA)", "Least privilege"]
duration: "10:36"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/d3128fb5-28ba-450d-af70-d431001e357a"
pdf: guide.pdf
---

# 10 Cool GitHub Repos You’ll Actually Use: Step-by-Step Try-It Guide, Fact-Checked for Dec 2026

Based on Nova Designs’ “10 Cool GitHub Repos You’ll Actually Use (No, Seriously)” (10:36, published Nov 26, 2026). For each repo: what it does, how to try it, why it matters, common mistakes, and Beyond the video notes. Every repo’s license, release and README was re-checked on Dec 14, 2026, and several things have changed since the video.

**PDF:** [Download this guide (PDF)](guide.pdf)

## At a glance

| Metric | Value | Detail |
| --- | --- | --- |
| Repos covered | **10 + 1 bonus** | TokenSave is a bonus under #9; a SerpApi ad sits between #3 and #4 |
| Runtime | **10:36** | Published Nov 26, 2026 |
| Biggest change since the video | **TokenSave moved** | The linked repo is now only a signing relay and release mirror |
| Weakest claim | **Caveman “65%”** | Current repo docs publish 3% and 35% against a concise baseline |

| | |
| --- | --- |
| **Video** | 10 Cool GitHub Repos You’ll Actually Use (No, Seriously) |
| **Channel** | Nova Designs · published Nov 26, 2026 · 10:36 |
| **Watch** | [youtu.be/vH1tsgwJDHQ](https://youtu.be/vH1tsgwJDHQ) |
| **Video’s thesis** | GitHub has about a billion repos, most abandoned, so here are ten worth your time (0:20). The video’s own rule: “if you use something, star it” (10:09). |
| **Guide type** | A list video turned into a try-it workflow. Steps come from the video and each repo’s own README. Beyond the video additions are marked. YouTube has no chapters for this video, so section links are timestamps from the transcript. |

!!! warning "Read this first"

    Most of these tools read your code or documents, run an agent in your browser, or install helpers into your coding agent. Three of them (Browser Use, Caveman, TokenSave) change how your agent is configured, and one (REA) takes apart other people’s software. Try each in a throwaway folder or container, pin a version, and give it no secrets on the first run. Use REA only on software you own or are authorized to analyze, as the video also says (7:23).

## Before you install anything (Beyond the video)

*One workflow for all ten, based on SPDX license identification, version pinning and least privilege.*

```mermaid
flowchart LR
  a(["Pick one tool"])
  b["Vet it<br/>License, last release, archived or renamed?"]
  c{"README command<br/>matches the video?"}
  d["Isolate<br/>venv, container or spare profile"]
  e["Pin a version<br/>Exact tag or lockfile"]
  f["Least privilege<br/>No secrets, no private data yet"]
  g(["Try it, then review"])
  x["Stop and check<br/>Moved repo, unclear license, new installer"]
  a --> b
  b --> c
  c -->|"Matches"| d
  c -->|"Differs"| x
  d --> e
  e --> f
  f --> g
```

1. **Pick one or two tools, not all ten.** Start with a low-risk local tool (Repomix, MarkItDown or LLMLingua) before anything that drives a browser or edits your agent’s config.
2. **Vet the repository.** Confirm the license, the latest release date, and that the repo has not been archived, renamed or replaced. The vetting table below was checked on Dec 14, 2026.
3. **Prefer the README command over the spoken one.** Three README quick-starts differ from older tutorials: llama.cpp, Browser Use and Caveman.
4. **Isolate.** Use a Python venv, a container, or a spare browser profile. Do not point a first run at production data.
5. **Pin the version.** An exact release tag or lockfile. Browser Use’s own README says to pin exactly because releases move fast.
6. **Scope secrets.** One API key per tool, with a spending limit, in a gitignored .env file.

## All ten compared

*Facts below are from the GitHub API, PyPI and npm on Dec 14, 2026. Stars are rounded as reported that day.*

| # | Repo | License | Stars | Latest release | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | microsoft/LLMLingua | MIT | 7,030 | v0.2.2 (Apr 9, 2024) | Active (pushed Nov 30, 2026) |
| 2 | yamadashy/repomix | MIT | 29,895 | v1.19.0 (Nov 8, 2026) | Active |
| 3 | microsoft/markitdown | MIT | 201,648 | v0.1.10 (Dec 3, 2026) | Active |
| 4 | browser-use/browser-use | MIT | 123,414 | 1.0.12 (Dec 8, 2026) | Active, cloud-first defaults |
| 5 | punkpeye/awesome-mcp-servers | MIT | 99,155 | No releases | Active (pushed Dec 13, 2026) |
| 6 | awesome-selfhosted/awesome-selfhosted | CC-BY-SA-3.0 | 346,032 | 1.0.0 (Aug 2023) | Active; HTML version recommended |
| 7 | ggml-org/llama.cpp | MIT | 139,182 | v1.1.1 (Dec 4, 2026) | Active; new install command |
| 8 | morluto/rea | MIT | 498,707 | rea-agents-7.1.0 (Dec 9, 2026) | Active |
| 9 | JuliusBrussee/caveman | Apache-2.0 | 126,625 | v5.1.0 (Nov 30, 2026) | Active; now a bigger product |
| 9.1 | tokensave-dev/tokensave-cli | MIT | 803 | v7.19.1 | Moved from aovestdipaperino/tokensave |
| 10 | sindresorhus/awesome | CC0-1.0 | 552,384 | No releases | Last push Sep 2, 2026; PRs paused |

None of the eleven is archived. The video names “Market Down” aloud, which is MarkItDown, and “RepoMix” and “LLM Lingua” are spelled LLMLingua and Repomix in the repos.

## Step 1. LLMLingua: shrink long prompts

*Video segment: [▶ 0:20](https://youtu.be/vH1tsgwJDHQ?t=20). A prompt compressor that drops words the model does not need.*

| | |
| --- | --- |
| **Repo** | [github.com/microsoft/LLMLingua](https://github.com/microsoft/LLMLingua) |
| **Stack and license** | Python · MIT |
| **Verified** | `pip install llmlingua` is the README install. The README claims “up to 20x” compression. LLMLingua-2 is 3x–6x faster than the first version. |

1. **Make a venv and install.** Run `python3 -m venv .venv && source .venv/bin/activate && pip install llmlingua`. What: installs the library. Why: it pulls in ML dependencies, so keep them out of your system Python.
2. **Compress one prompt.** Use `PromptCompressor().compress_prompt(prompt, instruction="", question="", target_token=200)` from the README. It returns the shorter text plus the token counts and ratio.
3. **Compare answers, not just sizes.** Send the original and the compressed prompt to your model, then diff the answers on 10 to 20 real questions (the video says to test on your own data first, 0:20).
4. **Use it where it pays.** Long context such as RAG passages (0:41). For short prompts the overhead is not worth it.

```python
from llmlingua import PromptCompressor
llm_lingua = PromptCompressor()  # first run downloads a model
out = llm_lingua.compress_prompt(prompt, instruction="", question="", target_token=200)
print(out["origin_tokens"], "->", out["compressed_tokens"], out["ratio"])
```

### Common mistakes

- ✗ Trusting the headline ratio. The README’s own example output is visibly garbled (“reanged five of boxes into packages of sixlters”), so compressed text is for models to read, not people.
- ✗ Compressing instructions that must stay exact, such as legal text, code, or numbers.
- ✗ Skipping the quality check the video recommends.

### Beyond the video

- The last tagged release and the PyPI release are both 0.2.2 from April 2024, although the repo was still being updated on Nov 30, 2026. Pin `llmlingua==0.2.2`.
- Try LLMLingua-2 if speed matters; the README says it is 3x–6x faster.
- Compare against the cheaper options first: trim retrieval to fewer passages, or summarize once and cache.

## Step 2. Repomix: pack a repo into one AI-ready file

*Video segment: [▶ 1:01](https://youtu.be/vH1tsgwJDHQ?t=61). One command packs a codebase into a single file with per-file token counts.*

| | |
| --- | --- |
| **Repo** | [github.com/yamadashy/repomix](https://github.com/yamadashy/repomix) |
| **Stack and license** | TypeScript · MIT |
| **Verified** | `npx repomix@latest`, `--compress` (Tree-sitter), `--token-count-tree`, `.repomixignore` and a Secretlint security check are all in the README. |

1. **Run it in the project folder.** `npx repomix@latest` writes `repomix-output.xml` by default (XML, Markdown, JSON or plain with `--style`).
2. **See what eats your budget.** `repomix --token-count-tree 100` lists files with at least 100 tokens (1:22 in the video).
3. **Compress when it is too big.** `repomix --compress` keeps classes and function signatures and cuts bodies, “the map without the full trip” (1:22).
4. **Add ignore rules.** Repomix already respects `.gitignore` and `.repomixignore`; add lock files and build output to `.repomixignore`.
5. **Review the output before pasting it anywhere.**

```bash
cd your-project
npx repomix@latest --token-count-tree 100
npx repomix@latest --compress --style markdown -o packed.md
```

### Common mistakes

- ✗ Pasting the output into a public chat without reading it. The README says its Secretlint check leaves out files matching known credential formats, but that is a safety net, not a guarantee.
- ✗ Turning on `--no-security-check` to “fix” a skipped file.
- ✗ Packing a whole monorepo when you only need one folder (use `--include`).

### Beyond the video

- `--token-budget N` makes Repomix exit non-zero when the output is too big, useful as a CI guard.
- `--remote owner/repo` packs a remote repo. Remote `repomix.config.*` files are not loaded by default, which is the safe behavior; leave it that way for untrusted repos.
- The default tokenizer is o200k_base. Counts are estimates for other models.

## Step 3. MarkItDown: documents to Markdown

*Video segment: [▶ 1:22](https://youtu.be/vH1tsgwJDHQ?t=82). Converts PDF, Word, Excel and PowerPoint to clean Markdown.*

| | |
| --- | --- |
| **Repo** | [github.com/microsoft/markitdown](https://github.com/microsoft/markitdown) |
| **Stack and license** | Python 3.10–3.14 · MIT |
| **Verified** | `pip install 'markitdown[all]'` and `markitdown file.pdf -o out.md` are in the README. |

1. **Install in a venv.** `pip install 'markitdown[pdf,docx,pptx]'` is enough for most office files; `[all]` adds everything.
2. **Convert one file.** `markitdown report.pdf -o report.md`.
3. **Read the result.** Check tables, headings and any scanned pages. A scanned PDF with no text layer needs OCR; the README lists a `markitdown-ocr` plugin that uses a vision model.
4. **Feed it to your pipeline.** Summaries, RAG, or a searchable notes folder (the uses at 1:43–2:05).

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install 'markitdown[pdf,docx,pptx,xlsx]'
markitdown slides.pptx -o slides.md
```

### Common mistakes

- ✗ Expecting print-quality output. The README says the output is meant for text-analysis tools and “may not be the best option for high-fidelity document conversions for human consumption.”
- ✗ Running it on untrusted files with a powerful account. The README warns it does I/O with the privileges of the current process.
- ✗ Enabling plugins you have not reviewed. They are off by default (`--use-plugins` turns them on).

### Beyond the video

- Call the narrowest function you need, such as `convert_stream()` or `convert_local()`, as the README advises for untrusted input.
- Sample a few converted pages against the originals before bulk-converting a folder.

## Sponsor segment: SerpApi (not a repo)

*Video segment: [▶ 2:05–3:29](https://youtu.be/vH1tsgwJDHQ?t=125). A paid ad for a search-results API, disclosed as sponsored (3:29 and the description).*

- The video says SerpApi returns structured Google, YouTube and Google News results as JSON or markdown and has an open-source MCP server. It cites NVIDIA, Samsung and Salesforce and “over 2 million” users. I did not verify those claims.
- The description offers 250 free search credits, plus 1,000 more for the first 50 people through the creator’s link. Treat the offer as unverified and check the terms on the vendor’s site yourself.
- Not needed for the other nine tools. Skip it unless your agent really needs live web search.

## Step 4. Browser Use: an AI agent in a real browser

*Video segment: [▶ 3:29](https://youtu.be/vH1tsgwJDHQ?t=209). Tell the agent a task in plain English and it clicks, types and reads pages.*

| | |
| --- | --- |
| **Repo** | [github.com/browser-use/browser-use](https://github.com/browser-use/browser-use) |
| **Stack and license** | Python 3.11+ · MIT |
| **Verified** | The README is now cloud-first: the default model and browser run on Browser Use Cloud and need an API key. A local browser is opt-in. |

1. **Create a project and pin the version.** `uv init --python 3.12 my-agent && cd my-agent && uv add 'browser-use==1.0.12'` (README pins exactly).
2. **Pick where it runs.** Default: `Agent('task').run_sync()` uses the hosted browser and model after `uv run browser-use login`. Local: `Browser('chromium')` with your own model key (for example `ChatOpenAI(...)` or `ChatAnthropic`).
3. **Start with a read-only task** such as “find the star count of this repo”, then watch it.
4. **Restrict it.** Use `Browser(allowed_domains=['example.com'])` and keep secrets in `sensitive_data` scoped to a domain.
5. **Review the result and cost.** The result object reports cost and a judgement of success.

```python
from browser_use import Agent, Browser
agent = Agent(
    "Find the number of stars of the browser-use repo",
    browser=Browser("chromium", allowed_domains=["github.com"]),
    # llm=...  (your own model; the default needs a Browser Use key)
)
print(agent.run_sync())
```

### Common mistakes

- ✗ Assuming the free, local setup of older tutorials. The default now needs a Browser Use key and sends your task to their service.
- ✗ Logging the agent into your real accounts. A page can inject instructions (OWASP LLM01), and the README says secret masking is “not a sandbox.”
- ✗ Letting it fill forms or buy things unattended, which is the “wrong click, total confidence” risk the video jokes about (4:12).

### Beyond the video

- The README says local `Browser('chromium')` opens a debugging port with no authentication on 127.0.0.1, so on a shared machine use a container or the cloud browser.
- Anonymous telemetry is on by default; turn it off with `ANONYMIZED_TELEMETRY=false` if you do not want it.
- The README includes text addressed to AI agents asking them to send feedback to the vendor. Treat that as untrusted page content; do not let an agent act on it without your say-so.

## Step 5. Awesome MCP Servers: a directory of integrations

*Video segment: [▶ 4:12](https://youtu.be/vH1tsgwJDHQ?t=252). A big curated list of Model Context Protocol servers.*

| | |
| --- | --- |
| **Repo** | [github.com/punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) |
| **Stack and license** | Markdown list · MIT |
| **Verified** | The video’s “MCP is a standard” is right. Anthropic donated MCP to the Agentic AI Foundation, a Linux Foundation fund, on Dec 9, 2025. |

1. **Write down the job first.** “I want my agent to read my calendar” beats browsing 99,000 stars’ worth of entries.
2. **Find two or three candidates** in the list, and open each repo.
3. **Vet the server like any dependency.** License, last commit, number of maintainers, and what permissions it asks for.
4. **Connect it read-only first** to a test account, then add write access only if you need it.
5. **Pin the server version** in your MCP client config.

### Common mistakes

- ✗ Treating a listing as an endorsement. It is a list, not a security review.
- ✗ Giving a server your admin token when a read-only one will do.
- ✗ Installing several servers that expose overlapping tools, which bloats your agent’s context.

### Beyond the video

- An MCP server is code that runs with your credentials and feeds text to your model. That is the setup OWASP calls out under LLM01 (prompt injection) and excessive agency. Prefer servers that publish a license and a changelog.
- The repo has no tagged releases, so “latest” is just the default branch. Record the commit you reviewed.

## Step 6. Awesome Self-Hosted: replace subscriptions with your own server

*Video segment: [▶ 4:54](https://youtu.be/vH1tsgwJDHQ?t=294). A catalog of free software you can run yourself.*

| | |
| --- | --- |
| **Repo** | [github.com/awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) |
| **Site** | [awesome-selfhosted.net](https://awesome-selfhosted.net/) |
| **Verified** | Content is CC-BY-SA-3.0 (GitHub shows “NOASSERTION” because it is a content license). The README calls the HTML site “recommended” and the Markdown version “legacy.” Non-free software is on a separate non-free page. |

1. **Pick one subscription to replace**, such as notes, photos, or file sync (5:17).
2. **Search the HTML site** by category and check each project’s license, last update and activity.
3. **Run it in Docker** on a spare machine or a small VPS, behind a reverse proxy with HTTPS.
4. **Put it behind a VPN or an access proxy** rather than open to the internet.
5. **Back it up** before you rely on it (3-2-1: three copies, two media, one offsite).

### Common mistakes

- ✗ Starting five services in one weekend (the video’s own warning, 5:38) and updating none of them.
- ✗ Exposing an admin page to the internet with a default password.
- ✗ Storing data you cannot restore, with no tested backup.

### Beyond the video

- “Free” here means free software, not free to run. You pay in time, patching and backups.
- The video mentions a self-hosted Hootsuite alternative (5:17). I did not check which entry it means, so look it up in the Social Media category of the list.

## Step 7. llama.cpp: run models locally

*Video segment: [▶ 5:59](https://youtu.be/vH1tsgwJDHQ?t=359). C/C++ inference engine that runs quantized models on ordinary hardware.*

| | |
| --- | --- |
| **Repo** | [github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) |
| **Stack and license** | C/C++ · MIT |
| **Verified** | The README quick start now uses a new installer and new command names (below). The video’s “no GPU the size of a toaster” and “no internet” match: the README targets “a wide range of hardware,” but models are downloaded once. |

1. **Choose an install route.** The README lists an installer script, Docker, pre-built binaries from the releases page, or a build from source.
2. **Prefer a route you can inspect.** Download the binary from [releases](https://github.com/ggml-org/llama.cpp/releases) or use Docker rather than piping a script straight into your shell. If you do use the installer, download `install.sh` first and read it.
3. **Run a small model first.** README example: `llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF`.
4. **Serve it.** `llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF` starts an OpenAI-compatible API (the video’s “build your own apps on top,” 6:39).
5. **Scale up** to a larger quantized model that fits your RAM or VRAM.

### Common mistakes

- ✗ Copying older tutorials that call `llama-cli` and `llama-server`. The README now shows `llama cli` and `llama serve`.
- ✗ Picking a model larger than your memory, then blaming the tool for slowness.
- ✗ Ignoring the model’s own license. Each model on Hugging Face has its own terms.

### Beyond the video

- Quantized models trade precision for speed and memory (6:19). Try two quantization levels of the same model and compare answers.
- A local server is still a server: bind it to localhost unless you add authentication.

## Step 8. REA (Reverse Engineer Anything): look inside software

*Video segment: [▶ 6:42](https://youtu.be/vH1tsgwJDHQ?t=402). A CLI and MCP server that gives AI agents tools to analyze binaries, Electron apps, .NET assemblies, Android packages and websites.*

| | |
| --- | --- |
| **Repo** | [github.com/morluto/rea](https://github.com/morluto/rea) |
| **Stack and license** | Node.js · MIT |
| **Verified** | Install is `npx rea-agents setup` per the README. The video says Android packages and firmware; the README lists native binaries, JavaScript and Electron apps, .NET assemblies and websites, so check the docs for the other formats you need. |

1. **Read the disclaimer first.** The README limits use to lawful research, education, interoperability, software preservation, and software you own or are authorized to examine (the same reminder as 7:44).
2. **Run setup from a trusted folder outside the project you will analyze,** as the README says: `npx rea-agents setup`. Choose your agent and approve the plan. Setup backs up your existing agent config first.
3. **Start with your own binary or a known sample,** such as the README’s example of asking what `/usr/bin/true` does.
4. **Ask for evidence.** The README says results include the evidence and limitations behind each conclusion; keep those with your notes.
5. **Treat third-party tools separately.** Hopper, IDA Pro and JEB need their own licenses.

### Common mistakes

- ✗ Analyzing software whose license or contract forbids it. Check the terms and local law first.
- ✗ Running unknown binaries or malware on your main machine. Use a VM.
- ✗ Trusting an agent’s explanation without reading the evidence it cites.

### Beyond the video

- The video says REA “broke the internet” and shows a Red Dead Redemption II and Minecraft demo (7:02). I could not verify that claim, so treat it as the creator’s description. The repo itself has 498,707 stars on Dec 14, 2026.
- Get REA only from the repo, rea.tools or the `rea-agents` npm package, as the README instructs.

## Step 9. Caveman: shorter agent answers (and its bonus, TokenSave)

*Video segment: [▶ 7:44](https://youtu.be/vH1tsgwJDHQ?t=464). A skill that makes the agent reply short and blunt.*

| | |
| --- | --- |
| **Repo** | [github.com/JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) |
| **Stack and license** | Apache-2.0 · v5.1.0 (Nov 30, 2026) |
| **Verified** | The video says the repo “claims to reduce output tokens by around 65%” (8:26). I did not find a 65% figure in the current README or its Honest Numbers page. They report 3% (caveman) and 35% (ultracave) at the median against an “Answer concisely” control (n=10, one run), and say a skill adds about 1,160 input tokens. |

1. **Decide which part you want.** The README now describes a six-part product: the voice skill, a local proxy that trims what the agent reads, and more. Only the skill is “shorter answers.”
2. **Install just the skill** with `npx skills add JuliusBrussee/caveman -g`, or the full setup with `npx @caveman-ai/cli@latest` (Node 22.13+; it finds your agents and shows what it changes before you press Enter).
3. **Turn it on** with `/caveman` and off with “stop caveman.”
4. **Measure on your own work.** Compare billed tokens for a day with and without it.
5. **Compress memory files** with `/caveman-compress CLAUDE.md` (README benchmark: 22.8% to 49.1% per file, keeps a backup).

### Common mistakes

- ✗ Expecting 65% savings. The repo’s own numbers are far smaller against a concise baseline.
- ✗ Using it with per-request billing such as GitHub Copilot. The repo says shorter answers save nothing there.
- ✗ Running the full installer without reading what it changes in your agent configuration.

### Beyond the video

- Bonus: **TokenSave** (8:26). The repo named in the video, aovestdipaperino/tokensave, is now a signing relay and release mirror with 1 star. The project moved to [tokensave-dev/tokensave-cli](https://github.com/tokensave-dev/tokensave-cli) (MIT, v7.19.1). Install with `cargo install tokensave` or Homebrew, run `tokensave install` to register the MCP server and hooks, then `tokensave init` in your project.
- TokenSave sends an anonymous usage counter. Opt out with `tokensave disable-upload-counter`, `TOKENSAVE_TELEMETRY=off` or `DO_NOT_TRACK=1`, and note it offers global Git hooks, which you can decline.
- The video calls it a “pre-indexed semantic knowledge graph.” The README calls it a code graph (indexed with `tokensave init`) served over MCP.

## Step 10. Awesome: the list of lists

*Video segment: [▶ 9:07](https://youtu.be/vH1tsgwJDHQ?t=547). The front door to every “awesome” list.*

| | |
| --- | --- |
| **Repo** | [github.com/sindresorhus/awesome](https://github.com/sindresorhus/awesome) |
| **Stack and license** | Markdown list · CC0-1.0 |
| **Verified** | Not archived. Last push Sep 2, 2026, and the description says pull requests are temporarily disabled. |

1. **Pick the topic you are learning or building in** and open that list.
2. **Check the list’s own freshness** (last commit date, open issues) before you trust its links.
3. **Open the top three entries** and run the vetting steps from the start of this guide.
4. **Star what you use.** The video’s closing ask (10:09).

### Common mistakes

- ✗ Treating every link as maintained. Lists age and links rot.
- ✗ Opening 40 tabs and installing nothing. Pick one task.

### Beyond the video

- Many tools in this guide (awesome-mcp-servers, awesome-selfhosted) are themselves awesome lists, so the same vetting habits apply everywhere.

## Which tool for which problem

*Pick by the problem you have, not by the count of stars.*

```mermaid
flowchart TD
  q{"What do you need?"}
  q --> a["Smaller input to the model"]
  q --> b["Let an agent act"]
  q --> c["Own your stack"]
  q --> d["Discover more tools"]
  a --> a1["Repomix: code<br/>MarkItDown: documents<br/>LLMLingua: long prompts"]
  b --> b1["Browser Use: web tasks<br/>MCP servers: integrations<br/>REA: analyze software you may examine"]
  c --> c1["llama.cpp: local models<br/>Awesome Self-Hosted: apps"]
  d --> d1["Awesome MCP Servers<br/>Awesome"]
  a1 --> e["Output side: Caveman, TokenSave"]
```

## Standards and best practices

| Standard or practice | What it asks | Where it applies here | Source |
| --- | --- | --- | --- |
| OWASP Top 10 for LLM Applications 2025, LLM01 Prompt Injection | Treat any text a model reads as possibly carrying instructions; limit what the model can do | Browser Use, MCP servers, REA, MarkItDown inputs | [genai.owasp.org](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) |
| Model Context Protocol | An open standard for connecting AI apps to tools; now under the Linux Foundation’s Agentic AI Foundation | Awesome MCP Servers, TokenSave, REA | [Anthropic announcement, Dec 9, 2025](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) |
| Least privilege | Give each tool and token only what it needs | Browser Use, MCP servers, TokenSave hooks | Principle; see OWASP above |
| Version pinning | Install an exact version, not “latest” | All pip, npm and cargo installs | Browser Use README (“pin it exactly”) |
| SPDX license identifiers | Read the license before use | Every repo (see the compared table) | GitHub API, Dec 14, 2026 |
| 3-2-1 backups | Three copies, two media, one offsite | Self-hosted apps | CISA guidance |
| Disclose sponsorship | Say clearly when a segment is paid | SerpApi segment (the video does) | Video, 3:29 |

## Where the video departs, and what is unverified

- **Caveman’s “around 65%.”** The current README and Honest Numbers page publish 3% and 35% against a concise baseline and list cases where it loses. I could not find a 65% figure. It may come from an older README version.
- **TokenSave’s repo.** The link in the description is now only a signing relay and release mirror. The real project is tokensave-dev/tokensave-cli.
- **Browser Use is cloud-first now.** The video describes a free agent that “clicks buttons”; the README’s default path needs a Browser Use key and hosted browser. Local use is opt-in.
- **llama.cpp commands changed.** The README now uses `llama cli`, `llama serve` and an installer script.
- **LLMLingua’s release is old.** v0.2.2 is from April 2024 even though the repo is still active.
- **Unverified:** SerpApi’s customer list, user count and credit offer; REA’s Red Dead Redemption II and Minecraft demo; “Hootsuite alternative” entry in the self-hosted list; any savings number except those quoted from the repos. Repo claims are the projects’ own, not independently reproduced.
- **Opinion, not fact:** “you will lose a weekend,” “feels like cheating,” and similar lines are the creator’s style.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `pip install llmlingua` is slow or huge | Pulls ML dependencies | Use a venv; expect a model download on first run |
| Repomix output is huge | No ignore rules | Add `.repomixignore`; try `--compress` or `--include` |
| MarkItDown returns empty text for a PDF | Scanned pages with no text layer | Use the OCR plugin or an OCR tool first |
| Browser Use asks you to log in | Default model and browser are hosted | Run `browser-use login`, or pass your own model and `Browser('chromium')` |
| `llama-cli: command not found` | New README uses `llama cli` | Use the new names or an older release’s binaries |
| llama.cpp is very slow | Model too big for RAM or a heavy quantization choice | Use a smaller or lower-bit model |
| REA setup cannot find your agent | Agent not supported or not installed | See the repo’s installation guide for manual MCP registration |
| TokenSave says repo not found | Using the old aovestdipaperino URL | Use tokensave-dev/tokensave-cli |
| Caveman seems to change nothing | Skill not active, or billing is per request | Type `/caveman`; check `caveman status` if installed |

## Final checklist

- [ ] I picked one or two tools and wrote down the problem each solves.
- [ ] I checked each repo’s license, latest release and archived status today.
- [ ] I used the README command, not the spoken one.
- [ ] I ran everything in a venv, container or spare profile.
- [ ] I pinned versions.
- [ ] I gave no real secrets or private data on the first run.
- [ ] For Browser Use: limited domains and kept it away from my real accounts.
- [ ] For MCP servers: vetted the code and used read-only access first.
- [ ] For self-hosting: backups and no open admin pages.
- [ ] For REA: only software I own or may analyze.
- [ ] For Caveman and TokenSave: measured the effect and checked telemetry settings.

## Video chapters

YouTube lists no chapters for this video. These are derived from the transcript.

| Time | Section |
| --- | --- |
| [0:00](https://youtu.be/vH1tsgwJDHQ?t=0) | Intro: GitHub and open source |
| [0:20](https://youtu.be/vH1tsgwJDHQ?t=20) | 1. LLMLingua |
| [1:01](https://youtu.be/vH1tsgwJDHQ?t=61) | 2. Repomix |
| [1:22](https://youtu.be/vH1tsgwJDHQ?t=82) | 3. MarkItDown |
| [2:05](https://youtu.be/vH1tsgwJDHQ?t=125) | Sponsor: SerpApi |
| [3:29](https://youtu.be/vH1tsgwJDHQ?t=209) | 4. Browser Use |
| [4:12](https://youtu.be/vH1tsgwJDHQ?t=252) | 5. Awesome MCP Servers |
| [4:54](https://youtu.be/vH1tsgwJDHQ?t=294) | 6. Awesome Self-Hosted |
| [5:59](https://youtu.be/vH1tsgwJDHQ?t=359) | 7. llama.cpp |
| [6:42](https://youtu.be/vH1tsgwJDHQ?t=402) | 8. REA |
| [7:44](https://youtu.be/vH1tsgwJDHQ?t=464) | 9. Caveman |
| [8:26](https://youtu.be/vH1tsgwJDHQ?t=506) | TokenSave (bonus under 9) |
| [9:07](https://youtu.be/vH1tsgwJDHQ?t=547) | 10. Awesome |
| [9:48](https://youtu.be/vH1tsgwJDHQ?t=588) | Wrap-up |

## Sources checked

- Video, description and transcript: [youtu.be/vH1tsgwJDHQ](https://youtu.be/vH1tsgwJDHQ)
- Repos: [LLMLingua](https://github.com/microsoft/LLMLingua), [Repomix](https://github.com/yamadashy/repomix), [MarkItDown](https://github.com/microsoft/markitdown), [Browser Use](https://github.com/browser-use/browser-use), [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers), [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted), [llama.cpp](https://github.com/ggml-org/llama.cpp), [REA](https://github.com/morluto/rea), [Caveman](https://github.com/JuliusBrussee/caveman) and its [Honest Numbers](https://github.com/JuliusBrussee/caveman/blob/main/docs/HONEST-NUMBERS.md), [TokenSave CLI](https://github.com/tokensave-dev/tokensave-cli), [Awesome](https://github.com/sindresorhus/awesome)
- Package registries: PyPI (llmlingua, markitdown, browser-use) and npm (repomix, rea-agents), Dec 14, 2026
- [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [Anthropic: Donating MCP to the Agentic AI Foundation](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation)
