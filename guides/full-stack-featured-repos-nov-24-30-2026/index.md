---
title: "Full Stack’s Featured Repos, Nov 24–30, 2026: Step-by-Step Try-It Guide"
source_url: "https://www.youtube.com/channel/UC_GBIzXUzVTV9r7GKpu6IWw/videos"
source_type: youtube
author: "Full Stack"
channel: "Full Stack"
topics: ["github", "ai-agents", "ai-coding-agents", "self-hosting", "software-supply-chain"]
tags: ["github", "ai-agents", "agent-skills", "coding-agents", "human-in-the-loop", "self-hosting", "game-dev", "assembly", "security", "open-source"]
difficulty: intermediate
date: 2026-11-30
standards_cited: ["OWASP Top 10 for LLM Applications", "OWASP Top 10 for Agentic Applications 2026", "MCP Security Best Practices", "OWASP CSRF Prevention Cheat Sheet", "OWASP WebSocket Security Cheat Sheet", "OpenSSF Scorecard / SLSA", "NIST SSDF SP 800-218", "npm provenance / GitHub artifact attestations", "NIST SP 800-190", "CIS Docker Benchmark", "NIST AI Risk Management Framework", "WCAG 2.2", "CISA data backup options", "SEC Investor.gov AI fraud alert"]
duration: "1h 19m (5 videos)"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/fe7d3ca2-aa1e-4ec9-b4ca-5b7b861f61b0"
pdf: guide.pdf
---

# Full Stack’s Featured Repos, Nov 24–30, 2026: Step-by-Step Try-It Guide

The follow-up to the Nov 10–24 guide. It covers 17 repos from 5 Full Stack videos posted Nov 24–30, grouped by category. Each repo gets try-it steps, the video’s verdict, common mistakes and Beyond the video safety notes.

**PDF:** [Download this guide (PDF)](guide.pdf)

## At a glance

| Metric | Value | Detail |
| --- | --- | --- |
| Repos featured | **17** | 2 already in earlier guides (Astryx, OpenCodeReview) |
| New videos | **5** | Nov 24–30, 2026 |
| Archived repos | **0** | 16 of 17 had commits in the past 3 days; Aider’s last commit was May 22 |

```mermaid
flowchart TD
  fs(["Full Stack, Nov 24–30"])
  a["Agent skill packs<br/>Trading Skills · Stitch Skills<br/>Modern Web Guidance<br/>FFmpeg Skill · last30days"]
  b["Human in the loop<br/>Plannotator · AG-UI<br/>OpenCodeReview<br/>(already covered)"]
  c["Coding agents<br/>Aider · OpenCode<br/>Goose · Cline"]
  d["Building blocks<br/>Univer · AFFiNE<br/>Astryx (already covered)"]
  e["Games and the metal<br/>OpenGame · llm.asm"]
  fs --> a
  fs --> b
  fs --> c
  fs --> d
  fs --> e
```

!!! warning "Read this first"

    Seven of these tools run commands or edit files on your machine: the four coding agents, Plannotator, FFmpeg Skill and OpenGame. Every skill installer also runs remote code. Try them in a scratch repo, a container or a VM, and never point them at a repo with live credentials in it.

## Videos used

*Window: Nov 24–30, 2026. One weekly Top 10 roundup (Nov 16–22) plus four single-topic videos.*

| Date | Video | Length | Watch |
| --- | --- | --- | --- |
| Nov 24 | Top 10 GitHub Repos This Week, Nov 16–22: Agent Skills, Human in the Loop | 24:45 | [youtu.be/bIcj5KE_gb8](https://youtu.be/bIcj5KE_gb8) |
| Nov 25 | Aider vs OpenCode vs Goose vs Cline: Which Open-Source AI Coding Agent Should You Trust? | 15:13 | [youtu.be/k4eC6zjBupw](https://youtu.be/k4eC6zjBupw) |
| Nov 27 | AFFiNE – The Open Source Notion + Miro Alternative You Can Self-Host | 12:08 | [youtu.be/PpSSh18hQG8](https://youtu.be/PpSSh18hQG8) |
| Nov 28 | OpenGame – Turn Claude Code Into a Full Game Studio | 12:33 | [youtu.be/09FsgpNJVpw](https://youtu.be/09FsgpNJVpw) |
| Nov 30 | llm.asm – Run a Real LLM in 15 KB of Pure Assembly (No OS Needed) | 14:12 | [youtu.be/EnNYJbkO30Q](https://youtu.be/EnNYJbkO30Q) |

## Before you run any repo (Beyond the video)

*A supply-chain check based on OpenSSF Scorecard, SLSA, NIST SSDF and the OWASP agentic guidance.*

```mermaid
flowchart LR
  a(["Pick a repo"])
  b["Vet health<br/>Archived? Last commit, releases, advisories"]
  c{"Installer runs code?"}
  d["Read it first<br/>curl | bash, npx, skills add"]
  e["Isolate<br/>Scratch repo, container, VM"]
  f["Pin and scope<br/>Exact version, deny rules, no telemetry"]
  g(["Try, then review the diff"])
  a --> b
  b --> c
  c -->|"Yes"| d
  c -.->|"No"| e
  d --> e
  e --> f
  f --> g
```

1. **Check it isn’t archived or abandoned** — Look at the last commit, the release cadence and the Security tab. Run `scorecard --repo=github.com/<owner>/<repo>`.
2. **Read installers before running them** — Plannotator, OpenCode and Goose all offer `curl | bash`. `npx skills add` and `npx …@latest` fetch and run remote code. Download, read, then run.
3. **Read a skill before you install it** — A skill is instructions your agent will follow, plus scripts it may run. Open `SKILL.md` and any `scripts/` folder first (OWASP LLM01, prompt injection).
4. **Verify what you download** — Use provenance where it exists: Plannotator offers `--verify-attestation`, and Cline now publishes through GitHub Actions with provenance.
5. **Isolate** — Give coding agents a scratch clone, not your main checkout. Keep `.env` files and cloud credentials out of the folder they can read.
6. **Pin versions and write deny rules** — Pin exact tags instead of `@latest`. Deny `git push` and destructive shell commands by default, and turn telemetry off where offered.

## All 17 compared

*Live check on GitHub on Nov 30, 2026 (REST API). None are archived.*

| Item | Value |
| --- | --- |
| OpenCode | 230,151 |
| AFFiNE | 80,642 |
| last30days-skill | 77,927 |
| Cline | 71,998 |
| OpenCodeReview | 57,392 |
| Goose | 57,158 |
| Aider | 50,322 |
| Astryx | 34,039 |
| Univer | 32,219 |
| AG-UI | 22,232 |
| Plannotator | 15,811 |
| Stitch Skills | 14,682 |
| FFmpeg Skill | 12,889 |
| Modern Web Guidance | 11,922 |
| Claude Trading Skills | 9,174 |
| OpenGame | 3,996 |
| llm.asm | 3,986 |

### Live GitHub check (Nov 30, 2026)

| Repo | Stars | License | Last commit | Latest release | Archived |
| --- | --- | --- | --- | --- | --- |
| tradermonty/claude-trading-skills | 9,174 | MIT | Nov 28 | None published | No |
| google-labs-code/stitch-skills | 14,682 | Apache-2.0 | Nov 30 | v1.0 (May 18) | No |
| GoogleChrome/modern-web-guidance-src | 11,922 | Apache-2.0 | Nov 30 | None published | No |
| kajisho5/ffmpeg-skill | 12,889 | MIT | Nov 30 | v4.37.2 (Nov 30) | No |
| mvanhorn/last30days-skill | 77,927 | MIT | Nov 28 | v4.8.1 (Nov 28) | No |
| backnotprop/plannotator | 15,811 | Apache-2.0 | Nov 30 | v0.29.8 (Nov 29) | No |
| ag-ui-protocol/ag-ui | 22,232 | MIT | Nov 29 | release/2026-11-27 | No |
| alibaba/open-code-review | 57,392 | Apache-2.0 | Nov 30 | v1.14.5 (Nov 30) | No |
| Aider-AI/aider | 50,322 | Apache-2.0 | May 22 | v0.86.0 (Aug 9, 2025) | No |
| anomalyco/opencode | 230,151 | MIT | Nov 30 | v1.19.6 (Nov 17) | No |
| aaif-goose/goose | 57,158 | Apache-2.0 | Nov 30 | v1.61.1 (Nov 25) | No |
| cline/cline | 71,998 | Apache-2.0 | Nov 28 | v4.1.28 (Nov 26) | No |
| dream-num/univer | 32,219 | Apache-2.0 | Nov 30 | v1.6.2 (Nov 25) | No |
| toeverything/AFFiNE | 80,642 | MIT + EE (server) | Nov 30 | v0.27.4 (Aug 18) | No |
| meta/astryx | 34,039 | MIT | Nov 30 | v0.7.17 (Nov 20) | No |
| nexu-io/opengame | 3,996 | Apache-2.0 | Nov 30 | None published | No |
| alesha-pro/llm.asm | 3,986 | MIT | Nov 29 | None published | No |

*Dates are Eastern Time, 2026 unless shown. “Last commit” is the newest commit on the default branch (`dev` for OpenCode and Univer, `canary` for AFFiNE). GitHub reports AFFiNE’s license as NOASSERTION because `packages/backend` is under AFFiNE’s Enterprise Edition licence and the rest is MIT. Related repo from the llm.asm video: tcsenpai/ringzero (9 stars, GPL-2.0-or-later, v0.1.1 on Nov 28).*

### Verdicts, risk and earlier coverage

| Repo | Category | Lang | Video’s verdict | Risk | In earlier guide? |
| --- | --- | --- | --- | --- | --- |
| Claude Trading Skills | Agent skill packs | Python | Agent does the legwork, a human makes the call | Medium · money decisions, no installer checks | No |
| Stitch Skills | Agent skill packs | TypeScript | Bottles a designer’s handoff | Low · needs Stitch MCP set up | No |
| Modern Web Guidance | Agent skill packs | TypeScript | Builds on today’s web, not last decade’s | Low · telemetry on by default | No |
| FFmpeg Skill | Agent skill packs | Python | Trusts a measurement over the model’s word | Medium · runs local commands on your media | No |
| last30days-skill | Agent skill packs | Python | Gives your agent ears | Medium · your API keys, paid scraping past free tier | No |
| Plannotator | Human in the loop | TypeScript | Makes your review faster than your typing | Medium · installs hooks into every agent | No |
| AG-UI | Human in the loop | TypeScript | Brings agents to people | Low · a protocol, risk is in your server | No |
| OpenCodeReview | Human in the loop | Go | Rails first, model second | Low · sends diffs to your model provider | Yes (Sep guide, #5) |
| Aider | Coding agents | Python | Best for local or cheap models and plain git, on a 2025 version | Medium · no release since Aug 2025 | No |
| OpenCode | Coding agents | TypeScript | Best for terminal users, write a git-push deny rule first | High · allows every action by default | No |
| Goose | Coding agents | Rust | Best beyond code, switch out of autonomous mode first | High · autonomous by default, 4 advisories | No |
| Cline | Coding agents | TypeScript | Video’s overall pick | Medium · critical advisory with no patched version listed | No |
| Univer | Building blocks | TypeScript | Hands your agent the whole office | Low · charts, pivots, collaboration are commercial | No |
| AFFiNE | Building blocks | TypeScript | Best open-source page-plus-board app, for teams up to 10 | Medium · self-host needs TLS, backups, upgrades in lockstep | No |
| Astryx | Building blocks | TypeScript | Agents need a parts catalog, not a blank page | Low · UI library | Yes (Nov 17 and Nov 24 guides) |
| OpenGame | Games and the metal | TypeScript | For a mini-game or playable ad to reskin this week | High · auto-update from main, telemetry on | No |
| llm.asm | Games and the metal | Assembly (GitHub reports Python) | Best place to learn how a model runs, not a daily assistant | Low · runs a local model, research parts need special hardware | No |

## Coding agents scorecard

*The video’s seven rounds, from [▶ 2:25](https://youtu.be/k4eC6zjBupw?t=145). Sources are the projects’ own docs, issues and advisories; the video ran no shared hands-on test.*

| Round | Winner | Why, per the video |
| --- | --- | --- |
| Setup (2:25) | Cline | Install from your editor’s extensions panel |
| Local models (4:06) | Aider | Sets Ollama’s context window for you so code isn’t silently dropped |
| Context (6:12) | Aider | Repo map of classes and signatures on every request |
| Control (7:46) | Cline | Shadow-git checkpoint after every edit and command, diff for every edit |
| Security (9:50) | Aider | Only one of the four with no published advisory |
| Cost (11:17) | Goose | 85+ providers, including a Copilot subscription you already pay for |
| Maintenance (12:40) | OpenCode | Most contributors, fastest release train |

> A tool with no tagged release since August 2025 is a hard bet for a team.
>
> — Full Stack, 14:02

```mermaid
flowchart LR
  q{"What do you need?"}
  q -->|"Agent inside your editor, easy undo"| cl["Cline<br/>overall pick"]
  q -->|"Terminal, most active project"| oc["OpenCode<br/>deny git push first"]
  q -->|"More than code, or an engine for your app"| go["Goose<br/>leave autonomous mode"]
  q -->|"Local or cheap models, plain git"| ai["Aider<br/>2025 release"]
```

## Claude Trading Skills · Agent skill packs

*A pack of Claude skills that turns a trading routine (market checks, screeners, position sizing, a trade journal) into workflows.*

| | |
| --- | --- |
| **Repo** | [github.com/tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) |
| **Video segment** | [▶ 0:52](https://youtu.be/bIcj5KE_gb8?t=52) |
| **Stack and license** | Python · MIT · 9,174 stars |
| **Video’s verdict** | Agent does the legwork, a human makes the call |
| **Risk** | Medium · money decisions, no installer checks |

1. **Pick one skill, not the pack** — The video counts 74 skills in eight areas. Five starter skills need no paid data API (0:52).
2. **Copy the folder into your agent** — There’s no installer. Copy a skill folder to `~/.claude/skills/` or a project’s `.claude/skills/`, or package it for the web app with one Python script.
3. **Run the daily market check first** — It ends with a posture, meaning how much risk the market allows today, before any screener runs.
4. **Keep the trade journal local** — Closed trades go into a local journal, and a post-mortem skill turns losses into rules for next month.

```bash
git clone --depth 1 https://github.com/tradermonty/claude-trading-skills
mkdir -p ~/.claude/skills
cp -r claude-trading-skills/skills/<skill-name> ~/.claude/skills/   # check the folder layout first
python3 claude-trading-skills/scripts/package_skills.py --skill <skill-name>   # for the web app
```

### Common mistakes

- ✗ Treating it as a signal service. The README says it never places orders and that back tests and screens guarantee nothing (0:52).
- ✗ Installing every skill at once. Each one adds instructions your agent may act on.

### Beyond the video

- The README tells you to download `.skill` assets plus `SHA256SUMS` from the latest release, but on Nov 30 the repo had no published releases or tags. Clone at a commit you have read instead.
- Treat outputs as research, not advice. The SEC’s Investor.gov alert on AI and investment fraud is worth reading before you trust any AI trading tool (NIST AI RMF: test before trusting).

## Stitch Skills · Agent skill packs

*Google Labs’ agent skills for Stitch, Google’s AI design tool: generate screens, apply a design system, convert to React.*

| | |
| --- | --- |
| **Repo** | [github.com/google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) |
| **Video segment** | [▶ 2:52](https://youtu.be/bIcj5KE_gb8?t=172) |
| **Stack and license** | TypeScript · Apache-2.0 · 14,682 stars |
| **Video’s verdict** | Bottles a designer’s handoff |
| **Risk** | Low · needs Stitch MCP set up |

1. **Set up the Stitch MCP server first** — The skills call Stitch through it. Without it nothing works (2:52).
2. **Install the plugin for your agent** — One `npx plugins add` with your agent as the target, or `npx skills add` for only a few skills.
3. **Write your design system file** — It’s a plain design file that you and the agent can both read.
4. **Generate, then convert** — One sentence makes a screen. Convert it into React or React Native components.

```bash
npx plugins add google-labs-code/stitch-skills --scope project --target claude-code
# or only some skills
npx skills add google-labs-code/stitch-skills
```

### Common mistakes

- ✗ Assuming it’s a supported Google product. The README says it isn’t.
- ✗ Expecting an installer for OpenCode. The video says you copy the skills over by hand.

### Beyond the video

- Check generated components against WCAG 2.2 AA (contrast, focus, labels) before shipping. Generated UI is not accessible by default.
- The only tagged release is v1.0 from May 18 while `main` moves daily. Pin by commit in shared projects.

## Modern Web Guidance · Agent skill packs

*Google Chrome’s guide index that stops coding agents writing 2015-era web code.*

| | |
| --- | --- |
| **Repo** | [github.com/GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) |
| **Video segment** | [▶ 6:56](https://youtu.be/bIcj5KE_gb8?t=416) |
| **Stack and license** | TypeScript · Apache-2.0 · 11,922 stars |
| **Video’s verdict** | Builds on today’s web, not last decade’s |
| **Risk** | Low · telemetry on by default |

1. **Try it without installing** — Search a task and it returns the matching guide with a pattern, gotchas and a fallback (6:56).
2. **Install with the wizard** — One `npx` command walks you through setup for your agent.
3. **Let the agent search the local index** — No search API and no keys. The video counts 262 web features, 140 of them CSS.
4. **Scan an old codebase** — `legacy-scan` flags patterns the browser now does natively.

```bash
export DISABLE_TELEMETRY=1          # opt out first
npx modern-web-guidance@latest search "animate a dialog modal backdrop"
npx modern-web-guidance@latest install
npx modern-web-guidance@latest legacy-scan .
```

### Common mistakes

- ✗ Leaving telemetry on for a work machine. It sends anonymous usage data by default. The README’s opt-out is `DISABLE_TELEMETRY=1`.
- ✗ Reading the eval numbers as independent. 54% to 94% is the project’s own nightly run (6:56).

### Beyond the video

- There are no tagged releases. In shared configs, swap `@latest` for an exact npm version.
- The featured repo is the source. The README’s `npx skills add GoogleChrome/modern-web-guidance` installs from the separate published repo (27,919 stars on Nov 30). Check both are in the GoogleChrome org.

## FFmpeg Skill · Agent skill packs

*A local video editor for your agent: probe, typed tools, then measure the result again.*

| | |
| --- | --- |
| **Repo** | [github.com/kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) |
| **Video segment** | [▶ 15:35](https://youtu.be/bIcj5KE_gb8?t=935) |
| **Stack and license** | Python · MIT · 12,889 stars |
| **Video’s verdict** | Trusts a measurement over the model’s word |
| **Risk** | Medium · runs local commands on your media |

1. **Run setup, then doctor** — Setup finds your agents and installs FFmpeg if it’s missing. Doctor checks the install (15:35).
2. **Ask for one real job** — For example a 60-second vertical reel from two interview clips. The agent probes, cuts, reframes, exports and reports the size.
3. **Look at the contact sheet** — After each edit it renders every frame as one image, and the agent checks it.
4. **Check the review page** — The result sits in a phone frame with the platform safe area shaded.

```bash
npx ffmpeg-skill setup
npx ffmpeg-skill doctor
npx ffmpeg-skill contract --json --tool cut   # what one tool accepts
```

### Common mistakes

- ✗ Overwriting your only copy. It refuses to write over a source unless you say so. Keep it that way.
- ✗ Exposing all tools over MCP. Only the 12 core tools are advertised by default to keep context small.

### Beyond the video

- The video says 42 tools; the README’s contract lists 41 plus a `crop` alias. The 29 non-core tools are marked beta.
- Install FFmpeg from your OS package manager yourself instead of letting setup fetch it, so updates come with your normal patching.

## last30days-skill · Agent skill packs

*A research skill that searches Reddit, X, YouTube, Hacker News, Polymarket, GitHub and more, then writes one brief.*

| | |
| --- | --- |
| **Repo** | [github.com/mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) |
| **Video segment** | [▶ 18:04](https://youtu.be/bIcj5KE_gb8?t=1084) |
| **Stack and license** | Python · MIT · 77,927 stars |
| **Video’s verdict** | Gives your agent ears |
| **Risk** | Medium · your API keys, paid scraping past free tier |

1. **Install it globally** — One `npx skills add … -g`, or the plugin for Claude Code (18:04).
2. **Start with the zero-setup sources** — Reddit, Hacker News, Polymarket and GitHub need no keys.
3. **Add keys only where you need them** — A wizard unlocks X, YouTube, TikTok and more.
4. **Run one topic** — The agent finds who matters, searches every source in parallel and merges duplicate stories.

```bash
npx skills add mvanhorn/last30days-skill -g
# Claude Code plugin
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days
```

### Common mistakes

- ✗ Forgetting the paid tier. TikTok and Instagram go through a paid scraping service after 10,000 free calls (18:04).
- ✗ Treating engagement scores as accuracy. Popular is not the same as true.

### Beyond the video

- The README says no tracking and no analytics. Keys are yours, so give each one the smallest scope and a spend cap.
- Respect each platform’s terms and robots rules (RFC 9309) and don’t use the patent and careers-page “signals” to profile individuals.

## Plannotator · Human in the loop

*A review desk for coding agents: mark up their plans and diffs in the browser, then send the notes back.*

| | |
| --- | --- |
| **Repo** | [github.com/backnotprop/plannotator](https://github.com/backnotprop/plannotator) |
| **Video segment** | [▶ 4:52](https://youtu.be/bIcj5KE_gb8?t=292) |
| **Stack and license** | TypeScript · Apache-2.0 · 15,811 stars |
| **Video’s verdict** | Makes your review faster than your typing |
| **Risk** | Medium · installs hooks into every agent |

1. **Install, or install minimal** — The installer finds your agents and wires hooks, skills and slash commands. `--minimal` installs only the program (4:52).
2. **Trigger plan mode** — When a plan appears, a review page opens. Highlight, comment and strike out lines.
3. **Send it back** — One click turns your markup into the agent’s next instruction.
4. **Review code too** — Local changes, GitHub PRs and GitLab MRs, with a guided review that sorts big diffs into chapters.

```bash
curl -fsSL https://plannotator.ai/install.sh -o plannotator-install.sh
less plannotator-install.sh          # read it first
bash plannotator-install.sh --minimal --verify-attestation
```

### Common mistakes

- ✗ Letting it hook every agent on the machine when you only use one.
- ✗ Sharing big plans without noticing the link expires after 7 days. Small plans live inside the link itself.

### Beyond the video

- Use `--verify-attestation` (in the README) to check the binary’s build provenance (SLSA).
- Plans can contain file paths and internal names. Treat share links as sensitive even when encrypted.

## AG-UI · Human in the loop

*An open protocol that streams typed events between any agent and the app your users see.*

| | |
| --- | --- |
| **Repo** | [github.com/ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) |
| **Video segment** | [▶ 9:03](https://youtu.be/bIcj5KE_gb8?t=543) |
| **Stack and license** | TypeScript · MIT · 22,232 stars |
| **Video’s verdict** | Brings agents to people |
| **Risk** | Low · a protocol, risk is in your server |

1. **Scaffold an app** — One command creates a front end wired to the agent framework you pick (9:03).
2. **Or write the small version** — A Python server and a tiny client that streams “hello from AG-UI”.
3. **Learn the event families** — Runs, messages, tool calls, state, reasoning, activity, sub-agents and custom. The README confirms 31 event types.
4. **Add an interrupt** — A run can stop for a human to approve, edit or reject, and the next run resumes.

```bash
npx create-ag-ui-app@latest
# or
pip install ag-ui-protocol fastapi uvicorn
npm init -y && npm pkg set type=module && npm install @ag-ui/client tsx
```

### Common mistakes

- ✗ Treating it like MCP. MCP gives agents tools, A2A links agents, and AG-UI connects agents to people (9:03).
- ✗ Trusting client-sent state. Validate everything the browser sends back before the agent acts on it.

### Beyond the video

- Put authentication and CSRF protection on your event endpoint (OWASP CSRF Prevention Cheat Sheet). The protocol doesn’t do it for you.
- Make the human approval step a real gate in your server code, not only a UI button (OWASP Agentic Top 10).

## OpenCodeReview · Human in the loop

*Alibaba’s AI code reviewer: deterministic rails pick files and rules, the model only judges. Already #5 in the September guide.*

| | |
| --- | --- |
| **Repo** | [github.com/alibaba/open-code-review](https://github.com/alibaba/open-code-review) |
| **Video segment** | [▶ 13:25](https://youtu.be/bIcj5KE_gb8?t=805) |
| **Stack and license** | Go · Apache-2.0 · 57,392 stars |
| **Video’s verdict** | Rails first, model second |
| **Risk** | Low · sends diffs to your model provider |
| **Note** | Already covered in the earlier guide: [lipford-dutch.github.io/goc-guide-library/guides/top-10-github-repos-sep-2026/](https://lipford-dutch.github.io/goc-guide-library/guides/top-10-github-repos-sep-2026/) |

1. **Install the CLI** — The package is `@alibaba-group/open-code-review` (the September video misnamed it).
2. **Pick a mode** — Native mode uses its own provider settings. Delegation mode lets your current agent review, with no separate key (13:25).
3. **Review a branch** — Comments land on exact lines. Replay the session and mark each comment fixed or ignored.

```bash
npm install -g @alibaba-group/open-code-review
ocr config provider
ocr config model
ocr review
```

### Common mistakes

- ✗ Expecting it to find everything. Its own benchmark trades total findings for fewer false alarms (13:25).
- ✗ Assuming delegation mode is free. It still uses your host agent’s limits and costs.

### Beyond the video

- Before running it in CI on private code, check what your model provider keeps (OWASP LLM02, sensitive information disclosure).
- Full steps are in the earlier guide in the library.

## Aider · Coding agents

*The veteran terminal pair programmer that lives inside git: every change is a commit.*

| | |
| --- | --- |
| **Repo** | [github.com/Aider-AI/aider](https://github.com/Aider-AI/aider) |
| **Video segment** | [▶ 0:49](https://youtu.be/k4eC6zjBupw?t=49) |
| **Stack and license** | Python · Apache-2.0 · 50,322 stars |
| **Video’s verdict** | Best for local or cheap models and plain git, on a 2025 version |
| **Risk** | Medium · no release since Aug 2025 |

1. **Install with aider-install** — It brings its own Python, so it won’t fight your system one (2:25).
2. **Point it at a model** — DeepSeek, Claude, OpenAI or a local Ollama model. Aider sets Ollama’s context window on every request (4:06).
3. **Use ask mode to explore** — It talks through your code and never edits.
4. **Undo with /undo** — Each edit is a commit with a message, and your own uncommitted changes are committed first (7:46).

```bash
python -m pip install aider-install
aider-install
cd /path/to/scratch-repo
aider --model deepseek --api-key deepseek=<key>
# run your pre-commit hooks too
aider --git-commit-verify
```

### Common mistakes

- ✗ Expecting your pre-commit hooks to run. Aider skips them by default (`--no-verify`). Its docs list `--git-commit-verify` to turn them on.
- ✗ Expecting MCP or a VS Code extension. Both are long-open requests (12:40, 2:25).

### Beyond the video

- Verified: last release v0.86.0 on Aug 9, 2025; last commit May 22, 2026. Plan for no security fixes.
- Zero published advisories doesn’t mean zero bugs. With no recent releases, nobody may be looking.

## OpenCode · Coding agents

*The giant: a terminal, desktop and browser agent with build and plan agents you flip with Tab.*

| | |
| --- | --- |
| **Repo** | [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) |
| **Video segment** | [▶ 0:49](https://youtu.be/k4eC6zjBupw?t=49) |
| **Stack and license** | TypeScript · MIT · 230,151 stars |
| **Video’s verdict** | Best for terminal users, write a git-push deny rule first |
| **Risk** | High · allows every action by default |

1. **Install** — One curl line, npm, Homebrew, Arch or Nix, plus desktop builds. On Windows use the standalone download (2:25).
2. **Write permission rules before the first session** — Out of the box every action is allowed, including reads and edits outside your project (7:46).
3. **Start in plan mode** — The plan agent can’t edit files.
4. **Try a local model** — Start Ollama and pull a model. OpenCode finds it with no account (4:06).

```jsonc
// OpenCode v2 permissions (see opencode.ai/docs/permissions). Last matching rule wins.
{
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "deny" },
    { "action": "read", "resource": "*.env", "effect": "deny" }
  ]
}
```

### Common mistakes

- ✗ Using v1 field names in a v2 config. The docs warn v2 uses `permissions`, `shell` and `subagent`.
- ✗ Expecting to rewind from mid-run. You can only rewind from your own messages (7:46).

### Beyond the video

- Verified: 3 advisories, including the unauthenticated local server (GHSA-vxw4-wv6m-9hhh) and a critical XSS-to-command one, both Jan 12, plus a cross-site upgrade one on Sep 24. Stay on current releases.
- Version 1 gets critical fixes only. Move to v2 rather than staying on an old install.

## Goose · Coding agents

*The generalist from the Agentic AI Foundation: coding, research, writing and automation, or the engine behind your app.*

| | |
| --- | --- |
| **Repo** | [github.com/aaif-goose/goose](https://github.com/aaif-goose/goose) |
| **Video segment** | [▶ 0:49](https://youtu.be/k4eC6zjBupw?t=49) |
| **Stack and license** | Rust · Apache-2.0 · 57,158 stars |
| **Video’s verdict** | Best beyond code, switch out of autonomous mode first |
| **Risk** | High · autonomous by default, 4 advisories |

1. **Install the desktop app or CLI** — Mac, Linux and Windows, or one curl script (2:25).
2. **Switch the mode first** — Completely Autonomous is the default. Pick Manual Approval or Smart Approval (7:46).
3. **Connect a model with tool calling** — Its docs say it relies heavily on tool calling. A model without it can only chat (4:06).
4. **Keep edits unstaged until reviewed** — Its docs suggest this, so `git diff` is your rollback (7:46).

```bash
curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh -o goose-install.sh
less goose-install.sh      # read it first
bash goose-install.sh
goose configure            # pick provider, then set approval mode
```

### Common mistakes

- ✗ Treating permissions as a sandbox. Goose’s own tracker calls them a policy, so an allowed command runs as you (9:50).
- ✗ Pushing through a long session. The fix for its “doom spiral” is a new session (6:12).

### Beyond the video

- **Changed since the video:** it said Goose had 1 advisory. On Nov 26, three more high-severity ones were published, fixed in 1.61.1. One loads `.env` from the working folder, so a cloned repo could run code at launch. Update before opening untrusted repos.
- The earlier `goose review` bug abused git’s `core.fsmonitor`. Never run agent review commands on repos you haven’t checked.

## Cline · Coding agents

*The editor agent with Plan and Act: it proposes first, then asks before every edit and command.*

| | |
| --- | --- |
| **Repo** | [github.com/cline/cline](https://github.com/cline/cline) |
| **Video segment** | [▶ 0:49](https://youtu.be/k4eC6zjBupw?t=49) |
| **Stack and license** | TypeScript · Apache-2.0 · 71,998 stars |
| **Video’s verdict** | Video’s overall pick |
| **Risk** | Medium · critical advisory with no patched version listed |

1. **Install from the extensions panel** — Search for Cline and install. The CLI is one npm install (2:25).
2. **Use Plan, then Act** — It explores and proposes, then asks before each edit and command.
3. **Lean on checkpoints** — A shadow-git checkpoint after every step. Restore files, conversation or both (7:46).
4. **Go easy on local models** — Turn on the compact prompt. Some local models return tool calls as plain text in 4.1 (4:06).

```bash
npm i -g cline       # CLI
# Editor: Extensions → search “Cline” → Install (check the publisher)
```

### Common mistakes

- ✗ Broad auto-approve. The model decides which commands are safe, with no fixed allow-list (7:46).
- ✗ Expecting sub-agents in the editor. They live in the CLI and desktop apps (6:12).

### Beyond the video

- Verified: GHSA-5c57-rqjx-35g2 (critical, Kanban server WebSocket hijack) lists affected versions below v2.13.0 and no patched version field. Stay current and don’t run the Kanban server on shared networks (CWE-1385, OWASP WebSocket Security Cheat Sheet).
- The Feb npm compromise (GHSA-9ppg-jx86-fqw7) is why you should check npm provenance on agent CLIs before installing.

## Univer · Building blocks

*An office SDK: spreadsheets and documents you embed in your product, editable by people and agents.*

| | |
| --- | --- |
| **Repo** | [github.com/dream-num/univer](https://github.com/dream-num/univer) |
| **Video segment** | [▶ 20:45](https://youtu.be/bIcj5KE_gb8?t=1245) |
| **Stack and license** | TypeScript · Apache-2.0 · 32,219 stars |
| **Video’s verdict** | Hands your agent the whole office |
| **Risk** | Low · charts, pivots, collaboration are commercial |

1. **Add the presets** — One `pnpm add` of the presets package and the sheets preset (20:45).
2. **Create a container and call createUniver** — Your page now has a working spreadsheet editor.
3. **Drive it through the Facade API** — The same calls work for a person and an agent. Change a quantity and totals recalculate.
4. **Run it headless** — Models and formulas work in Node with no editor, so an agent can build and check a sheet.

```bash
pnpm add @univerjs/presets @univerjs/preset-sheets-core
```

### Common mistakes

- ✗ Planning on charts, pivot tables, live collaboration or file import for free. The video says those are commercial add-ons.
- ✗ Assuming the September library guide covered it. The video says it was #5 in September, but the library’s September guide doesn’t include it.

### Beyond the video

- Formulas in user files can carry injection payloads when exported to CSV. Sanitize cells that start with `=`, `+`, `-` or `@` on export.
- Test keyboard and screen-reader access in your embed (WCAG 2.2).

## AFFiNE · Building blocks

*A local-first workspace where every doc is also a whiteboard; free plan, cloud plans, Docker self-host.*

| | |
| --- | --- |
| **Repo** | [github.com/toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) |
| **Video segment** | [▶ 0:00](https://youtu.be/PpSSh18hQG8?t=0) |
| **Stack and license** | TypeScript · MIT editor + EE server licence · 80,642 stars |
| **Video’s verdict** | Best open-source page-plus-board app, for teams up to 10 |
| **Risk** | Medium · self-host needs TLS, backups, upgrades in lockstep |

1. **Try the web app with no account** — Open Getting Started and flip it to edgeless mode (1:17).
2. **Turn a to-do list into a Kanban** — The same rows can be a table, Kanban or calendar (2:29).
3. **Decide local, cloud or self-host** — Local workspaces stay on your device until you turn sync on (3:46).
4. **Self-host with Docker Compose** — 4 CPU cores and 2 GB RAM (4 GB past 10,000-word docs). Settings live in `config/config.json` (6:03).
5. **Import from Notion carefully** — Run both side by side for a week and check your biggest database by hand (9:17).

```bash
mkdir affine && cd affine && mkdir -p config
curl -L -o docker-compose.yml https://github.com/toeverything/AFFiNE/releases/latest/download/docker-compose.yml
curl -L -o config/config.json https://github.com/toeverything/AFFiNE/releases/latest/download/config.json.example
# set server.externalUrl in config/config.json, then:
docker compose up -d && docker compose ps
# first visit to http://localhost:3010 creates the admin account
```

### Common mistakes

- ✗ Upgrading the server or the apps alone. Since the July release, new apps only sync with the new server (10:01).
- ✗ Following old guides with a `.env` file. New installs use `config/config.json`.

### Beyond the video

- Pin a release tag for the Compose file instead of `releases/latest`, and back up `./data` and `./config` with a tested restore (CISA 3-2-1).
- Verified: 2 advisories on Mar 2, including a high-severity one-click RCE in v0.25.1. Keep desktop apps updated.
- Self-host past 10 seats needs a team licence, and the server code is under AFFiNE’s EE licence. Read it for your release.

## Astryx · Building blocks

*Meta’s design system for people and agents. Already covered twice; this week adds theming.*

| | |
| --- | --- |
| **Repo** | [github.com/meta/astryx](https://github.com/meta/astryx) |
| **Video segment** | [▶ 11:15](https://youtu.be/bIcj5KE_gb8?t=675) |
| **Stack and license** | TypeScript · MIT · 34,039 stars |
| **Video’s verdict** | Agents need a parts catalog, not a blank page |
| **Risk** | Low · UI library |
| **Note** | Already covered: [top-10-github-repos](https://lipford-dutch.github.io/goc-guide-library/guides/top-10-github-repos/) and [full-stack-featured-repos-nov-2026](https://lipford-dutch.github.io/goc-guide-library/guides/full-stack-featured-repos-nov-2026/) |

1. **Confirm React 19** — It’s required.
2. **Pick a theme** — Seven ready-made themes. A theme is a set of CSS variables (11:15).
3. **Override or swizzle** — Use your own class names (Tailwind or plain CSS), or eject a component’s full source.
4. **Run init before building UI** — It writes the Astryx guide into your agent file.

```bash
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli
npx @astryxdesign/cli init
```

### Common mistakes

- ✗ Installing the bare `astryx` npm name. Always use the `@astryxdesign/` scope.
- ✗ Forgetting it’s still beta (v0.7.x).

### Beyond the video

- Swizzled components stop getting upstream fixes. Track what you ejected.
- Full steps are in the earlier guides.

## OpenGame · Games and the metal

*A local game studio plus 12 MCP tools: start from a working template, then pass validation, simulation and playtest.*

| | |
| --- | --- |
| **Repo** | [github.com/nexu-io/opengame](https://github.com/nexu-io/opengame) |
| **Video segment** | [▶ 0:00](https://youtu.be/09FsgpNJVpw?t=0) |
| **Stack and license** | TypeScript · Apache-2.0 · 3,996 stars |
| **Video’s verdict** | For a mini-game or playable ad to reskin this week |
| **Risk** | High · auto-update from main, telemetry on |

1. **Browse and play first** — You can play every template with no agent connected (9:36).
2. **Set up both halves** — The skill is only instructions. You also need the studio: Git with LFS and Node 22.18+ (9:36).
3. **Use one data folder** — Set `MOTION_DATA_DIR` outside the checkout and point both studio and agent at it.
4. **Remix Rooftop Roast** — Change the shop name and prize in one config object. No keys or art models needed (3:11).
5. **Read the five checks** — Validate, three-player simulate, headless playtest, cover and trailer (4:37). “Ready” means it runs, not that it’s fun.

```bash
export DO_NOT_TRACK=1
git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false \
  clone --depth 1 --single-branch --branch main https://github.com/nexu-io/opengame.git
cd opengame && git lfs install --local --skip-smudge
npm ci && npm run build:studio && npm start
# in the MCP server env block: "OPENMOTION_AUTO_UPDATE": "0", "MOTION_DATA_DIR": "/abs/path/opengame-data"
```

### Common mistakes

- ✗ Trusting “built” on an untouched remix. The skill skips checks and marks a no-change remix ready (10:32).
- ✗ Paying for art before the game is fun. Start with the code-only prototype (7:02).

### Beyond the video

- Turn off auto-update (`OPENMOTION_AUTO_UPDATE=0`, from the setup docs) and telemetry (`DO_NOT_TRACK`) before any real project. Auto-update pulls `main` once a day.
- The repo was created Nov 25 and has no releases. Pin a commit.
- Playable ads go to ad networks: no redirects, no save data, no pop-ups, and check each network’s file-size cap (8:04).

## llm.asm · Games and the metal

*A Qwen3-0.6B chat engine in a 15 KB static x86-64 assembly binary, a 25 KB bootable OS, and a 33 KB GPT trainer.*

| | |
| --- | --- |
| **Repo** | [github.com/alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) |
| **Video segment** | [▶ 0:00](https://youtu.be/EnNYJbkO30Q?t=0) |
| **Stack and license** | x86-64 assembly (GitHub reports Python) · MIT · 3,986 stars |
| **Video’s verdict** | Best place to learn how a model runs, not a daily assistant |
| **Risk** | Low · runs a local model, research parts need special hardware |

1. **Check your CPU** — x86-64 with AVX2 and FMA (the README adds F16C). Roughly Haswell or Excavator and newer (2:58).
2. **Install the assembler and binutils, then make** — `make check` confirms the size and that it links to nothing.
3. **Download and export the weights** — Python is needed once to pack them. A tester also needed the `gguf` package.
4. **Chat with threads one below your core count** — `/think` turns on reasoning and another slash command clears the conversation (2:58). The thread advice comes from issue #38 (5:42).
5. **Boot the OS in QEMU** — `make os-run`, or `make os-iso` for a bootable image (8:34).

```bash
sudo apt install nasm binutils
git clone https://github.com/alesha-pro/llm.asm.git && cd llm.asm
make all && make check
python3 scripts/export_weights.py --model-dir models/qwen3-0.6b-bf16 \
  --out models/qwen3-0.6b-q8_0.asmbin --scale-dtype fp16
./build/asm-llm -m models/qwen3-0.6b-q8_0.asmbin --chat -t 7   # 8-core CPU: use 7
make os-run MODEL=models/qwen3-0.6b-q8_0.asmbin SMP=4
```

### Common mistakes

- ✗ Setting threads equal to cores. Issue #38: 8 threads on 8 cores fell to 37.5 tok/s against llama.cpp’s 78 (5:42).
- ✗ Feeding it long prompts. It reads prompts one token at a time, so llama.cpp wins prefill by a wide margin (5:42).

### Beyond the video

- The speed table is the author’s; a reproduction script was unmerged when the video was made. Treat 18–36% as a claim.
- Phases 4 and 5 (ring −1 hypervisor, eBPF LSM) are research demos. Don’t load them on a machine you care about.
- Related: [tcsenpai/ringzero](https://github.com/tcsenpai/ringzero), a Rust OS on the engine, is GPL-2.0-or-later, not MIT.

## Where the videos depart from best practice

| Video says | Best practice | Repo |
| --- | --- | --- |
| Install is one curl line | Download the script, read it, then run it. Use `--verify-attestation` where offered | Plannotator, OpenCode, Goose |
| `npx skills add` and you’re done | Read `SKILL.md` and scripts first. Skills are instructions your agent will obey (OWASP LLM01) | Skill packs, OpenGame |
| README configs use `@latest` | Pin exact versions in shared configs | Modern Web Guidance, AG-UI |
| Goose has one advisory | Four as of Nov 30. Update to 1.61.1+ | Goose |
| Default permissions are fine to start | Write deny rules for `git push` and secrets before the first session | OpenCode, Goose |
| Pick Aider for local models | Fine for learning, but no release since Aug 2025 means no security fixes | Aider |
| Download the `.skill` from the latest release | No releases exist; clone at a reviewed commit | Claude Trading Skills |
| Compose file from `releases/latest` | Pin a release tag and upgrade server and clients together | AFFiNE |
| Telemetry and auto-update are on by default | Turn both off before real work | OpenGame, Modern Web Guidance |

## Standards and sources

*Each link was checked on Nov 30, 2026.*

| Standard or guidance | Applies to | What to do |
| --- | --- | --- |
| OWASP Top 10 for LLM Applications (LLM01, LLM02, LLM06) | Skills, coding agents, OpenCodeReview | Treat repo and web content as untrusted, protect secrets, limit agency |
| OWASP Top 10 for Agentic Applications 2026 | Coding agents, AG-UI, Plannotator | Real approval gates, least privilege for tools |
| MCP Security Best Practices | Stitch, FFmpeg Skill, OpenGame, last30days | Scope MCP servers, review tool lists, avoid token passthrough |
| OWASP CSRF and WebSocket cheat sheets, CWE-1385 | OpenCode, Cline Kanban, AG-UI endpoints | Authenticate local servers and check the Origin header |
| OpenSSF Scorecard / SLSA / NIST SSDF SP 800-218 | All 17 | Check repo health and provenance, pin versions |
| npm provenance / GitHub artifact attestations | Cline, Plannotator, npm CLIs | Prefer packages with verifiable build provenance |
| NIST SP 800-190 and CIS Docker Benchmark | AFFiNE self-host | Harden hosts, limit container privileges, patch |
| CISA data backup options | AFFiNE | Keep tested 3-2-1 backups of data and config |
| NIST AI RMF | Trading Skills, coding agents | Map risks, test before trusting, keep a kill switch |
| WCAG 2.2 | Stitch, Astryx, Univer | Test generated UI for accessibility |
| SEC Investor.gov AI fraud alert | Trading Skills | Be sceptical of AI-driven trading claims |

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — genai.owasp.org
- [OWASP Top 10 for Agentic Applications for 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — genai.owasp.org
- [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices) — modelcontextprotocol.io
- [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — owasp.org
- [OWASP WebSocket Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html) — owasp.org
- [CWE-1385: Missing Origin Validation in WebSockets](https://cwe.mitre.org/data/definitions/1385.html) — cwe.mitre.org
- [OpenSSF Scorecard](https://scorecard.dev/) — scorecard.dev
- [SLSA](https://slsa.dev/) — slsa.dev
- [NIST SSDF SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final) — csrc.nist.gov
- [npm provenance statements](https://docs.npmjs.com/generating-provenance-statements) — docs.npmjs.com
- [GitHub artifact attestations](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance-for-builds) — docs.github.com
- [NIST SP 800-190 Container Security](https://csrc.nist.gov/pubs/sp/800/190/final) — csrc.nist.gov
- [CIS Docker Benchmarks](https://www.cisecurity.org/benchmark/docker) — cisecurity.org
- [CISA data backup options](https://www.cisa.gov/sites/default/files/publications/data_backup_options.pdf) — cisa.gov
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — nist.gov
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) — w3.org
- [AI and investment fraud: investor alert](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-alerts/artificial-intelligence-fraud) — investor.gov
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — rfc-editor.org
- [git config core.fsmonitor](https://git-scm.com/docs/git-config#Documentation/git-config.txt-corefsmonitor) — git-scm.com
- [AFFiNE Docker Compose self-host](https://docs.affine.pro/self-host-affine/install/docker-compose-recommended) — docs.affine.pro
- [Aider installation](https://aider.chat/docs/install.html) — aider.chat
- [OpenCode permissions](https://opencode.ai/docs/permissions/) — opencode.ai
- [Goose permission modes](https://goose-docs.ai/docs/guides/managing-tools/goose-permissions) — goose-docs.ai
- [Cline checkpoints](https://docs.cline.bot/core-workflows/checkpoints) — docs.cline.bot
- [AG-UI docs](https://docs.ag-ui.com/) — docs.ag-ui.com

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Stitch skills do nothing | Stitch MCP server not set up | Set up the MCP server first, then reinstall the plugin |
| OpenCode edits files outside the project | Default policy allows every action | Add permission rules; last matching rule wins |
| OpenCode config ignored | v1 field names in a v2 install | Use `permissions`, `shell`, `subagent` |
| Goose only chats, never acts | Model has no tool calling, or extensions off | Pick a tool-calling model |
| Goose loops in a long session | Context “doom spiral” | Start a new session |
| Cline local model “invalid response” or tools as text | Local model and full prompt mismatch | Turn on the compact prompt or use a stronger model |
| Aider loses part of your code on Ollama | Ollama’s 2k default window | Let Aider set the window, don’t override it lower |
| AFFiNE app won’t sync after upgrade | Server and client versions differ | Upgrade server and every client together |
| AFFiNE containers loop on start | Migration job failed | `docker compose logs --tail=200 affine affine_migration` |
| OpenGame agent sees a different workspace | Studio and agent use different data folders | Point both at the same `MOTION_DATA_DIR` |
| OpenGame code changed overnight | Daily auto-update from main | Set `OPENMOTION_AUTO_UPDATE=0` |
| llm.asm speed swings or collapses | Threads equal to cores (spin-wait) | Use `-t` one below your core count and test 2–3 values |
| llm.asm weight export fails | Missing `gguf` package | `pip install gguf` in a venv |
| llm.asm OS slow under QEMU on Windows | Hypervisor interrupt chip setting | See the issue tracker; the video cites a flag that lifted ~2 to 53 tok/s |

## Final checklist

*Nothing done yet, as of Nov 30, 2026.*

- [ ] Pick one repo per category to try, not all 17 *(Low-risk starts: AFFiNE web demo, Modern Web Guidance search, OpenGame template browsing)*
- [ ] Confirm the repo isn’t archived and check its Security tab *(All 17 pass as of Nov 30; Aider has no release since Aug 2025)*
- [ ] Read any curl | bash, npx or skills installer before running it
- [ ] Read each skill’s `SKILL.md` and scripts before installing
- [ ] Use a scratch repo, container or VM for coding agents
- [ ] Write deny rules for `git push` and `.env` reads
- [ ] Move Goose off Completely Autonomous and update to 1.61.1+
- [ ] Pin exact versions and save lockfiles
- [ ] Turn off telemetry and auto-update (Modern Web Guidance, OpenGame)
- [ ] Back up and test a restore for AFFiNE `./data` and `./config`
- [ ] Treat trading-skill outputs as research, not advice

## Caveats and unverified claims

- YouTube rate-limited caption downloads from the box (HTTP 429), so transcripts came from a public transcript site (youtubetotranscript.com). They have no per-line timestamps, so links point to chapter starts and step times are approximate.
- Verified on GitHub on Nov 30: stars, licences, last commits, releases and archive status for all 17 repos; advisories for the four coding agents and AFFiNE; llm.asm issues #38 and #29 (both closed); OpenGame’s creation date (Nov 25); Aider’s `--no-verify` default; OpenCode’s permission format; Goose’s three modes.
- Not verified: all prices (Notion, Miro, AFFiNE plans, OpenCode Go, Cline, last30days scraping), benchmark numbers (Modern Web Guidance 54%→94%, OpenCodeReview precision and 1/9 tokens, Aider leaderboard figures, llm.asm speed table and ring −1 pass rates), weekly star gains in the Top 10 video, and skill or template counts not stated in READMEs (74 trading skills, 16 Stitch skills, 277 OpenGame folders).
- The Aider leaderboard cost for DeepSeek is garbled in the transcript (“$130”). Check the leaderboard before quoting it.
- Star counts in the videos were taken days earlier, so they differ from the live table.
- Earlier coverage: Astryx (Nov 17 and Nov 24 guides) and OpenCodeReview (September guide). The video says Univer was #5 in September, but the library’s September guide doesn’t include it.

## Video chapters

**Top 10 GitHub Repos, Nov 16–22** — [Intro 0:00](https://youtu.be/bIcj5KE_gb8?t=0) · [#10 claude-trading-skills 0:52](https://youtu.be/bIcj5KE_gb8?t=52) · [#9 stitch-skills 2:52](https://youtu.be/bIcj5KE_gb8?t=172) · [#8 plannotator 4:52](https://youtu.be/bIcj5KE_gb8?t=292) · [#7 modern-web-guidance-src 6:56](https://youtu.be/bIcj5KE_gb8?t=416) · [#6 ag-ui 9:03](https://youtu.be/bIcj5KE_gb8?t=543) · [#5 astryx 11:15](https://youtu.be/bIcj5KE_gb8?t=675) · [#4 open-code-review 13:25](https://youtu.be/bIcj5KE_gb8?t=805) · [#3 ffmpeg-skill 15:35](https://youtu.be/bIcj5KE_gb8?t=935) · [#2 last30days-skill 18:04](https://youtu.be/bIcj5KE_gb8?t=1084) · [#1 univer 20:45](https://youtu.be/bIcj5KE_gb8?t=1245) · [Recap 23:36](https://youtu.be/bIcj5KE_gb8?t=1416)

**Aider vs OpenCode vs Goose vs Cline** — [Contenders 0:49](https://youtu.be/k4eC6zjBupw?t=49) · [Setup 2:25](https://youtu.be/k4eC6zjBupw?t=145) · [Local models 4:06](https://youtu.be/k4eC6zjBupw?t=246) · [Context 6:12](https://youtu.be/k4eC6zjBupw?t=372) · [Control 7:46](https://youtu.be/k4eC6zjBupw?t=466) · [Security 9:50](https://youtu.be/k4eC6zjBupw?t=590) · [Cost 11:17](https://youtu.be/k4eC6zjBupw?t=677) · [Maintenance 12:40](https://youtu.be/k4eC6zjBupw?t=760) · [Verdict 14:02](https://youtu.be/k4eC6zjBupw?t=842)

**AFFiNE** — [One page, two modes 1:17](https://youtu.be/PpSSh18hQG8?t=77) · [Blocks 2:29](https://youtu.be/PpSSh18hQG8?t=149) · [Where notes live 3:46](https://youtu.be/PpSSh18hQG8?t=226) · [The bill 4:38](https://youtu.be/PpSSh18hQG8?t=278) · [Self-host 6:03](https://youtu.be/PpSSh18hQG8?t=363) · [AI on your key 8:13](https://youtu.be/PpSSh18hQG8?t=493) · [Leaving Notion 9:17](https://youtu.be/PpSSh18hQG8?t=557) · [What you give up 10:01](https://youtu.be/PpSSh18hQG8?t=601) · [Where I land 11:14](https://youtu.be/PpSSh18hQG8?t=674)

**OpenGame** — [Templates 1:19](https://youtu.be/09FsgpNJVpw?t=79) · [Remix 3:11](https://youtu.be/09FsgpNJVpw?t=191) · [Five checks 4:37](https://youtu.be/09FsgpNJVpw?t=277) · [Art and sound 7:02](https://youtu.be/09FsgpNJVpw?t=422) · [Playable ads 8:04](https://youtu.be/09FsgpNJVpw?t=484) · [Connecting 9:36](https://youtu.be/09FsgpNJVpw?t=576) · [Three defaults 10:32](https://youtu.be/09FsgpNJVpw?t=632) · [Where I land 11:51](https://youtu.be/09FsgpNJVpw?t=711)

**llm.asm** — [The tower 0:40](https://youtu.be/EnNYJbkO30Q?t=40) · [15 KB 1:52](https://youtu.be/EnNYJbkO30Q?t=112) · [Running it 2:58](https://youtu.be/EnNYJbkO30Q?t=178) · [Why it’s fast 4:35](https://youtu.be/EnNYJbkO30Q?t=275) · [The table 5:42](https://youtu.be/EnNYJbkO30Q?t=342) · [Booting 8:34](https://youtu.be/EnNYJbkO30Q?t=514) · [Shakespeare 10:19](https://youtu.be/EnNYJbkO30Q?t=619) · [Below the kernel 11:37](https://youtu.be/EnNYJbkO30Q?t=697) · [Limits 12:34](https://youtu.be/EnNYJbkO30Q?t=754) · [Where I land 13:16](https://youtu.be/EnNYJbkO30Q?t=796)

Earlier guide in the library: [lipford-dutch.github.io/goc-guide-library/guides/full-stack-featured-repos-nov-2026/](https://lipford-dutch.github.io/goc-guide-library/guides/full-stack-featured-repos-nov-2026/)
