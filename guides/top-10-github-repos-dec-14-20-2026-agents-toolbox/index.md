---
title: "Top 10 GitHub Repos, Dec 14–20, 2026: Agents Get a Toolbox, Step-by-Step Try-It Guide"
source_url: "https://youtu.be/28X5mGkNQLo"
source_type: youtube
author: "Full Stack"
channel: "Full Stack"
topics: ["github", "ai-agents", "agent-skills", "developer-tools"]
tags: ["github", "ai-agents", "open-source", "agent-skills", "codex", "claude-code", "local-ai", "security", "video"]
difficulty: intermediate
date: 2026-12-24
standards_cited: ["Agent Skills specification", "OWASP Top 10 for LLM Applications 2025", "NIST SP 800-115", "Elastic License 2.0", "SPDX license identification", "OpenSSF Scorecard"]
duration: "24:24"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/1849789c-f9a5-4e1a-86f0-ecbab05e44a8"
pdf: guide.pdf
---

# Top 10 GitHub Repos, Dec 14–20, 2026: Agents Get a Toolbox, Step-by-Step Try-It Guide

How to evaluate and safely try each of the ten trending repos in Full Stack's weekly countdown, with verified licenses, install commands, standards-based safety checks, and a fact-check of the video's claims.

**PDF:** [Download this guide (PDF)](guide.pdf)

## Source and method

| | |
| --- | --- |
| **Source video** | Full Stack, "Top 10 GitHub Repos This Week \| Dec 14 – Dec 20 \| Agents Get a Toolbox", 24:24, published Dec 22, 2026 (5:24 AM ET). [youtu.be/28X5mGkNQLo](https://youtu.be/28X5mGkNQLo) |
| **Transcript** | YouTube blocked caption downloads from the box (youtube-transcript-api reported an IP block; yt-dlp hit HTTP 429 and a bot check), and a SozAI search did not list this video. The 360p video was downloaded with yt-dlp (mweb client, with Deno installed as the JavaScript runtime) and transcribed locally with faster-whisper (small.en). Whisper timestamps are per segment, accurate to a few seconds. Two garbled passages (around 10:51 and 20:52) were re-transcribed separately. |
| **Frames** | The video is motion graphics with on-screen stat cards. Star totals, the Decepticon benchmark score, and the Argus requirements were checked against frames; "frame" notes mark details confirmed on screen. |
| **Checked on** | Dec 24, 2026: each repo's GitHub metadata, README, license file and latest release; the Agent Skills specification; OpenAI's Codex plugins docs; the OWASP Top 10 for LLM Applications 2025; and Elastic's ELv2 FAQ. |

The video counts down the ten GitHub repositories that gained the most stars from Dec 14 to Dec 20, 2026. Its theme is "agents got a toolbox": skills, plugins and guides that teach coding agents new tricks (#4 mattpocock/skills, #7 claude-code-best-practice, #8 cinetic, #9 openai/plugins), tools that keep agent context clean (#5 context-mode, #10 hermes-agent, #1 orca), and local hardware tools (#6 magnitude, #2 Argus). #3 Decepticon, an autonomous red-team agent, is the outlier. This guide turns the countdown into a repeatable way to evaluate and try each repo safely.

## At a glance

| # | Repository | Stars gained (week) | Total (video) | Stars, Dec 24 | License | Chapter |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | +19,558 | 199,603 | 210,714 | MIT | [20:25](https://youtu.be/28X5mGkNQLo?t=1225) |
| 2 | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | +11,319 | 29,575 | 36,092 | AGPL-3.0 | [17:45](https://youtu.be/28X5mGkNQLo?t=1065) |
| 3 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | +9,491 | 21,203 | 23,613 | Apache-2.0 | [15:22](https://youtu.be/28X5mGkNQLo?t=922) |
| 4 | [mattpocock/skills](https://github.com/mattpocock/skills) | +7,773 | 353,966 | 356,922 | MIT | [13:06](https://youtu.be/28X5mGkNQLo?t=786) |
| 5 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | +4,725 | 43,283 (frame) | 44,327 | Elastic License 2.0 (source-available) | [10:55](https://youtu.be/28X5mGkNQLo?t=655) |
| 6 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | +4,510 | 23,466 | 24,983 | Apache-2.0 | [08:54](https://youtu.be/28X5mGkNQLo?t=534) |
| 7 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | +4,495 | 74,503 | 75,672 | MIT | [06:56](https://youtu.be/28X5mGkNQLo?t=416) |
| 8 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | +4,287 | 7,212 | 12,306 | MIT (sound catalog under separate terms) | [05:01](https://youtu.be/28X5mGkNQLo?t=301) |
| 9 | [openai/plugins](https://github.com/openai/plugins) | +3,746 | 12,478 | 13,071 | No repository license; some plugins carry their own terms | [03:02](https://youtu.be/28X5mGkNQLo?t=182) |
| 10 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | +3,706 | 274,933 | 275,977 | MIT | [00:51](https://youtu.be/28X5mGkNQLo?t=51) |

Weekly gains and totals are the video's figures ([0:00](https://youtu.be/28X5mGkNQLo?t=0) and each chapter). The ten weekly gains add up to exactly 73,610, matching the video. The "Dec 24" column is the GitHub API count on Dec 24, 2026 and is only there to show momentum since the snapshot.

## Before you start: a safe evaluation workflow

A trending list is a discovery tool, not an endorsement. Run every repo through the same checks before you install it, especially skills, plugins and MCP servers, which run with your agent's permissions.

```mermaid
flowchart TD
  A(["1 Pick a repo"])
  B["2 Read README, license, release"]
  C{"3 License fits your use?"}
  D["4 Stop or get legal review"]
  E["5 Inspect scripts, skills, hooks, MCP"]
  F["6 Try it in a sandbox or throwaway repo"]
  G["7 Least privilege, approvals on"]
  H(["8 Keep it? Pin and record"])
  A --> B
  B --> C
  C -->|"No / unclear"| D
  C -->|"Yes"| E
  E --> F
  F --> G
  G --> H
```

| Check | Why it matters | Where |
| --- | --- | --- |
| License | MIT and Apache-2.0 are permissive. AGPL-3.0 adds source-sharing duties when modified versions are offered over a network. ELv2 is source-available, not OSI open source, and bars offering the software as a managed service. A repo with no license grants no reuse rights by default. | Repo LICENSE file; Elastic ELv2 FAQ |
| Install path | Several repos in this list install with a remote script piped to a shell. Download and read the script first, or use a package manager or release binary. | README install section |
| Agent extensions | Skills, plugins, hooks and MCP servers can read files, run commands and call outside services. Treat them like dependencies: review, pin, and limit permissions. | OWASP LLM03 Supply Chain, LLM06 Excessive Agency, LLM01 Prompt Injection |
| Secrets | Plugins that connect to Figma, Notion, Stripe, Slack or GitHub act with the account you connect. Use least-privilege accounts and revoke access after testing. | OWASP LLM02 Sensitive Information Disclosure |
| Authorization | Offensive-security agents must only touch systems you own or have written permission to test. | NIST SP 800-115 |

## Step-by-step guide

**Step 1. Read the ranking correctly** ([0:00](https://youtu.be/28X5mGkNQLo?t=0))

- **What:** Understand what the list measures before acting on it.
- **How:** The ranking is by stars gained in one week (Dec 14–20), not by total stars. Note the twist the host flags: #2 Argus is a Windows task manager with nothing to do with AI. Three names returned from last week (Orca, Magnitude, context-mode), and Decepticon jumped from #9 to #3.
- **Why:** Star velocity shows momentum, not quality, security or maintenance health. A repo can trend because of a launch, a post, or a star campaign.
- **Common mistakes:** Treating rank as a recommendation; comparing weekly gains with lifetime totals (mattpocock/skills is #4 but has the largest total, 353,966).

**Step 2. #10 hermes-agent: the agent that writes its own skills** ([0:51](https://youtu.be/28X5mGkNQLo?t=51))

- **What:** Nous Research's open-source agent with persistent memory, self-created skills, a messaging gateway (Telegram, Discord, Slack, WhatsApp, Signal, plus CLI), built-in cron scheduling, subagents and six terminal backends.
- **How:**
    - Read the README's feature list and pick a model provider (Nous Portal, OpenRouter, OpenAI or your own endpoint; switch with hermes model).
    - Install in a VM or container first. The README's Linux/macOS/WSL2 command is curl -fsSL [hermesagent.com/install.sh](https://hermesagent.com/install.sh) | bash; download the script and read it before running it. Native Windows uses a PowerShell one-liner.
    - Start with hermes, give it one small recurring task, and see whether it saves a skill you would actually reuse.
- **Why:** An agent that remembers preferences and turns hard tasks into reusable skills gets more useful over time instead of starting from zero each session.
- **Common mistakes:** Connecting messaging gateways and cron jobs before deciding what the agent may do unattended; piping the installer straight to bash; letting auto-created skills accumulate without review.

**Step 3. #9 openai/plugins: OpenAI's catalog of Codex plugins** ([3:02](https://youtu.be/28X5mGkNQLo?t=182))

- **What:** A curated collection of Codex plugin examples. Each plugin is a folder with a required .codex-plugin/plugin.json manifest and optional skills, MCP config, agents, commands and hooks. The video says the folder holds 65 plugins; the folder listing on Dec 24 also shows 65.
- **How:**
    - Browse the plugins/ folder (Figma, Notion, Linear, Sentry, Stripe, Shopify, Cloudflare and others).
    - Install from inside Codex, as the video says: in Codex CLI, /plugins opens the plugin browser. OpenAI's docs also list the Plugins tab in the ChatGPT desktop app and on the web; the IDE extension does not support plugins.
    - Start a new session after installing so bundled skills and tools load.
- **Why:** A plugin bundles the skills and MCP tools an agent needs to reach outside systems in one installable unit.
- **Common mistakes:** Assuming the whole repo is open source: it has no repository-level license, and some plugins carry their own terms (the Figma plugin's LICENSE.txt points to the Figma Developer Terms and calls it a beta). Connecting a plugin to a production account just to try it.

**Step 4. #8 cinetic: launch films directed by your agent** ([5:01](https://youtu.be/28X5mGkNQLo?t=301))

- **What:** Cinetic v3, a motion-design skill for coding agents. You give a brief; Cinetic Studio helps the agent script, animate, cut to music and check the export, and returns the film plus editable source. Default output is 1920 × 1080 at 60 fps.
- **How:**
    - Install the standalone skill: npx skills add Leonxlnx/cinetic --skill cinetic-studio. Codex and Claude Code can also add it as a plugin.
    - For local rendering, the bundled tools need Python 3.10+ and FFmpeg with libx264 and ffprobe, plus optional Python packages listed in the README.
    - Write a short brief (the README examples include a 20-second feature film for a translator app and an explainer on solar eclipses), then review the pace report and export checks.
- **Why:** It turns a coding agent into a creative tool and keeps the result as code you can change.
- **Common mistakes:** Using catalog music without checking its license. The README says the Studio sound catalog links to recordings under their own terms and asks you to include required credits.

**Step 5. #7 claude-code-best-practice: a field guide for Claude Code** ([6:56](https://youtu.be/28X5mGkNQLo?t=416))

- **What:** Mostly one large README that maps Claude Code features to where they live and to best-practice sources, with an 84-tip section, workflow comparisons and an orchestration example.
- **How:** Nothing to install. Clone or open the repo, start with the How to Use section and the weather orchestrator example (command to agent to skill), then read the tips sections you need: prompting, planning, context, sessions, rules and agents.
- **Why:** Agent tools change faster than most people can follow; a curated, sourced map saves time.
- **Common mistakes:** Copying tips without checking their linked sources or dates; treating community advice as official documentation. Two tips the host highlights: keep a session under about 40% of the context window and start wrapping up around 60%, and after a mediocre fix, ask the agent to scrap it and implement the elegant solution.

**Step 6. #6 magnitude: big open models on everyday PCs** ([8:54](https://youtu.be/28X5mGkNQLo?t=534))

- **What:** An open-source inference engine that spreads sparse mixture-of-experts models across GPU VRAM, RAM and SSD so large models run on ordinary hardware.
- **How:**
    - Check hardware: any Apple Silicon, NVIDIA, AMD or Intel GPU, or CPU only; VRAM must fit at least the active experts.
    - Desktop installers are on the README for macOS, Windows and Linux. For a server, the README gives curl -fsSL [magnitude.dev/install.sh](https://magnitude.dev/install.sh) | sh; inspect it first.
    - Let it profile your machine and recommend models, then connect your agent (one click for Pi, OpenCode, Hermes, Codex and others) or use the OpenAI-compatible API.
- **Why:** The size of your GPU no longer caps the size of model you can run, though speed depends on how much fits in VRAM and RAM and on SSD speed.
- **Common mistakes:** Expecting GPU-level speed when most experts stream from SSD; assuming every GGUF works (only supported families).

**Step 7. #5 context-mode: keep tool output out of agent context** ([10:55](https://youtu.be/28X5mGkNQLo?t=655))

- **What:** A free, local plugin for 11 coding agents. It runs tool work in a local sandbox, stores full output in a SQLite FTS5 index on your machine, and returns only what the agent asks for. The README reports a median reply 99.4% smaller than raw output on its benchmark rows.
- **How:**
    - Install: npm i -g context-mode, then run context-mode setup for your agent (for example context-mode setup --agents codex).
    - Work normally; when the agent needs more of a large output, it searches the local index.
    - Check ~/.context-mode to see what is stored locally.
- **Why:** Long sessions fill with logs and file dumps; keeping that out of the window preserves room for the actual task.
- **Common mistakes:** Calling it open source without checking: the license is Elastic License 2.0, which the video correctly calls source-available. Confusing the free plugin with Context Mode Gateway, a separate paid hosted service.

**Step 8. #4 skills: agent skills for real engineers** ([13:06](https://youtu.be/28X5mGkNQLo?t=786))

- **What:** Matt Pocock's small, composable agent skills, split into engineering and productivity sets. Highlights: /grill-me and /grill-with-docs (the agent interviews you until decisions are settled and builds a glossary), tdd, diagnosing-bugs, improve-codebase-architecture, handoff and wait-what.
- **How:**
    - Pick one install method per agent. Claude Code: claude plugin install mattpocock-skills@claude-plugins-official. Codex: codex plugin marketplace add mattpocock/skills, then codex plugin add mattpocock-skills@mattpocock. Others: npx skills@latest add mattpocock/skills.
    - Run /setup-matt-pocock-skills once per repo to set the issue tracker, triage labels and docs location.
    - Start with /grill-me before a change, then use tdd for implementation.
- **Why:** Small skills keep you in control of the process, unlike frameworks that own the whole workflow.
- **Common mistakes:** Installing both the plugin and the skills.sh copy, which the README warns gives you every skill twice.

**Step 9. #3 Decepticon: autonomous red-team agent** ([15:22](https://youtu.be/28X5mGkNQLo?t=922))

- **What:** An autonomous red-team agent for security teams, with 16 specialist agents organized by kill-chain phase, written rules of engagement, and an isolated Kali Linux sandbox on its own network. A frame shows its self-reported XBOW validation benchmark: 102 of 104 solved.
- **How (authorized lab only):**
    - Confirm written authorization and scope before anything else.
    - The README asks you to download the installer, read it, then run it: curl -fsSL [decepticon.red/install](https://decepticon.red/install) -o /tmp/decepticon-install.sh, review it, then bash it. Needs Docker and Docker Compose v2.
    - Run decepticon onboard to choose provider, key and model profile, then decepticon. It can also be registered as an MCP server in Codex or Claude Code.
- **Why:** The host's point: attackers will use agents either way, so defenders should understand what they can do.
- **Common mistakes:** Pointing it at systems you do not own or lack written permission to test; treating a self-reported benchmark as independent proof; using the curl-pipe shortcut the README itself discourages.

!!! warning "Authorized testing only."

    Keep Decepticon inside an isolated lab or deliberately vulnerable targets you are allowed to test. Get written rules of engagement first.

**Step 10. #2 Argus: a fast Rust task manager for Windows** ([17:45](https://youtu.be/28X5mGkNQLo?t=1065))

- **What:** A modern Windows task manager built in Rust with GPUI Kit. It keeps 30 days of history, shows CPU temperature and disk SMART health, finds which process holds a file, lists ports and connections, and can replace Task Manager.
- **How:**
    - Check requirements: Windows 10 22H2 or newer, x64 or ARM64 (frame and README).
    - Download the installer or portable build from GitHub Releases or the official download page, and verify the download as the project's install docs describe.
    - Try the history view: click a point on a graph to see which process was busiest then. Leave the read-only MCP access for local AI clients off unless you need it (it is off by default).
- **Why:** It fixes a daily annoyance, and the host uses it to show that not every trending repo needs a model.
- **Common mistakes:** Building from source unnecessarily; if you do, `start.bat build` produces `target\release\argus.exe`. Enabling the optional kernel sensors without knowing they rely on the PawnIO driver named in the README.

**Step 11. #1 orca: agent fleets on your own subscriptions** ([20:25](https://youtu.be/28X5mGkNQLo?t=1225))

- **What:** A desktop app (an ADE, agent development environment) that runs many coding agents side by side, each in its own git worktree, on the subscriptions you already pay for. It adds bots you can ask from Slack, Linear or GitHub, mobile apps, diff review and orchestration.
- **How:**
    - macOS: brew install --cask stablyai/orca/orca. Use the full name; the README notes bare orca is an unrelated Plotly cask. Windows and Linux builds are on the releases page.
    - Open a repo, create a worktree per task, and start an agent in each.
    - Review each agent's diff before merging; send line notes back to the agent.
- **Why:** Running several agents in parallel only helps if you can see which one needs you and keep their changes isolated.
- **Common mistakes:** Letting parallel agents edit the same files outside worktrees; merging agent output without review. The video notes the repo carries 15,130 open issues and pull requests, a sign of fast shipping worth checking before relying on it.

**Step 12. Step back: map the trends to your own workflow** ([23:05](https://youtu.be/28X5mGkNQLo?t=1385))

- **What:** The recap groups the week into three trends: agents got a toolbox (skills, cinetic, plugins, best-practice guide); agents that keep their heads clear (context-mode, hermes-agent, orca); and your own hardware (magnitude, Argus), with Decepticon as the security outlier.
- **How:** Choose one repo per problem you actually have: unclear requirements (skills), context bloat (context-mode), many agents at once (orca), local models (magnitude), Windows diagnostics (Argus). Trial it in a sandbox for a week and keep it only if it measurably helps.
- **Why:** Adopting tools by trend leads to clutter and unreviewed extensions in your agent.
- **Common mistakes:** Installing several agent extensions at once, so you cannot tell which one changed behavior.

| Your problem | Start with |
| --- | --- |
| Agent misunderstands requirements | mattpocock/skills, claude-code-best-practice |
| Context fills with tool output | context-mode |
| Many agents or subscriptions at once | orca |
| Memory across sessions | hermes-agent |
| Connect the agent to outside apps | openai/plugins |
| Run big local models | magnitude |
| Windows diagnostics | Argus |
| Launch videos from code | cinetic |
| Authorized red-team testing | Decepticon (lab only) |

## Beyond the video

- **Beyond the video: review before you pipe.** Hermes, Magnitude and Decepticon are shown or documented with remote install scripts. Download the script, read it, and prefer signed installers or package managers (Homebrew for Orca, release installers for Argus and Magnitude) where available.
- **Beyond the video: treat skills and plugins as code.** A skill is a folder with a SKILL.md plus optional scripts (Agent Skills specification). Read the scripts and hooks, pin to a release or commit (mattpocock/skills documents pinning by SHA), and update deliberately.
- **Beyond the video: prompt injection.** Agents that read web pages, issues, documents or tool output can be steered by instructions hidden there (OWASP LLM01:2025). Keep approval prompts on for commands, network calls and writes, especially when plugins connect to outside services.
- **Beyond the video: least privilege.** Give plugins and MCP servers scoped accounts and tokens, keep production secrets out of test sessions, and revoke connections after evaluation (OWASP LLM02 and LLM06).
- **Beyond the video: license hygiene.** Record the license of every tool you adopt. openai/plugins has no repository license; context-mode is ELv2; Argus is AGPL-3.0; cinetic's sound catalog has separate terms.
- **Beyond the video: isolation for security tools.** Run Decepticon only in a lab network with written rules of engagement, and keep its API keys separate from production credentials (NIST SP 800-115).
- **Beyond the video: supply-chain checks.** Look at release cadence, maintainers, open issues and security policy before adopting. GitHub's dependency graph and Dependabot, and OpenSSF Scorecard, help assess a project's security posture.
- **Beyond the video: star counts are snapshots.** Counts change daily; re-check the repo before deciding, and do not treat stars as a security review.

## Standards and sources

| Standard or source | Used for | Link |
| --- | --- | --- |
| Agent Skills specification | Skill folder format (SKILL.md with name and description front matter, optional scripts) | [agentskills.io/specification](https://agentskills.io/specification) |
| OpenAI Codex plugins documentation | How plugins bundle skills and MCP servers and where they can be installed | [developers.openai.com/codex/plugins](https://developers.openai.com/codex/plugins) |
| OWASP Top 10 for LLM Applications 2025 | LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM03 Supply Chain, LLM06 Excessive Agency | [genai.owasp.org/llm-top-10](https://genai.owasp.org/llm-top-10/) |
| Elastic License 2.0 FAQ | ELv2 allows use, modification and redistribution, but not offering the software as a managed service | [elastic.co/licensing/elastic-license/faq](https://www.elastic.co/licensing/elastic-license/faq) |
| NIST SP 800-115, Technical Guide to Information Security Testing and Assessment | Planning and authorization for security testing | [csrc.nist.gov/pubs/sp/800/115/final](https://csrc.nist.gov/pubs/sp/800/115/final) |
| OpenSSF Scorecard | Automated checks of open-source project security practices | [scorecard.dev](https://scorecard.dev/) |
| Repository READMEs and licenses | Install commands, requirements and license terms for all ten repos | Linked in the At a glance table |

## Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| Codex plugin does not appear after install | Installed in the IDE extension, or the session was not restarted | Use Codex CLI /plugins or the Plugins tab in the ChatGPT desktop app or web; start a new session |
| Every skill shows up twice | Installed both the plugin and the skills.sh copy of mattpocock/skills | Remove one; the README says to pick one per agent |
| brew install orca installs the wrong app | Bare orca is an unrelated Plotly cask | Use brew install --cask stablyai/orca/orca |
| Magnitude runs slowly | Most experts stream from SSD because VRAM/RAM is small | Pick a smaller or more quantized model it recommends; use a faster NVMe SSD |
| Argus will not install | Windows older than 10 22H2, or wrong architecture | Update Windows; download the x64 or ARM64 build that matches |
| Agent still loses track in long sessions | Large outputs still entering context, or plugin not set up for that agent | Re-run context-mode setup for your agent and confirm it is loaded |
| License unclear for reuse | Repo has no license (openai/plugins) or uses source-available terms | Check each subfolder's license and ask the owner before redistributing |
| Install script fails or looks suspicious | Script changed, network blocked, or unsupported platform | Download and read the script; use the documented package or release instead |

## Caveats and fact-check

| Video claim | What we found | Status |
| --- | --- | --- |
| 73,610 new stars across the ten, within 30 of last week's 73,640 | The ten weekly gains sum to exactly 73,610; the difference from 73,640 is 30 | Confirmed |
| Together the ten hold 1,040,265 stars | Shown on screen in the intro. Adding the per-repo totals quoted in the chapters gives 1,040,222, 43 fewer, probably because snapshots were taken at slightly different moments | Minor inconsistency |
| context-mode total stars | Whisper heard 4,326; the frame shows 43,283 total with +4,725 this week | Confirmed on frame |
| Decepticon benchmark | Whisper first heard "2 of 104"; a separate pass and the frame show 102 of 104 solved, matching the README's self-reported XBOW result | Confirmed, self-reported |
| openai/plugins is published "in the open, under one shared format" | The format is public, but the repository has no license, and some plugins carry their own terms (Figma Developer Terms) | Misleading on licensing |
| context-mode license is source-available, not classic open source | LICENSE is Elastic License 2.0 | Confirmed |
| Argus "speaks 14 languages" | The README says 15 interface languages | Outdated or miscounted |
| Orca works with 34 named agents | The README on Dec 24 lists 36 named agents plus any CLI agent; the list may have grown since recording | Plausible, now higher |
| Orca install: use the full Homebrew name | README: brew install --cask stablyai/orca/orca; bare orca is an unrelated Plotly cask | Confirmed |
| Argus release downloads 338,758 | Could not confirm the historical figure; the API total on Dec 24 is about 1.53 million | Unverified |
| Hermes install is one line piped to bash | Matches the README, which also offers a native Windows PowerShell installer | Confirmed; review script first |
| Sponsorship or affiliate links | The description lists only repo links and hashtags; no sponsor disclosure seen | None found |

Where the video departs from best practice: it presents curl-to-shell installs for Hermes and Decepticon without suggesting that viewers read the script first, and it does not discuss reviewing skills, plugins or MCP servers before giving them agent permissions. It does correctly warn viewers to point Decepticon only at systems they have written permission to test.

## Final checklist

- [ ] Understood the ranking is weekly star gain, not total stars or quality
- [ ] Picked repos by the problem they solve, not by rank
- [ ] Read the README, license and latest release for each repo I plan to try
- [ ] Checked license fit: MIT/Apache-2.0, AGPL-3.0 (Argus), ELv2 (context-mode), none (openai/plugins)
- [ ] Downloaded and read any remote install script before running it
- [ ] Reviewed skills, plugin manifests, hooks and MCP servers before enabling them
- [ ] Tried new tools in a VM, container, sandbox or throwaway repository
- [ ] Used least-privilege accounts and kept production secrets out of tests
- [ ] Kept agent approval prompts on for commands, writes and network calls
- [ ] Confirmed written authorization before any Decepticon testing
- [ ] Checked music licenses and credits before publishing a cinetic film
- [ ] Pinned versions and recorded what I installed

