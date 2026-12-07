---
title: "Full Stack’s Featured Repos, Dec 1–6, 2026: Step-by-Step Try-It Guide"
source_url: "https://www.youtube.com/channel/UC_GBIzXUzVTV9r7GKpu6IWw/videos"
source_type: youtube
author: "Full Stack"
channel: "Full Stack"
topics: ["github", "ai-agents", "agent-skills", "linux-drivers", "web-frameworks", "text-to-speech", "cad", "software-supply-chain"]
tags: ["github", "ai-agents", "agent-skills", "human-in-the-loop", "gpu", "rust", "laravel", "benchmarks", "text-to-speech", "voice-cloning", "3d-modeling", "licensing", "security", "open-source"]
difficulty: intermediate
date: 2026-12-07
standards_cited: ["OWASP Top 10 for LLM Applications", "OWASP Top 10 for Agentic Applications 2026", "MCP Security Best Practices", "OpenSSF Scorecard / SLSA", "NIST SSDF SP 800-218", "npm provenance / GitHub artifact attestations", "NIST AI Risk Management Framework", "WCAG 2.2", "OWASP Mass Assignment Cheat Sheet", "OWASP Secrets Management Cheat Sheet", "Twelve-Factor App (config)", "Linux kernel module signing and tainted kernels", "glTF 2.0 specification", "SPDX license list", "EU AI Act Article 50", "IETF Idempotency-Key header (draft)", "CWE-78 OS command injection"]
duration: "1h 20m (5 videos)"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/3202d414-87ec-41ec-9029-4bdc56e74f52"
pdf: guide.pdf
---

# Full Stack’s Featured Repos, Dec 1–6, 2026: Step-by-Step Try-It Guide

The follow-up to the [Nov 24–30 guide](../full-stack-featured-repos-nov-24-30-2026/). It merges 17 repos from 5 Full Stack videos posted Dec 1–6, grouped by category. Each repo gets try-it steps, the video’s verdict, common mistakes and Beyond the video notes. Repos that earlier library guides already cover are flagged and kept short.

**PDF:** [Download this guide (PDF)](guide.pdf)

## At a glance

| Metric | Value | Detail |
| --- | --- | --- |
| Repos featured | **17** | 8 already in earlier guides, 9 new to the library |
| New videos | **5** | Dec 1–6, 2026 (80 min total) |
| Archived repos | **0** | None archived. Chatterbox’s README says “retired”, but GitHub’s archive flag is off |
| Renamed since upload | **2** | Forma is now Sculta (today); nvdriver moved to the nvdriver org |

```mermaid
flowchart TD
  fs(["Full Stack, Dec 1–6"])
  a["Agent skills and agents<br/>Trading Skills · Stitch Skills · Modern Web Guidance<br/>FFmpeg Skill · last30days · Obsidian Skills · Nod"]
  b["Human in the loop and design<br/>Plannotator · OpenCodeReview · Astryx<br/>(8 already covered)"]
  c["Systems, hardware and CAD<br/>nvdriver · Forma / Sculta"]
  d["Web frameworks<br/>Laravel Rust"]
  e["Voice<br/>Kokoro · Chatterbox · F5-TTS · Fish Speech"]
  fs --> a
  fs --> b
  fs --> c
  fs --> d
  fs --> e
```

!!! warning "Read this first"

    Three of these installs go deeper than a normal package. nvdriver is an out-of-tree Linux kernel driver that can overclock GPU memory, Nod and the skill packs act on your accounts and files, and Laravel and the Obsidian, last30days and FFmpeg installers run remote code. Try them on a spare machine, VM or scratch repo, never on a production GPU server or a box holding live credentials.

## Videos used

*Window: Dec 1–6, 2026 (upload times from the channel’s public RSS feed, shown in Eastern Time). One weekly Top 10 roundup plus four single-topic videos.*

| Date | Video | Length | Watch |
| --- | --- | --- | --- |
| Dec 1 | Top 10 GitHub Repos This Week, Nov 23–29: The Agent Skills That Stuck | 25:06 | [youtu.be/H9pzfhjH7Ak](https://youtu.be/H9pzfhjH7Ak) |
| Dec 2 | nvdriver: What a Faster Tesla V100 Actually Does for Your Model | 12:21 | [youtu.be/YGc2ivcyjQo](https://youtu.be/YGc2ivcyjQo) |
| Dec 3 | Laravel Rust: Your First App and the 18× Benchmark | 13:47 | [youtu.be/tL4s-aLlJdE](https://youtu.be/tL4s-aLlJdE) |
| Dec 4 | Forma: Build and Check 3D Parts From the Command Line | 13:12 | [youtu.be/SpMLPGA4xyA](https://youtu.be/SpMLPGA4xyA) |
| Dec 6 | Kokoro vs Chatterbox vs F5-TTS vs Fish Speech: The Free ElevenLabs Alternative, Compared | 15:57 | [youtu.be/Nc2KGCpO31E](https://youtu.be/Nc2KGCpO31E) |

## Before you run any repo (Beyond the video)

*A supply-chain check based on OpenSSF Scorecard, SLSA, NIST SSDF and the OWASP agentic guidance. It adds kernel-module and licence checks for this week’s mix.*

```mermaid
flowchart LR
  a(["Pick a repo"])
  b["Vet health<br/>Archived? Last commit, releases, advisories, licence"]
  c{"Installer runs code?"}
  d["Read it first<br/>curl | sh, npx, skills add, plugin install"]
  e["Isolate<br/>Scratch repo, container, VM, spare GPU box"]
  f["Pin and scope<br/>Exact version, deny rules, telemetry off"]
  g(["Try, then review the diff"])
  a --> b
  b --> c
  c -->|"Yes"| d
  c -.->|"No"| e
  d --> e
  e --> f
  f --> g
```

1. **Check it isn’t archived or abandoned** — Look at the last commit, the release cadence and the Security tab. Run `scorecard --repo=github.com/<owner>/<repo>`. Chatterbox is the example this week: not archived on GitHub, but retired in its own README.
2. **Check the licence before the benchmark** — GitHub shows Fish Speech as `NOASSERTION` (a custom licence), F5-TTS has MIT code but non-commercial weights, and Sculta (ex-Forma) is GPL-3.0. Each changes what you can ship (SPDX identifiers).
3. **Read installers before running them** — `curl … | sh` (Laravel CLI, Plannotator), `npx skills add`, plugin marketplaces and “paste this into your agent” setup prompts all fetch and run remote content. Download, read, then run.
4. **Read a skill before you install it** — A skill is instructions your agent will follow, plus scripts it may run. Open `SKILL.md` and any `scripts/` folder first (OWASP LLM01, prompt injection).
5. **Verify what you download** — Use provenance where it exists: npm provenance and GitHub artifact attestations. Plannotator offers `--verify-attestation`.
6. **Isolate and pin** — Use a scratch clone, a container or a VM. Pin exact tags instead of `@latest`, keep `.env` and cloud credentials out of reach, and write deny rules for destructive commands.

## All 17 compared

*Live check on GitHub on Dec 7, 2026 (REST API). None are archived.*

| Item | Value |
| --- | --- |
| last30days-skill | 81,742 |
| OpenCodeReview | 58,589 |
| Obsidian Skills | 56,986 |
| Astryx | 35,318 |
| Fish Speech | 34,058 |
| Chatterbox | 28,543 |
| Stitch Skills | 17,120 |
| Plannotator | 16,806 |
| F5-TTS | 15,733 |
| FFmpeg Skill | 14,907 |
| Modern Web Guidance | 12,730 |
| Forma (now Sculta) | 12,260 |
| Kokoro | 10,643 |
| Claude Trading Skills | 10,129 |
| nvdriver | 7,481 |
| Nod | 7,055 |
| Laravel Rust | 2,774 |

### Live GitHub check (Dec 7, 2026)

| Repo | Stars | License | Last commit | Latest release | Archived | In earlier guide? |
| --- | --- | --- | --- | --- | --- | --- |
| mvanhorn/last30days-skill | 81,742 | MIT | Dec 7 | v4.9.0 (Dec 2) | No | Yes |
| alibaba/open-code-review | 58,589 | Apache-2.0 | Dec 4 | v1.14.9 (Dec 4) | No | Yes |
| obsidianmd/obsidian-skills | 56,986 | MIT | Nov 26 | 1.2.3 (Nov 25) | No | No |
| meta/astryx | 35,318 | MIT | Dec 7 | v0.7.19 (Dec 4) | No | Yes |
| fishaudio/fish-speech | 34,058 | Community License (custom) | Oct 29 | v1.5.1 (May 31, 2025) | No | No |
| resemble-ai/chatterbox | 28,543 | MIT | Nov 4 | v0.1.2 (Jun 13, 2025) | No | No |
| google-labs-code/stitch-skills | 17,120 | Apache-2.0 | Dec 5 | v1.0 (May 18) | No | Yes |
| backnotprop/plannotator | 16,806 | Apache-2.0 | Dec 7 | v0.29.22 (Dec 6) | No | Yes |
| SWivid/F5-TTS | 15,733 | MIT code, CC-BY-NC weights | Nov 26 | 1.2.0 (Nov 26) | No | No |
| kajisho5/ffmpeg-skill | 14,907 | MIT | Dec 6 | v4.40.11 (Dec 6) | No | Yes |
| GoogleChrome/modern-web-guidance-src | 12,730 | Apache-2.0 | Dec 7 | None published | No | Yes |
| wrong-nebula/sculta | 12,260 | GPL-3.0 | Dec 7 | v0.4.6 (Dec 7) | No | No |
| hexgrad/kokoro | 10,643 | Apache-2.0 | Aug 6, 2025 | None published | No | No |
| tradermonty/claude-trading-skills | 10,129 | MIT | Dec 6 | None published | No | Yes |
| nvdriver/nvdriver | 7,481 | MIT | Dec 7 | v0.2.0 (Dec 1) | No | No |
| n8n-io/nod | 7,055 | Apache-2.0 | Dec 7 | nod-v0.10.9 (Dec 6) | No | No |
| laravel/rust | 2,774 | MIT | Dec 6 | v0.2.0 (Dec 3) | No | No |

*Dates are Eastern Time, 2026. “Last commit” is the newest commit on the default branch (`master` for Chatterbox, `0.x` for Laravel Rust). Star counts in the videos were read days earlier, so they are lower than this live table. Supporting repo from the Laravel video: laravel/laravel-framework-benchmarking-2026 (11 stars, no licence file reported by GitHub, last commit Dec 3). GitHub reports Fish Speech’s licence as NOASSERTION because it is the custom Fish Audio Community License (version dated Oct 13, 2026). The Chatterbox open-issue figure counts issues only (295), matching the video.*

### Verdicts, risk and earlier coverage

| Repo | Category | Lang | Video’s verdict | Risk | In earlier guide? |
| --- | --- | --- | --- | --- | --- |
| Claude Trading Skills | Agent skills | Python | A screener that tells you what it could not see | Medium · money decisions | Yes (Nov 24–30 guide) |
| Plannotator | Human in the loop | TypeScript | Keeps a human on every plan | Medium · installs hooks into every agent | Yes (Nov 24–30 guide) |
| Obsidian Skills | Agent skills | Markdown skills | Your notes become something your agent can work in | Low · reads and writes your vault | **No, new** |
| Modern Web Guidance | Agent skills | TypeScript | Teaches your agent the whole platform | Low · telemetry on by default | Yes (Nov 24–30 guide) |
| Astryx | Design system | TypeScript | Rules instead of guesses | Low · UI library | Yes (Nov 17 and Nov 24 guides, Top 10 guide) |
| OpenCodeReview | Human in the loop | Go | Rails before the model | Low · sends diffs to your model provider | Yes (Sep guide, Nov 24–30 guide) |
| Nod | Agent skills and agents | TypeScript | Lives in your errands and waits for your nod | High · acts on email, calendar, browser | **No, new** |
| Stitch Skills | Agent skills | TypeScript | Teaches the agent taste | Low · needs Stitch MCP set up | Yes (Nov 24–30 guide) |
| FFmpeg Skill | Agent skills | Python | Trusts measurement over the model’s word | Medium · runs local commands on your media | Yes (Nov 24–30 guide) |
| last30days-skill | Agent skills | Python | Makes the agent know what happened this month | Medium · can read cookies and keys | Yes (Nov 24–30 guide) |
| nvdriver | Systems and CAD | Rust (kernel) | Quote the clock-matched row, not the headline | High · kernel module, opt-in overclock | **No, new** |
| Forma (now Sculta) | Systems and CAD | Rust | Pick one part to automate first | Medium · GPL-3.0, remote setup prompts | **No, new** |
| Laravel Rust | Web frameworks | Rust | Pilot it at one clear boundary | Medium · beta, breaking changes before 1.0 | **No, new** |
| Kokoro | Voice | Python | Overall pick; the free narrator | Low · quiet repo, no cloning | **No, new** |
| Chatterbox | Voice | Python | Best cloner on normal hardware, but nobody is fixing it | Medium · retired, watermark | **No, new** |
| F5-TTS | Voice | Python | Fine-tuning and research; keep weights off anything you sell | Medium · non-commercial weights, open injection report | **No, new** |
| Fish Speech | Voice | Python | The one to beat inside its licence | High · revenue cap, no hosted service | **No, new** |

## Voice scorecard

*The video’s six rounds, from [▶ 0:34](https://youtu.be/Nc2KGCpO31E?t=34). Sources are the projects’ own docs, issues and licences; the video ran no shared hands-on listening test, and most quality numbers are vendor-reported.*

| Round | Winner | Why, per the video |
| --- | --- | --- |
| Hardware ([▶ 2:36](https://youtu.be/Nc2KGCpO31E?t=156)) | Kokoro | One pip install plus espeak, streams on a plain CPU |
| Voice cloning ([▶ 5:02](https://youtu.be/Nc2KGCpO31E?t=302)) | Chatterbox | Clones from a short clip on normal hardware, MIT |
| Acting ([▶ 6:59](https://youtu.be/Nc2KGCpO31E?t=419)) | Fish Speech | Free-form tags and editing, but in Drama 3 on a 48 GB card |
| Languages ([▶ 9:02](https://youtu.be/Nc2KGCpO31E?t=542)) | Fish Speech | Over 80 languages listed; S2 Pro weights are research-licensed |
| Licence ([▶ 10:44](https://youtu.be/Nc2KGCpO31E?t=644)) | Kokoro | Apache weights and documented training data |
| Maintenance ([▶ 12:28](https://youtu.be/Nc2KGCpO31E?t=748)) | F5-TTS | 24 releases, 66 contributors, 50 open issues |

> Whichever one you pick, read its license file before you read its benchmark chart.
>
> — Full Stack, [▶ 15:40](https://youtu.be/Nc2KGCpO31E?t=940)

```mermaid
flowchart LR
  q{"What is the job?"}
  q -->|"Narrate on a laptop, sell the audio"| k["Kokoro<br/>overall pick"]
  q -->|"Clone my own voice, normal hardware"| c["Chatterbox<br/>MIT, but retired"]
  q -->|"Fine-tune a voice or language, research"| f["F5-TTS<br/>weights non-commercial"]
  q -->|"Acted multi-character audio, big NVIDIA card"| s["Fish Speech<br/>under 500K revenue, no hosting"]
```

## Claude Trading Skills · Agent skills

*A pack of Claude skills that turns a trading routine (market checks, screeners, a trade journal) into workflows. **Already covered** in the [Nov 24–30 guide](../full-stack-featured-repos-nov-24-30-2026/); this week’s update only.*

| | |
| --- | --- |
| **Repo** | [github.com/tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) |
| **Video segment** | [▶ 0:51](https://youtu.be/H9pzfhjH7Ak?t=51) (#10) |
| **Stack and license** | Python · MIT · 10,129 stars |
| **Video’s verdict** | A screener that tells you what it could not see |
| **Risk** | Medium · money decisions |

1. **Read what changed this week** — The video says commits fixed honesty: a missing close no longer becomes a zero in a score, and a plan-blocked symbol is reported instead of dropped ([▶ 0:51](https://youtu.be/H9pzfhjH7Ak?t=51)).
2. **Pick one skill, not the pack** — Follow the install steps in the earlier guide. Five starter skills run on public data; the heavier screeners use Financial Modeling Prep (the video cites 250 free requests a day, unverified).
3. **Keep the human on every trade** — It never places an order (per the video and the README).

### Common mistakes

- ✗ Treating it as a signal service. Screens and back tests guarantee nothing.
- ✗ Installing all 74 skills (video’s count, unverified). Each adds instructions your agent may act on.

### Beyond the video

- GitHub shows no releases or tags, so there is no published checksum to verify. Clone at a commit you have read.
- Read the SEC Investor.gov alert on AI and investment fraud before you trust any AI trading tool (NIST AI RMF: test before trusting).

## Obsidian Skills · Agent skills

*Obsidian’s own skills that teach an agent the vault formats: Obsidian-flavored Markdown, Bases and JSON Canvas, plus CLI, sync, clipping and templating helpers. **New to the library.***

| | |
| --- | --- |
| **Repo** | [github.com/obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) |
| **Video segment** | [▶ 5:00](https://youtu.be/H9pzfhjH7Ak?t=300) (#8) |
| **Stack and license** | Agent skills (Markdown) · MIT · 56,986 stars |
| **Video’s verdict** | Your notes become something your agent can work in, not just read |
| **Risk** | Low · reads and writes your vault |

1. **Work on a copy of a vault** — Duplicate a small vault first. The skills let an agent write wiki links, embeds, callouts, Bases and Canvas files, so you want an easy undo ([▶ 5:00](https://youtu.be/H9pzfhjH7Ak?t=300)).
2. **Install through your agent’s route** — The README lists official plugins for several agents and manual routes for others. For Claude Code: `claude plugin marketplace add obsidianmd/obsidian-skills`, then `claude plugin install obsidian@obsidian-skills`. For other hosts, the video says `npx skills add` with the repo address.
3. **Ask for one format at a time** — Try “turn this note into a Base with a filter”, then “draw this as a Canvas”. Open the result in Obsidian to confirm it renders.
4. **Be careful with the sync skill** — The video says the headless sync skill asks before a vault’s first sync, and the web clipper skill treats every page as data, never as instructions.
5. **Update with the plugin** — `claude plugin update obsidian@obsidian-skills` pulls new skills (from the README).

```bash
# Claude Code CLI, from the README
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills
```

### Common mistakes

- ✗ Pointing the agent at your only copy of a vault. A malformed Base or Canvas can break a view.
- ✗ Trusting a clipped web page. Even with the clipper’s data-only rule, review notes before agents act on them (OWASP LLM01).

### Beyond the video

- The video counts seven skills and “seven agents” with official plugins. The README lists several official plugins (Claude, ChatGPT, Cursor, Hermes, Kiro and others); the exact count of seven was not checked.
- The latest tag is 1.2.3 (Nov 25) and the last commit was Nov 26. Pin that tag instead of the moving default branch in shared setups.

## Modern Web Guidance · Agent skills

*Google Chrome’s guide index that keeps coding agents from writing legacy web code. **Already covered** in the [Nov 24–30 guide](../full-stack-featured-repos-nov-24-30-2026/).*

| | |
| --- | --- |
| **Repo** | [github.com/GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) |
| **Video segment** | [▶ 7:01](https://youtu.be/H9pzfhjH7Ak?t=421) (#7) |
| **Stack and license** | TypeScript · Apache-2.0 · 12,730 stars |
| **Video’s verdict** | If Obsidian Skills teaches a file format, this teaches a whole platform |
| **Risk** | Low · telemetry on by default |

1. **See what is new this week** — The video says the list grew from 262 to 277 features, with new WebGL performance guides ([▶ 7:01](https://youtu.be/H9pzfhjH7Ak?t=421)).
2. **Try the search before the install** — Search the local index for a pattern, as in the earlier guide, and read one short guide.
3. **Turn telemetry off** — The video says anonymous usage data is on by default, with one flag or environment variable to disable it.

### Common mistakes

- ✗ Quoting the pass rates (52% to 86% for an Anthropic agent, 54% to 93% for Google’s) as general results. They are the project’s own evals on its own tasks.

### Beyond the video

- A feature split of “144 CSS, 38 and 95 JavaScript” has a dropped word in the transcript. Check the repo before quoting it.
- Check anything it suggests against WCAG 2.2 before shipping (focus, contrast, labels).

## Astryx · Design system

*Meta’s open source design system rebuilt so people and agents use the same parts. **Already covered** in the Nov 17 and [Nov 24–30](../full-stack-featured-repos-nov-24-30-2026/) guides.*

| | |
| --- | --- |
| **Repo** | [github.com/meta/astryx](https://github.com/meta/astryx) |
| **Video segment** | [▶ 9:13](https://youtu.be/H9pzfhjH7Ak?t=553) (#6) |
| **Stack and license** | TypeScript · MIT · 35,318 stars |
| **Video’s verdict** | Three weeks in, past the hype and into the grind |
| **Risk** | Low · UI library, still beta per the video |

1. **Run `init` before you write a screen** — The video says it saves the Astryx guide into your agent’s instruction file so agents build with the same parts ([▶ 9:13](https://youtu.be/H9pzfhjH7Ak?t=553)).
2. **Use swizzle to own a component** — It ejects the component’s full source into your project.
3. **Check high-contrast and keyboard behaviour yourself** — This week’s audit work touched both, per the video.

### Common mistakes

- ✗ Treating a beta library as stable. The latest tag is v0.7.19 (Dec 4), so pin it.

### Beyond the video

- The video’s “more than 13,000 apps inside Meta” and “150+ components” are unverified here.

## OpenCodeReview · Human in the loop

*Alibaba’s AI code reviewer that puts comments on exact lines. **Already covered** in the September guide and the [Nov 24–30 guide](../full-stack-featured-repos-nov-24-30-2026/).*

| | |
| --- | --- |
| **Repo** | [github.com/alibaba/open-code-review](https://github.com/alibaba/open-code-review) |
| **Video segment** | [▶ 11:25](https://youtu.be/H9pzfhjH7Ak?t=685) (#5) |
| **Stack and license** | Go · Apache-2.0 · 58,589 stars |
| **Video’s verdict** | Rails before the model |
| **Risk** | Low · sends diffs to your model provider |

1. **Note the new pinned-snapshot behaviour** — The video says GitHub pull request reviews now run from a pinned snapshot so code cannot shift mid-review ([▶ 11:25](https://youtu.be/H9pzfhjH7Ak?t=685)).
2. **Use the earlier install steps** — The package name is `@alibaba-group/open-code-review`, as noted in the previous guide.
3. **Read the trade-off** — The video says it wins on precision with about a ninth of the tokens but finds fewer issues overall.

### Common mistakes

- ✗ Using it as the only reviewer. Fewer false alarms means fewer catches.

### Beyond the video

- The benchmark (50 repositories, 200 pull requests, 1,505 issues) is the project’s own and was not independently checked.

## Nod · Agent skills and agents

*n8n’s open source personal agent with its own computer: it prepares call briefs, drafts replies and runs errands on real websites, and asks before it acts. **New to the library.***

| | |
| --- | --- |
| **Repo** | [github.com/n8n-io/nod](https://github.com/n8n-io/nod) |
| **Video segment** | [▶ 13:36](https://youtu.be/H9pzfhjH7Ak?t=816) (#4) |
| **Stack and license** | TypeScript · Apache-2.0 · 7,055 stars |
| **Video’s verdict** | Most agents live in your editor; this one lives in your errands and waits for your nod |
| **Risk** | High · reaches Gmail, calendar, Slack, Notion and a logged-in browser |

1. **Check your platform first** — The README lists macOS 14+ and a Windows 11 preview, with a Linux install section in the docs. It calls itself a research preview ([▶ 13:36](https://youtu.be/H9pzfhjH7Ak?t=816)).
2. **Start with read-only errands** — Connect a test model and a throwaway account. Ask for a one-page call brief before anything that sends mail.
3. **Learn the approval gate** — The video says a server checks every action against your request and your rules, and anything not covered waits for your yes. Read the approvals page in the docs.
4. **Keep passwords in its vault** — The video says passwords and cards go through a vault and never reach the model.
5. **Pick a capable model** — The video says that in 240 test decisions a smaller model let eight unsafe actions through.
6. **From source** — `git clone` then the package manager start script named in the README (the transcript says “pm pm start”, probably `pnpm start`; unverified).

### Common mistakes

- ✗ Connecting your main inbox on day one. Test on a separate account.
- ✗ Reading “zero unsafe actions in 678 runs” as a guarantee. It is the vendor’s own benchmark.

### Beyond the video

- Apply OWASP’s agentic guidance: least privilege per connector, human approval for sending, deleting and paying, and a kill switch (OWASP Top 10 for Agentic Applications 2026, NIST AI RMF).
- The README shows an OpenSSF Best Practices badge. Verify the badge level on bestpractices.dev before relying on it.
- Latest tag on Dec 6 was nod-v0.10.9; 10 releases in a week means fast change, so pin and read release notes.

## Stitch Skills · Agent skills

*Google Labs’ skills for Stitch, Google’s AI design tool. **Already covered** in the [Nov 24–30 guide](../full-stack-featured-repos-nov-24-30-2026/).*

| | |
| --- | --- |
| **Repo** | [github.com/google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) |
| **Video segment** | [▶ 15:54](https://youtu.be/H9pzfhjH7Ak?t=954) (#3) |
| **Stack and license** | TypeScript · Apache-2.0 · 17,120 stars |
| **Video’s verdict** | If Modern Web Guidance teaches the platform, Stitch teaches taste |
| **Risk** | Low · needs Stitch MCP set up |

1. **Note the new extractor** — The video says the design extractor can now read a live website, capture it locally and write a design file of colours, type and spacing ([▶ 15:54](https://youtu.be/H9pzfhjH7Ak?t=954)).
2. **Set up the Stitch MCP server first** — Without it nothing works, as in the earlier guide.

### Common mistakes

- ✗ Assuming Google supports it. The video and README say it is not an officially supported Google product.

### Beyond the video

- Check generated UI against WCAG 2.2 AA. Counts such as “three plugins and 16 skills” are the video’s, unverified.

## FFmpeg Skill · Agent skills

*A local video editor for coding agents: 41 typed tools that probe media first and verify their own work. **Already covered** in the [Nov 24–30 guide](../full-stack-featured-repos-nov-24-30-2026/).*

| | |
| --- | --- |
| **Repo** | [github.com/kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) |
| **Video segment** | [▶ 18:29](https://youtu.be/H9pzfhjH7Ak?t=1109) (#2) |
| **Stack and license** | Python · MIT · 14,907 stars |
| **Video’s verdict** | Trusts the measurement over the model’s own word |
| **Risk** | Medium · runs local commands on your media |

1. **Note the release pace** — The video says 51 releases in seven days, 15 on one Saturday, all automated ([▶ 18:29](https://youtu.be/H9pzfhjH7Ak?t=1109)). The live repo is at v4.40.11 (Dec 7).
2. **Run the doctor check** — The setup command finds your agents, installs FFmpeg if missing and runs a doctor check. Test on a copy of a clip.
3. **Read the “not measured” list** — The video says every result lists what was not verified, such as framing or readable captions.

### Common mistakes

- ✗ Pinning to `latest` of a package that ships dozens of releases a week.

### Beyond the video

- “92 of 92 verification steps” and “F1 0.97” are the author’s numbers and were not re-run.

## last30days-skill · Agent skills

*A research skill that searches Reddit, X, YouTube, Hacker News and prediction markets and writes one brief. **Already covered** in the [Nov 24–30 guide](../full-stack-featured-repos-nov-24-30-2026/).*

| | |
| --- | --- |
| **Repo** | [github.com/mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) |
| **Video segment** | [▶ 20:58](https://youtu.be/H9pzfhjH7Ak?t=1258) (#1) |
| **Stack and license** | Python · MIT · 81,742 stars |
| **Video’s verdict** | Every other skill makes your agent do something; this one makes it know what happened this month |
| **Risk** | Medium · can read browser cookies and keys |

1. **Know what changed** — The video says one release carried 21 security fixes from a single contributor: safer cookie handling, forged-request guards, injection checks on subprocesses and locked-down webhooks ([▶ 20:58](https://youtu.be/H9pzfhjH7Ak?t=1258)).
2. **Start with zero-setup sources** — The video says Reddit, Hacker News, Polymarket and GitHub need no setup.
3. **Install one way** — `npx skills add` with the repo name and `-g` for global, per the video. Read the skill first.

### Common mistakes

- ✗ Running the setup wizard that unlocks X and YouTube on a machine with a signed-in personal browser.

### Beyond the video

- The tool can read cookies and keys, so use a separate browser profile and least-privilege API keys (OWASP Secrets Management).
- TikTok and Instagram go through a paid service after 10,000 free calls (video, unverified).

## Plannotator · Human in the loop

*A local review desk where you mark up agent plans and code before they act. **Already covered** in the [Nov 24–30 guide](../full-stack-featured-repos-nov-24-30-2026/).*

| | |
| --- | --- |
| **Repo** | [github.com/backnotprop/plannotator](https://github.com/backnotprop/plannotator) |
| **Video segment** | [▶ 2:49](https://youtu.be/H9pzfhjH7Ak?t=169) (#9) |
| **Stack and license** | TypeScript · Apache-2.0 · 16,806 stars |
| **Video’s verdict** | If the trading skills keep a human on every trade, this keeps a human on every plan |
| **Risk** | Medium · installs hooks into every agent it finds |

1. **See the new inbox model** — The video says the inbox collects messages, questions and reviews from several agents, and an agent no longer waits while you decide ([▶ 2:49](https://youtu.be/H9pzfhjH7Ak?t=169)).
2. **Install the safe way** — The video says install is one curl line. Download and read it first, then use `--minimum` to skip every hook.
3. **Share carefully** — The video says big shared plans are encrypted and expire after seven days (unverified).

### Common mistakes

- ✗ Running the curl line on a machine with many agents installed. It wires hooks for each.

### Beyond the video

- Prefer `--verify-attestation` where offered (SLSA, GitHub artifact attestations). Live release is v0.29.22 (Dec 7).

## nvdriver · Systems, hardware and CAD

*An open source Rust Linux kernel driver for NVIDIA GPUs that works with the stock CUDA userspace, and opt-in V100 memory overclocking. **New to the library.** Moved from QuixiAI/nvdriver to nvdriver/nvdriver since the video; GitHub redirects the old URL.*

| | |
| --- | --- |
| **Repo** | [github.com/nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) (video link: [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver)) |
| **Video segment** | [▶ 1:20](https://youtu.be/YGc2ivcyjQo?t=80) (traffic behind a terabyte) |
| **Stack and license** | Rust, `#![no_std]`, with a C shim · MIT · 7,481 stars · created Nov 27 |
| **Video’s verdict** | Quote the clock-matched row, not the headline; put your own prompt length on the same page |
| **Risk** | High · out-of-tree kernel module, opt-in overclock, brand-new project |

1. **Find your board in the support matrix first** — The README’s support matrix and the video’s Titan X example both show that “supported” differs by chip ([▶ 10:49](https://youtu.be/YGc2ivcyjQo?t=649)). A tester’s Maxwell Titan X report is open as [issue #24](https://github.com/nvdriver/nvdriver/issues/24): the module binds, but engine bring-up reports unavailable.
2. **Read the benchmark code before the headline** — Triad does `a = b + s·c` on 32-bit values: two reads and one write, 12 bytes per element. The video says the script uses 64 × 1,048,576 elements, so one pass moves 805,306,368 bytes (768 MiB, matching the README label). *My arithmetic:* at 1,040.75 GB/s one pass takes about 0.77 ms, at 821.85 GB/s about 0.98 ms ([▶ 1:20](https://youtu.be/YGc2ivcyjQo?t=80)).
3. **Restore the middle column** — The pinned parity document has three columns: proprietary driver at 877.5 MHz memory (821.85 GB/s Triad), nvdriver at the same memory clock (831.78 GB/s), and nvdriver default with 1,107 MHz memory plus higher GPC, crossbar and system clocks (1,040.75 GB/s). Same-clock, the gap is about 1%. The jump comes from the clocks ([▶ 3:12](https://youtu.be/YGc2ivcyjQo?t=192)).
4. **Follow one prompt through both jobs** — In the same table, `llama.cpp` prompt processing (pp512) goes from 31,067 to 35,162 tokens/s (+13.2%), while token generation (tg128, a 135M-parameter model) goes from 516.84 to 498.70 tokens/s. Both are true at once ([▶ 5:01](https://youtu.be/YGc2ivcyjQo?t=301)).
5. **Read the stopwatch before comparing rows** — Different rows count different work: copy counts reads and writes, host-to-device counts the payload once, and CUDA-graph replay times a whole batch of 50 launches. Lower is better for time rows ([▶ 7:32](https://youtu.be/YGc2ivcyjQo?t=452)).
6. **Do not add up eight cards without reading the label** — “8.33 TB/s” is the sum of eight local-memory tests. The all-reduce row (bus bandwidth 59.71 GB/s, max error 0.0 in the README) is the one that speaks to multi-GPU training ([▶ 9:03](https://youtu.be/YGc2ivcyjQo?t=543)).
7. **Only then consider trying it** — On a spare machine with a V100, follow the project’s `docs/INSTALL.md` (distro steps, Secure Boot signing, rollback). Keep the default 877.5 MHz memory clock until you have measured your own workload.

```bash
# Read, don't run blindly. From the README: the installer writes /etc/modprobe.d/nvdriver.conf,
# udev rules, and handles Secure Boot MOK signing. ./uninstall.sh reverses it.
git clone --depth 1 https://github.com/nvdriver/nvdriver && less nvdriver/install.sh nvdriver/docs/INSTALL.md
```

### Common mistakes

- ✗ Quoting “26.8%” and “26.6%” as two results. The README and the pinned parity table round the same Triad gain differently; quote “about a quarter” and link the row ([▶ 3:12](https://youtu.be/YGc2ivcyjQo?t=192)).
- ✗ Reading the 135M-parameter generation row as a forecast for a large model.
- ✗ Running it on the only GPU in a production host.

### Beyond the video

- **Kernel and boot risk.** An out-of-tree module taints the kernel and complicates support (Linux kernel docs on tainted kernels); with Secure Boot you must sign it (kernel module signing docs). Test in a VM or on a spare box with a rollback path.
- **Overclock risk.** The pinned parity document says two of eight V100s hit hardware errors at 1,425 MHz GPC on boot voltage, so the project defaults to 1,290 MHz. The video’s “two of eight boards” claim matches it.
- **Provenance and legal.** The README says the V100 memory unlock builds on third-party hardware work and the installer extracts firmware from NVIDIA’s own driver package. The README calls the driver “clean-room”; this guide did not verify that claim or assess NVIDIA’s licence terms for that firmware.
- **Bus factor.** The README says the maintainer is seeking co-maintainers. The repo is days old, so treat it as experimental.

## Forma (now Sculta) · Systems, hardware and CAD

*A pure-Rust headless 3D modeling engine for agents: a pipe-style script becomes a mesh, a drawing and a render, with strict mesh checks and an MCP session. **New to the library.** Renamed from Forma to Sculta on Dec 7 (today), after the video.*

| | |
| --- | --- |
| **Repo** | [github.com/wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) (video link: `wrong-nebula/forma`, redirects) |
| **Video segment** | [▶ 1:15](https://youtu.be/SpMLPGA4xyA?t=75) (cut the flange) |
| **Stack and license** | Rust, WASM, npm · **GPL-3.0** (per GitHub today) · 12,260 stars · created Dec 2 |
| **Video’s verdict** | Use it when an app or agent needs repeatable solids; keep Blender for scene and animation work |
| **Risk** | Medium · GPL copyleft, remote setup prompts, very new |

1. **Run the published flange** — The README quickstart is one `npx` command with a heredoc script: a 4 × 2 × 0.4 box, a bore cut with a cylinder, four bolt holes from one cutter at four positions, then a section. Read the script before piping it in ([▶ 1:15](https://youtu.be/SpMLPGA4xyA?t=75)).
2. **Keep the cutter taller than the plate** — A cylinder shorter than the plate makes a different cavity, because a Boolean cut keeps whatever lies outside the cutter ([▶ 1:15](https://youtu.be/SpMLPGA4xyA?t=75)).
3. **Prove what the preview shows** — Use `--strict` and read the report. Watertight means no boundary edges (an edge with one face) and no non-manifold edges (many faces). Then ask for a section at mid-height and count loops: one outer loop plus one per through-hole ([▶ 3:27](https://youtu.be/SpMLPGA4xyA?t=207)).
4. **Use a second acceptance test** — A bolt hole in the wrong place can still pass every mesh check, so compare one dimension against the drawing or section.
5. **Turn a box into an enclosure** — Bevel the vertical edges first, then shell the box, because the exterior rounding must exist before the shell makes the interior ([▶ 5:09](https://youtu.be/SpMLPGA4xyA?t=309)).
6. **Let an agent try a change** — The MCP server talks over stdin and stdout, snapshots the scene before each edit and restores it if evaluation or the strict check fails. Save a named checkpoint before a deliberate experiment ([▶ 6:39](https://youtu.be/SpMLPGA4xyA?t=399)).
7. **Declare units, then export** — The video says the default is metres, so a millimetre part must declare millimetres. GLB is converted to metres Y-up, STL carries no unit, 3MF and STEP carry the declared unit (the README now agrees) ([▶ 8:26](https://youtu.be/SpMLPGA4xyA?t=506)).
8. **Pick one part to automate first** — A flange with known bolt spacing, change one dimension, and check it reaches the receiving tool ([▶ 12:18](https://youtu.be/SpMLPGA4xyA?t=738)).

```bash
# From the README (now named sculta-3d on npm). Pin a version once you pick one.
npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg < flange.pipe
```

### Common mistakes

- ✗ Sending a model in metres to a printer that assumes millimetres. The preview camera hides unit errors ([▶ 8:26](https://youtu.be/SpMLPGA4xyA?t=506)).
- ✗ Using the aggregate pass-rate headline to decide. The video says the report’s displayed fractions and percentages disagree and one provider stopped after a single paired task ([▶ 10:27](https://youtu.be/SpMLPGA4xyA?t=627)); read the rows that resemble your parts.
- ✗ Expecting analytic CAD surfaces from every export. The video says its STEP export is faceted; the README today says it lifts analytic surfaces and was verified against OpenCASCADE. The tool changed since the video, so test your own handoff.

### Beyond the video

- **Name and numbers changed.** The README now says ~77× to 89× faster cold start (1,306.8 ms for headless Blender vs 15.3 ms), 3.49× fewer tokens and a 79.1% vs 95.5–100% pass rate. The video quoted about 1.3 s vs just under 17 ms (about 77×), and 3.5× fewer tokens. These are the maintainers’ own benchmarks.
- **Licence.** GPL-3.0 is strong copyleft. If you embed or distribute it in a product, get licence advice. This guide did not check what the licence was at the time of the video.
- **Remote setup prompt.** The README suggests pasting a prompt that tells your agent to `curl` a runbook and “read all of it, and set up Sculta for me”. That is the remote-instructions pattern OWASP LLM01 warns about. Read `docs/agent-setup.md` yourself first.
- **Supply chain.** `npx` runs the npm package at install time. Pin a version and check provenance (npm provenance).

## Laravel Rust · Web frameworks

*Laravel’s new beta full-stack web framework for Rust (Axum and Tokio underneath, Inertia with React). The repo is the application starter. **New to the library.***

| | |
| --- | --- |
| **Repo** | [github.com/laravel/rust](https://github.com/laravel/rust) · benchmark source: [laravel-framework-benchmarking-2026](https://github.com/laravel/laravel-framework-benchmarking-2026) |
| **Video segment** | [▶ 1:35](https://youtu.be/tL4s-aLlJdE?t=95) (first request into React) |
| **Stack and license** | Rust · MIT · 2,774 stars · default branch `0.x` |
| **Video’s verdict** | Pilot it at one clear boundary; keep a PHP app that meets its targets |
| **Risk** | Medium · docs say releases before 1.0 may break |

1. **Install the prerequisites** — The docs ask for Rust 1.99 or later, Node.js and Git. Install Rust from rustup.rs ([▶ 3:46](https://youtu.be/tL4s-aLlJdE?t=226)).
2. **Install the Laravel CLI, after reading it** — The docs give a `curl -fsSL https://laravel.com/install.sh | sh` one-liner. Download and read the script first. Then open a new terminal and run `laravel --version`; if it does not start with “Laravel CLI”, an older installer such as Herd or Composer is ahead on your `PATH` (the video’s warning, confirmed by the docs).
3. **Create the app** — `laravel new example-app` and choose Rust (or pass `--rust`). The CLI downloads the skeleton, creates `.env` with an `APP_KEY`, installs the frontend and compiles.
4. **Set the database, then migrate** — The default is PostgreSQL. For SQLite or MySQL, switch the `database-*` feature in `Cargo.toml` and set `DATABASE_URL` in `.env`. Then `laravel migrate` creates the users, sessions and queue tables.
5. **Run everything together** — `laravel dev` starts the app, a queue worker and the Vite dev server, then open http://127.0.0.1:8000. Use `laravel route:list` to see registered routes.
6. **Trace one request** — The web route hands the Inertia `welcome` page a version prop and React renders it; the API route returns plain JSON. Keep page data in the handler while it belongs to that page; add an API only when another client needs it ([▶ 1:35](https://youtu.be/tL4s-aLlJdE?t=95)).
7. **Move slow work off the request** — A job on the queue lets a worker send the email. Plan for retries: the worker may run a job twice, so give external side effects an idempotency key ([▶ 6:01](https://youtu.be/tL4s-aLlJdE?t=361)).
8. **Read the benchmark before believing it** — See the table below, then run one route that uses your database and background jobs on your own hardware ([▶ 8:00](https://youtu.be/tL4s-aLlJdE?t=480), [▶ 12:37](https://youtu.be/tL4s-aLlJdE?t=757)).

| Laravel’s published numbers (verified on laravel.com) | Laravel Rust | Laravel PHP |
| --- | --- | --- |
| Best clean 10-second window, ramp test (req/s) | 1,774 | 97 |
| Steady 50 req/s: median latency / peak CPU sample | 62 ms / 4.2% | 78 ms / 52.4% |
| Median cold cloud build | 3 min 1 s | 27 s |
| Median restore after sleep | 154 ms | 712 ms |

*Other frameworks in the same ramp: Rocket 1,623, Beego 1,596, Laravel Go 1,294, Rails 253, Django 183. 1,774 ÷ 97 ≈ 18.3×, which is the headline. The blog says it was edited on Dec 3 to add Laravel Go.*

### Common mistakes

- ✗ Reading “18×” as “your pages feel 18× faster”. It is throughput under a ramp with the edge cache bypassed; at 50 req/s the median gap is 62 vs 78 ms ([▶ 8:00](https://youtu.be/tL4s-aLlJdE?t=480)).
- ✗ Committing `.env`. It holds `APP_KEY` and database credentials.
- ✗ Assuming a queued job runs once.

### Beyond the video

- **Vendor benchmark.** Laravel ran and published it, on Laravel Cloud with one vCPU and 4 GB per app (per the video, not re-checked). Read the methodology on the blog and rerun on your workload.
- **Secrets.** Keep config and secrets in the environment, not in git (Twelve-Factor config, OWASP Secrets Management). Rotate `APP_KEY` with the key rotation guide in the docs.
- **Mass assignment.** The video says typed inputs declare which fields they fill, so a surprise field cannot be assigned. Confirm this in your own code against the OWASP Mass Assignment Cheat Sheet.
- **Idempotency.** A saved workflow step helps resume, but it cannot undo an external action. The IETF Idempotency-Key header draft is a common pattern (it is a draft, not a final standard).
- **Beta.** The docs say releases before 1.0 may include breaking changes. Pin the version.

## Kokoro · Voice

*An 82-million-parameter open-weight text-to-speech model with Apache-licensed weights and 54 stock voices. **New to the library.***

| | |
| --- | --- |
| **Repo** | [github.com/hexgrad/kokoro](https://github.com/hexgrad/kokoro) |
| **Video segment** | [▶ 0:34](https://youtu.be/Nc2KGCpO31E?t=34) (contenders) |
| **Stack and license** | Python · Apache-2.0 · 10,643 stars · last commit Aug 6, 2025 |
| **Video’s verdict** | Overall pick: runs on what you own and the licence has no catch |
| **Risk** | Low · gone quiet, no cloning |

1. **Install the package and espeak** — `pip install kokoro` plus the `espeak-ng` system package. The README uses both ([▶ 2:36](https://youtu.be/Nc2KGCpO31E?t=156)).
2. **Pick a stock voice** — There is no cloning: the model card says decoder only, no encoder release ([▶ 5:02](https://youtu.be/Nc2KGCpO31E?t=302)). Choose from the voice list.
3. **Add language packs only if needed** — Japanese needs `misaki[ja]` and Mandarin `misaki[zh]` per the README ([▶ 9:02](https://youtu.be/Nc2KGCpO31E?t=542)).
4. **Watch memory on long batches** — The video cites an open issue about memory not dropping after generation (unverified).
5. **Check the licence line** — Weights are Apache 2.0 per the model card. The video adds that part of the training data is synthetic audio from closed providers; read the model card’s data note ([▶ 10:44](https://youtu.be/Nc2KGCpO31E?t=644)).

```bash
python -m venv .venv && . .venv/bin/activate
pip install kokoro soundfile      # also: apt install espeak-ng
```

### Common mistakes

- ✗ Expecting emotion from punctuation or SSML. The video cites open requests for both ([▶ 6:59](https://youtu.be/Nc2KGCpO31E?t=419)).
- ✗ Trusting any site with “Kokoro” in its domain. The model card warns that none are the project.

### Beyond the video

- Verified live: no release ever, last commit Aug 6, 2025, 187 open issues (video said 186). A small model needs few updates, but nobody is patching security issues, so pin the dependency versions.
- If you publish synthetic voices, label them (EU AI Act Article 50 covers disclosure of AI-generated or manipulated audio, including deep fakes).

## Chatterbox · Voice

*Resemble AI’s voice-cloning text-to-speech family (MIT). **New to the library.** Retired research as of August 2026.*

| | |
| --- | --- |
| **Repo** | [github.com/resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox) |
| **Video segment** | [▶ 5:02](https://youtu.be/Nc2KGCpO31E?t=302) (voice cloning) |
| **Stack and license** | Python · MIT · 28,543 stars · last commit Nov 4 |
| **Video’s verdict** | Best for cloning your own voice on normal hardware today, under MIT, knowing nobody is fixing it |
| **Risk** | Medium · no fixes, watermark, no training code |

1. **Read the retirement banner** — The README says “As of August 2026, Chatterbox is retired research and is no longer maintained”, with the code kept as an archive under MIT ([▶ 12:28](https://youtu.be/Nc2KGCpO31E?t=748)).
2. **Install and test on a copy** — `pip install chatterbox-tts`. It was developed and tested on Python 3.11 and Debian 11 per the README ([▶ 2:36](https://youtu.be/Nc2KGCpO31E?t=156)).
3. **Clone from a short clip** — Use a clean reference you own the rights to ([▶ 5:02](https://youtu.be/Nc2KGCpO31E?t=302)).
4. **Try the tags** — Turbo takes tags such as laugh and chuckle in the text. The original has an exaggeration dial; the video says high exaggeration speeds speech up, so lower the second dial ([▶ 6:59](https://youtu.be/Nc2KGCpO31E?t=419)).
5. **Plan for the watermark** — Every file carries a Perth watermark (README), so generated audio can be flagged.

```bash
python3.11 -m venv .venv && . .venv/bin/activate
pip install chatterbox-tts
```

### Common mistakes

- ✗ Building a product on a retired codebase without a fork plan. The video notes the training code never shipped, so a fork can patch bugs but not retrain.
- ✗ Treating the vendor’s Podonos result (42% vs 14%) as independent. It is a vendor-run test, as the video itself says ([▶ 5:02](https://youtu.be/Nc2KGCpO31E?t=302)).

### Beyond the video

- Verified live: one release ever (v0.1.2, Jun 2025), 295 open issues, MIT, not flagged archived.
- Only clone voices with consent. The FCC has said AI-generated voices in robocalls are illegal, and EU AI Act Article 50 covers disclosure of synthetic audio.
- Support for new GPUs (the video mentions RTX 50 series) is unverified.

## F5-TTS · Voice

*A research-born zero-shot voice cloner and fine-tuning toolkit. MIT code, non-commercial weights. **New to the library.***

| | |
| --- | --- |
| **Repo** | [github.com/SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) |
| **Video segment** | [▶ 12:28](https://youtu.be/Nc2KGCpO31E?t=748) (maintenance) |
| **Stack and license** | Python · MIT code, CC-BY-NC pre-trained weights · 15,733 stars · v1.2.0 Nov 26 |
| **Video’s verdict** | Best for fine-tuning a voice or language for research; keep the weights off anything you sell |
| **Risk** | Medium · non-commercial weights, open command-injection report |

1. **Match PyTorch to your card first** — The README has separate recipes for NVIDIA CUDA, AMD ROCm, Intel XPU and Apple. Then `pip install f5-tts` ([▶ 2:36](https://youtu.be/Nc2KGCpO31E?t=156)).
2. **Give it the transcript of your clip** — Without it a speech recogniser loads and uses extra GPU memory ([▶ 5:02](https://youtu.be/Nc2KGCpO31E?t=302)).
3. **Leave a second of silence at the end of the clip** — The video says this avoids a clipped word. One generation tops out at 30 seconds including the prompt ([▶ 5:02](https://youtu.be/Nc2KGCpO31E?t=302)).
4. **Write words in lowercase** — The video says uppercase is read letter by letter ([▶ 9:02](https://youtu.be/Nc2KGCpO31E?t=542)).
5. **Check the weights licence** — The README: code is MIT, “pre-trained models are licensed under the CC-BY-NC license” because of the Emilia training data ([▶ 10:44](https://youtu.be/Nc2KGCpO31E?t=644)).

### Common mistakes

- ✗ Shipping the base weights in a paid product. Each community fine-tune has its own licence, so check it.
- ✗ Expecting tags or pauses. The video says it gives the least acting control of the four ([▶ 6:59](https://youtu.be/Nc2KGCpO31E?t=419)).

### Beyond the video

- Verified live: 24 releases, 66 contributors, 50 open issues. The video says a command-injection report in the fine-tuning web app has been open since July. This guide did not verify the report; treat it as a reason not to expose that web app (CWE-78).
- The 0.0394 vs 0.12 real-time-factor discrepancy and the maintainer’s 16-vs-32-steps explanation come from the video ([▶ 2:36](https://youtu.be/Nc2KGCpO31E?t=156)) and were not re-measured.

## Fish Speech · Voice

*Fish Audio’s expressive text-to-speech: S2 Pro and the newer Drama 3, with free-form emotion tags and multi-speaker scripts. **New to the library.***

| | |
| --- | --- |
| **Repo** | [github.com/fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) |
| **Video segment** | [▶ 6:59](https://youtu.be/Nc2KGCpO31E?t=419) (acting) |
| **Stack and license** | Python · Fish Audio Community License (GitHub: NOASSERTION) · 34,058 stars |
| **Video’s verdict** | A small studio with a big NVIDIA card making acted, multi-character audio, inside the licence |
| **Risk** | High · revenue cap, no hosted service, 48 GB GPU for the best model |

1. **Check your hardware** — The install page says Drama 3 needs at least 48 GB of GPU memory (FP8) and is NVIDIA-only, with no CPU, Apple or AMD. S2 Pro needs at least 24 GB, with a CPU mode ([▶ 2:36](https://youtu.be/Nc2KGCpO31E?t=156)).
2. **Read the licence before you start** — The Community License (version dated Oct 13, 2026) allows research and non-commercial use free; commercial use only while your annual revenue is below USD 500,000; no hosted service (API, SDK or website whose main purpose is TTS or cloning) without a separate licence ([▶ 10:44](https://youtu.be/Nc2KGCpO31E?t=644)).
3. **Note the client rule** — If you deploy or install the software for a client, the client’s revenue must also be below the threshold. Delivering only audio you generate yourself does not trigger that rule, per the licence text.
4. **Use 10 to 30 seconds of reference audio** — And multi-speaker scripts, per the video ([▶ 5:02](https://youtu.be/Nc2KGCpO31E?t=302)).
5. **Direct the take** — Free-form tags such as whisper or angry, and Drama 3 edit-as-text ([▶ 6:59](https://youtu.be/Nc2KGCpO31E?t=419)).
6. **Treat S2 Pro weights as research-only** — The README says they remain under the Fish Audio Research License.

### Common mistakes

- ✗ Reading the 0.99% English error rate and the 81.88% win rate as neutral. They are Fish’s own reports.
- ✗ Offering it as a service. A Hugging Face demo that is not monetised is an exception in the licence, but an API is not.

### Beyond the video

- Verified live: last release v1.5.1 (May 2025), 104 contributors, five open issues, last commit Oct 29. The video’s “updated its licence in October” matches the Oct 13 date.
- The licence forbids cloning a real person without consent and training another voice model on the output (per the video; read Section IV of the licence).
- This is not legal advice. Have the licence reviewed before commercial use.

## Where the videos depart from best practice

| Video says | Best practice | Repo |
| --- | --- | --- |
| Install is one curl line | Download the script, read it, then run it. Use `--verify-attestation` where offered | Plannotator, Laravel CLI |
| `npx skills add` and you’re done | Read `SKILL.md` and scripts first. Skills are instructions your agent will obey (OWASP LLM01) | Skill packs, Obsidian Skills, last30days |
| Quote the Triad headline (about 27%) | Quote the clock-matched row and say the clocks changed. Keep default memory clocks until you measure your own load | nvdriver |
| Try the driver on the spare board | Treat any out-of-tree kernel module as a tainted-kernel risk; use a VM or spare host with rollback | nvdriver |
| 18× throughput | A vendor benchmark of a read-only API with a bypassed cache. Rerun on your workload | Laravel Rust |
| “Keep the .env out of git” | Also use a secret store and rotate `APP_KEY` (OWASP Secrets Management, Twelve-Factor) | Laravel Rust |
| Forma defaults to metres, STL has no unit | Declare units in the script and verify the dimension in the receiving tool | Forma / Sculta |
| Forma’s STEP export is faceted | Not true of the README today (it describes analytic surfaces); test your own CAD handoff | Forma / Sculta |
| Pick Chatterbox for cloning on normal hardware | Fine for tests; for a product, the retired codebase has no fixes. Get consent for every voice | Chatterbox |
| Fish Speech is “the one to beat inside its licence” | Have the licence reviewed; the client-revenue rule and the hosted-service ban catch many studios | Fish Speech |
| Kokoro has “no catch” | No cloning, thin languages and no commits since Aug 2025; pin versions | Kokoro |
| Weights are free to download | Free to download is not free to monetise: F5-TTS weights are CC-BY-NC | F5-TTS |

## Standards and sources

*Each link was checked on Dec 7, 2026 (HTTP 200) unless marked.*

| Standard or guidance | Applies to | What to do |
| --- | --- | --- |
| OWASP Top 10 for LLM Applications (LLM01, LLM02, LLM06) | Skills, Nod, Sculta setup prompt | Treat repo and web content as untrusted, protect secrets, limit agency |
| OWASP Top 10 for Agentic Applications 2026 | Nod, Plannotator, coding agents | Real approval gates, least privilege for tools |
| MCP Security Best Practices | Stitch, FFmpeg Skill, Sculta MCP | Scope MCP servers, review tool lists, avoid token passthrough |
| OpenSSF Scorecard / SLSA / NIST SSDF SP 800-218 | All 17 | Check repo health and provenance, pin versions |
| npm provenance / GitHub artifact attestations | npm CLIs, Plannotator, Sculta | Prefer packages with verifiable build provenance |
| Linux kernel module signing and tainted kernels | nvdriver | Sign modules for Secure Boot, expect a tainted kernel |
| OWASP Secrets Management, Twelve-Factor config | Laravel Rust, last30days | Keep secrets out of git, rotate, least privilege |
| OWASP Mass Assignment Cheat Sheet | Laravel Rust | Allow-list the fields a request may set |
| IETF Idempotency-Key header (draft) | Laravel Rust queues | Make retried side effects safe |
| glTF 2.0 specification | Sculta | GLB uses metres and a Y-up axis |
| SPDX license list | Fish Speech, F5-TTS, Sculta | Record the licence identifier; custom licences need review |
| EU AI Act Article 50, FCC AI-voice robocall ruling | All voice models | Disclose synthetic audio; get consent for cloned voices |
| NIST AI Risk Management Framework | Nod, trading skills | Map risks, test before trusting, keep a kill switch |
| WCAG 2.2 | Stitch, Astryx, Modern Web Guidance | Test generated UI for accessibility |
| CWE-78 OS command injection | F5-TTS fine-tuning web app (reported) | Don’t expose it; validate input |

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — genai.owasp.org
- [OWASP Top 10 for Agentic Applications for 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — genai.owasp.org
- [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices) — modelcontextprotocol.io
- [OpenSSF Scorecard](https://scorecard.dev/) — scorecard.dev
- [SLSA](https://slsa.dev/) — slsa.dev
- [NIST SSDF SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final) — csrc.nist.gov(HTTP 503 to curl on Dec 7; last verified Nov 30)
- [npm provenance statements](https://docs.npmjs.com/generating-provenance-statements) — docs.npmjs.com
- [GitHub artifact attestations](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance-for-builds) — docs.github.com
- [Linux kernel: module signing](https://docs.kernel.org/admin-guide/module-signing.html) — docs.kernel.org
- [Linux kernel: tainted kernels](https://docs.kernel.org/admin-guide/tainted-kernels.html) — docs.kernel.org
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — owasp.org
- [The Twelve-Factor App: Config](https://12factor.net/config) — 12factor.net
- [OWASP Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) — owasp.org
- [IETF draft: The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) — ietf.org (draft)
- [glTF 2.0 specification](https://www.khronos.org/registry/glTF/specs/2.0/glTF-2.0.html) — khronos.org
- [SPDX License List](https://spdx.org/licenses/) — spdx.org
- [EU AI Act, Article 50](https://artificialintelligenceact.eu/article/50/) — artificialintelligenceact.eu (unofficial text of the Act)
- [FCC: AI-generated voices in robocalls are illegal](https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal) — fcc.gov
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — nist.gov
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) — w3.org
- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html) — cwe.mitre.org
- [Laravel Rust installation docs](https://laravel.com/rust/docs/installation) — laravel.com
- [Laravel Rust benchmark post](https://laravel.com/blog/laravel-rust-benchmark) — laravel.com
- [nvdriver parity and unlocks (pinned commit)](https://github.com/nvdriver/nvdriver/blob/faf69d527585e6e98b866774df315481265a6566/docs/PARITY_AND_UNLOCKS.md) — github.com
- [Fish Speech install requirements](https://speech.fish.audio/install/) — speech.fish.audio
- [Kokoro-82M model card](https://huggingface.co/hexgrad/Kokoro-82M) — huggingface.co
- [ElevenLabs pricing](https://elevenlabs.io/pricing) — elevenlabs.io (Creator $22/month includes Professional Voice Cloning; Starter $6/month includes a commercial licence, as read on Dec 7)

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `laravel --version` doesn’t start with “Laravel CLI” | Herd or the old Composer installer is first on `PATH` | Move `~/.laravel/bin` ahead, open a new terminal, check `which -a laravel` |
| `laravel migrate` can’t connect | Default is local PostgreSQL named `laravel` | Start PostgreSQL, or switch the Cargo feature and `DATABASE_URL` to SQLite |
| Laravel Rust routes list fails | The CLI compiles first, so a build error appears before routes | Fix the build error, rerun `laravel route:list` |
| nvdriver binds but CUDA is unavailable | Chip family only partly supported | Check the support matrix and issue #24; revert with `./uninstall.sh` |
| nvdriver module won’t load with Secure Boot | Unsigned out-of-tree module | Sign it (MOK) per `docs/INSTALL.md`, or test with Secure Boot off in a VM |
| GPU errors after raising clocks | Board can’t hold the higher GPC clock at boot voltage | Return to default clocks (the project’s own default is 1,290 MHz GPC) |
| Sculta output is the wrong size in another tool | Unit mismatch | Declare units in the script; STL has no unit field |
| Sculta strict check fails | Open boundary or non-manifold edge | Read the report’s edge counts; make the cutter extend past both faces |
| Sculta MCP edit disappeared | Strict mode rejected it and the scene was restored | Read the error, retry from the restored state |
| Kokoro Japanese or Mandarin fails | Extra language package missing | Install `misaki[ja]` or `misaki[zh]` |
| Kokoro memory grows in a long batch | Reported open issue | Restart the process between batches |
| F5-TTS cuts the last word | No trailing silence in the reference clip | Add about one second of silence |
| F5-TTS reads words letter by letter | Uppercase text | Write in lowercase |
| Chatterbox won’t install on a new GPU | Tested only on one Python and Linux combo | Use Python 3.11 in a venv; there are no fixes coming |
| Fish Speech won’t start | Not enough GPU memory, or non-NVIDIA | Drama 3 needs 48 GB NVIDIA; try S2 Pro |
| Obsidian skill output won’t open | Malformed Base or Canvas | Restore the vault copy; re-ask for one format at a time |
| Nod asks for approval constantly | Rules don’t cover the action | Add narrow rules; keep sending and paying gated |

## Final checklist

*Nothing done yet, as of Dec 7, 2026.*

- [ ] Pick one repo per category to try, not all 17 *(Low-risk starts: Kokoro on a laptop, Modern Web Guidance search, the Laravel docs walkthrough)*
- [ ] Confirm the repo isn’t archived and check its licence and Security tab *(All 17 pass the archive check as of Dec 7; Chatterbox is retired by its own README)*
- [ ] Read any curl | sh, npx, plugin or “paste this prompt” installer before running it
- [ ] Read each skill’s `SKILL.md` and scripts before installing
- [ ] Use a scratch repo, container or VM for agents and for anything touching your vault, inbox or GPU
- [ ] Test nvdriver only on a spare machine with a rollback path; keep default clocks
- [ ] Declare units in every Sculta script and check one dimension in the receiving tool
- [ ] Time one real route with database and queue on Laravel Rust before comparing to PHP
- [ ] Read the licence file of any TTS model before shipping audio; get consent for cloned voices
- [ ] Label synthetic audio you publish
- [ ] Pin exact versions and save lockfiles
- [ ] Turn off telemetry where offered (Modern Web Guidance)
- [ ] Treat trading-skill outputs as research, not advice

## Caveats and unverified claims

- **Transcripts.** YouTube blocked yt-dlp from the box (“Sign in to confirm you’re not a bot”), so upload dates came from the channel’s public RSS feed (UTC timestamps converted to Eastern) and transcripts from a public page-fetch service. The transcripts have no per-line timestamps, so links point to chapter starts from the video descriptions and step times are approximate. Durations are from the task brief and were not re-measured with yt-dlp.
- **Verified live on Dec 7:** stars, licences, last commits, releases, archive status and renames for all 17 repos plus the benchmark repo; Laravel’s benchmark table (1,774 vs 97, 62 vs 78 ms, 4.2% vs 52.4% CPU, 3 min 1 s vs 27 s builds, 154 vs 712 ms restore); nvdriver’s pinned parity table (821.85, 831.78, 1,040.75 GB/s; pp512 and tg128 rows; two of eight boards erroring at 1,425 MHz) and issue #24; Chatterbox’s retirement banner, one release and 295 open issues; F5-TTS weights licence, 24 releases, 66 contributors and 50 open issues; Fish Speech licence terms, hardware requirements and five open issues; Kokoro’s no-release and no-commit-since-Aug-2025 status and 187 open issues; ElevenLabs list prices.
- **Not verified:** weekly star gains and totals in the Top 10 video; counts of skills, components and releases (74 trading skills, 16 Stitch skills, 41 FFmpeg tools, 51 releases in a week, “13,000 apps” at Meta, 277 web-guidance features); all benchmark and eval figures from vendors (Modern Web Guidance pass rates, OpenCodeReview precision and one-ninth tokens, Nod’s 98% of 226 errands and 678 runs, FFmpeg Skill’s 92 of 92 and F1 0.97, Fish’s 0.99% error rate and 81.88% win rate, Resemble’s Podonos test, Sculta’s pass rates); F5-TTS real-time-factor figures; the open Kokoro memory and F5-TTS command-injection issues; the Chatterbox RTX 50 support thread; the Nod install-from-source command.
- **Video versus today.** Forma was renamed Sculta on Dec 7 (after the video), and its README numbers moved (about 15 ms vs about 17 ms; STEP export described differently). nvdriver moved from QuixiAI to the nvdriver organisation. Star counts in the videos were taken days earlier.
- **Licence of Sculta at video time** was not checked. GitHub reports GPL-3.0 today.
- **Earlier coverage.** Eight repos appear in earlier library guides: Claude Trading Skills, Plannotator, Modern Web Guidance, Stitch Skills, FFmpeg Skill and last30days-skill in the Nov 24–30 guide; Astryx in the Nov 17, Nov 24–30 and Top 10 guides; OpenCodeReview in the September guide and the Nov 24–30 guide. Obsidian Skills, Nod, nvdriver, Forma/Sculta, Laravel Rust, Kokoro, Chatterbox, F5-TTS and Fish Speech are new to the library.
- **Page link.** The Page tool was not available in this run, so the origin Page link is blank; the library page is the canonical copy.
- Not legal, financial or safety advice.

## Video chapters

**Top 10 GitHub Repos, Nov 23–29** — [Intro 0:00](https://youtu.be/H9pzfhjH7Ak?t=0) · [#10 Claude Trading Skills 0:51](https://youtu.be/H9pzfhjH7Ak?t=51) · [#9 Plannotator 2:49](https://youtu.be/H9pzfhjH7Ak?t=169) · [#8 Obsidian Skills 5:00](https://youtu.be/H9pzfhjH7Ak?t=300) · [#7 Modern Web Guidance 7:01](https://youtu.be/H9pzfhjH7Ak?t=421) · [#6 Astryx 9:13](https://youtu.be/H9pzfhjH7Ak?t=553) · [#5 OpenCodeReview 11:25](https://youtu.be/H9pzfhjH7Ak?t=685) · [#4 Nod 13:36](https://youtu.be/H9pzfhjH7Ak?t=816) · [#3 Stitch Skills 15:54](https://youtu.be/H9pzfhjH7Ak?t=954) · [#2 FFmpeg Skill 18:29](https://youtu.be/H9pzfhjH7Ak?t=1109) · [#1 last30days 20:58](https://youtu.be/H9pzfhjH7Ak?t=1258) · [Recap and trends 23:51](https://youtu.be/H9pzfhjH7Ak?t=1431)

**nvdriver** — [Which number would users notice 0:00](https://youtu.be/YGc2ivcyjQo?t=0) · [Traffic behind a terabyte 1:20](https://youtu.be/YGc2ivcyjQo?t=80) · [Restore the middle column 3:12](https://youtu.be/YGc2ivcyjQo?t=192) · [One prompt to generation 5:01](https://youtu.be/YGc2ivcyjQo?t=301) · [Read the stopwatch 7:32](https://youtu.be/YGc2ivcyjQo?t=452) · [Eight cards 9:03](https://youtu.be/YGc2ivcyjQo?t=543) · [Find your board 10:49](https://youtu.be/YGc2ivcyjQo?t=649)

**Laravel Rust** — [The busy feed 0:00](https://youtu.be/tL4s-aLlJdE?t=0) · [First request into React 1:35](https://youtu.be/tL4s-aLlJdE?t=95) · [Start the app, CLI 3:46](https://youtu.be/tL4s-aLlJdE?t=226) · [Work beyond the request 6:01](https://youtu.be/tL4s-aLlJdE?t=361) · [The ten seconds behind the headline 8:00](https://youtu.be/tL4s-aLlJdE?t=480) · [Cost under steady load 10:40](https://youtu.be/tL4s-aLlJdE?t=640) · [Try it at one boundary 12:37](https://youtu.be/tL4s-aLlJdE?t=757)

**Forma** — [Five holes, one source 0:00](https://youtu.be/SpMLPGA4xyA?t=0) · [Cut the flange 1:15](https://youtu.be/SpMLPGA4xyA?t=75) · [Prove the preview 3:27](https://youtu.be/SpMLPGA4xyA?t=207) · [Box to enclosure 5:09](https://youtu.be/SpMLPGA4xyA?t=309) · [Agent tries a change 6:39](https://youtu.be/SpMLPGA4xyA?t=399) · [Hand the model on 8:26](https://youtu.be/SpMLPGA4xyA?t=506) · [Blender benchmark 10:27](https://youtu.be/SpMLPGA4xyA?t=627) · [First part to automate 12:18](https://youtu.be/SpMLPGA4xyA?t=738)

**Voice models** — [Cold open 0:00](https://youtu.be/Nc2KGCpO31E?t=0) · [Contenders 0:34](https://youtu.be/Nc2KGCpO31E?t=34) · [Hardware 2:36](https://youtu.be/Nc2KGCpO31E?t=156) · [Voice cloning 5:02](https://youtu.be/Nc2KGCpO31E?t=302) · [Acting 6:59](https://youtu.be/Nc2KGCpO31E?t=419) · [Languages 9:02](https://youtu.be/Nc2KGCpO31E?t=542) · [Licence 10:44](https://youtu.be/Nc2KGCpO31E?t=644) · [Maintenance 12:28](https://youtu.be/Nc2KGCpO31E?t=748) · [Verdict 14:22](https://youtu.be/Nc2KGCpO31E?t=862) · [Wrap 15:40](https://youtu.be/Nc2KGCpO31E?t=940)

Earlier guides in the library: [Nov 24–30](../full-stack-featured-repos-nov-24-30-2026/) · [Nov 2026](../full-stack-featured-repos-nov-2026/)
