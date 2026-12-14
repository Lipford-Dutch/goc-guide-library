---
title: "Reverse Engineering an App With REA, Step by Step: Legal Limits First, Claims Fact-Checked"
source_url: "https://youtu.be/8DF7IS0I2Vo"
source_type: youtube
author: "We Do Tech"
channel: "We Do Tech"
topics: ["reverse-engineering", "ai-agents", "mcp", "software-law", "clean-room"]
tags: ["rea", "reverse-engineer-anything", "ghidra", "hopper", "ida", "mcp", "claude-code", "codex", "clean-room", "dmca", "copyright", "eula", "video"]
difficulty: intermediate
date: 2026-12-14
standards_cited: ["17 U.S.C. 102(b) (ideas, methods of operation)", "17 U.S.C. 1201(f) (DMCA reverse-engineering exception)", "35 U.S.C. 101 and Alice v. CLS Bank (patent eligibility)", "EU Directive 2009/24/EC Article 6 (decompilation)", "Sega v. Accolade (9th Cir. 1992)", "Google v. Oracle (U.S. 2021)", "Apple macOS Software License Agreement (reverse-engineering clause)", "REA DISCLAIMER.md and installation docs", "Clean-room design practice"]
duration: "11:53"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/9035b592-bf43-4bff-ae9d-7e3b4a9ec159"
pdf: guide.pdf
---

# Reverse Engineering an App With REA, Step by Step: Legal Limits First, Claims Fact-Checked

Built from We Do Tech’s video “How to Reverse Engineer ANY App! Step by step guide” (11:53, published Oct 19, 2026). The video shows REA (Reverse Engineer Anything), an open-source tool that lets an AI coding agent inspect an app, explain how a feature works, and help you build your own version. This guide turns it into steps you can follow, moves the legal check to the front where it belongs, fixes places where the video is loose, and adds a lab run I did on the box.

**PDF:** [Download this guide (PDF)](guide.pdf)

## At a glance

| Metric | Value | Detail |
| --- | --- | --- |
| Tool | **REA 7.1.0** | npm package rea-agents, published Dec 9, 2026; MIT licence; repo morluto/rea is active and not archived |
| Setup command | **npx rea-agents setup** | Needs Node.js 22.23.4+, 24.22.1+ or 26.12.1+; asks approval before it changes anything |
| Lab run | **6 files, 21 findings** | REA’s own Electron example; 1 IPC channel paired with its handler; nothing launched |
| First rule | **Authorised targets only** | Software you own, are licensed to examine, or that is open to research and interoperability |

| | |
| --- | --- |
| **Source video** | We Do Tech, “How to Reverse Engineer ANY App! Step by step guide”, 11:53, Oct 19, 2026, about 318,000 views when checked. [youtu.be/8DF7IS0I2Vo](https://youtu.be/8DF7IS0I2Vo) |
| **Transcript** | Full transcript from the YouTube caption track (youtube-transcript-api) with per-line timestamps; the creator’s chapter list was used for step links. youtubetotranscript.com answered HTTP 429. |
| **Tool repo** | github.com/morluto/rea, MIT, 498,707 stars on Dec 14, 2026, created Apr 14, 2026, last push Dec 14, 2026. Site: rea.tools. |
| **Guide type** | Steps 1 to 10 follow the video, reordered so the legal check comes first. Steps 11 and 12 are Beyond the video. |

!!! warning "Read this first"

    Reverse engineering is not automatically legal, and an AI agent does not change that. The video itself says “use it at your own risk”, but it puts the legal discussion at 7:06, after the demo. Many licences, including Apple’s macOS licence, forbid it by contract. Copying someone else’s code, icons, assets or design and then sharing or selling the result is where the real trouble starts. REA’s own DISCLAIMER.md says it will not help with DRM circumvention, copying proprietary software, or reproducing protected code and assets. This is not legal advice; if you plan to publish or sell something, ask a lawyer first.

## How the pieces fit

*The whole workflow, with the legal gate where the video leaves it for later.*

```mermaid
flowchart LR
  a(["1 Check<br/>your rights"])
  b["2 Install<br/>REA"]
  c["3 Add an<br/>engine"]
  d["4 Ask one<br/>narrow question"]
  e["5 Write your<br/>own spec"]
  f["6 Build<br/>and test"]
  g{"7 Share<br/>or sell?"}
  h(["No: private use,<br/>respect licence"])
  i(["Yes: legal advice,<br/>clean room"])
  a --> b --> c --> d --> e --> f --> g
  g -->|"No"| h
  g -->|"Yes"| i
```

| Part | What it does | Where the video shows it |
| --- | --- | --- |
| AI agent | Takes your request, runs the investigation, writes the code | [1:59](https://youtu.be/8DF7IS0I2Vo?t=119), [4:10](https://youtu.be/8DF7IS0I2Vo?t=250) |
| REA (MCP server plus skill) | Gives the agent tools to inspect native binaries, Electron and JavaScript apps, websites and more | [0:25](https://youtu.be/8DF7IS0I2Vo?t=25), [1:59](https://youtu.be/8DF7IS0I2Vo?t=119) |
| Analysis engine | Ghidra, Hopper, IDA (and others) decompile native programs | [2:07](https://youtu.be/8DF7IS0I2Vo?t=127) |
| Evidence and unknowns | What was found, the proof, and what is still unclear | [3:06](https://youtu.be/8DF7IS0I2Vo?t=186) |
| Build loop | Test, fail, fix, repeat until the copy matches the behaviour you want | [3:15](https://youtu.be/8DF7IS0I2Vo?t=195) |

## Step 1. Decide what you are allowed to analyse

| | |
| --- | --- |
| **From the video** | [7:06 Is it legal?](https://youtu.be/8DF7IS0I2Vo?t=426), [7:45](https://youtu.be/8DF7IS0I2Vo?t=465), [9:30](https://youtu.be/8DF7IS0I2Vo?t=570) |
| **What it is** | A short permission check before you point any tool at any app. |
| **Why it matters** | The tool works the same on anything, so the only thing that separates research from infringement is your right to do it and what you do with the result. |

1. **Name the target and your right to it** — Your own software, software you are licensed to examine, an abandoned or open-source program, a security-research or interoperability job, or a file you built. REA’s README lists lawful research, education, interoperability, software preservation, and analysis of software you own or are authorised to examine.
2. **Read the licence for the target** — Apple’s macOS licence says you may not “decompile, reverse engineer, disassemble, attempt to derive the source code of” the software, except to the extent that law forbids the restriction. A licence clause can bind you even where copyright law is more permissive.
3. **Check for access controls** — If the app has DRM, licence checks or anti-cheat, stop. REA’s disclaimer says it will not help circumvent these, and the US DMCA has its own rules on circumvention (see Step 11).
4. **Decide the output up front** — Private learning, private use, open-source release, or product. The further you go, the more the Step 11 limits matter.
5. **Write down the answer** — One line in your notes: target, why you may analyse it, what you will do with the result.

### Common mistakes

- ✗ Treating “I bought it” or “it is on my computer” as permission. REA’s disclaimer says possession of a file does not establish permission for every operation.
- ✗ Choosing a commercial target because it is popular rather than because you have a reason to study it.

### Beyond the video

- The video reaches the legal part only after the demos. In practice do it first: it decides which target you pick and whether you build at all.
- REA says its analysis runs locally, but your agent still receives the results and its model provider has its own data policy (REA’s FAQ in the video description). Do not feed it anything confidential.

- [REA DISCLAIMER.md](https://github.com/morluto/rea/blob/main/DISCLAIMER.md) — github.com
- [macOS Software License Agreement (Tahoe)](https://www.apple.com/legal/sla/docs/macOSTahoe.pdf) — apple.com

## Step 2. Understand what REA is (and is not)

| | |
| --- | --- |
| **From the video** | [0:25 What is Reverse Engineer Anything?](https://youtu.be/8DF7IS0I2Vo?t=25), [1:59 How REA works](https://youtu.be/8DF7IS0I2Vo?t=119) |
| **What it is** | An open-source plug-in for your AI agent. It connects the agent (by MCP, the Model Context Protocol) to inspection tools and installs a matching “skill”, a workflow for investigating software. |
| **Why it matters** | It is a shortcut, not new magic. The video says so itself at [5:35](https://youtu.be/8DF7IS0I2Vo?t=335): the heavy tools it drives have existed for years. |

1. **Know the flow** — You ask the agent about an app. REA looks inside with tools such as Hopper, Ghidra or IDA. The agent reads the code, where it is used and what is still unknown. Then it explains the feature or builds a version for your project (REA README, “How REA works”).
2. **Know what it covers** — Native binaries, JavaScript and Electron apps, websites, .NET assemblies, Android apps, firmware, and recorded runtime and network activity (REA README, “What you can analyze”).
3. **Know the licences** — REA is MIT. Ghidra is Apache 2.0. Hopper and IDA are commercial, and you must be licensed to use them.
4. **Use the command line if you want no agent** — The same tools run from a terminal, for example `npx -y rea-agents@latest analyze-javascript-application /path/to/app --json`.

### Common mistakes

- ✗ Expecting a one-click clone. REA produces evidence, limits and unknowns; the agent still has to build, and the result is “surprisingly close”, not perfect, as the video admits at [11:21](https://youtu.be/8DF7IS0I2Vo?t=681).
- ✗ Believing the star count means quality. The video makes this point at [6:42](https://youtu.be/8DF7IS0I2Vo?t=402): popularity is not proof of value.

### Beyond the video

- The video says REA uses Chrome DevTools. REA’s docs describe Playwright browser scenarios, runtime and browser-endpoint attachment, and network capture. The exact mix is not shown in the video; check the tool catalog for what your target needs.
- The video says “no magic new technology”. That is fair: Ghidra has been open source since 2019, IDA dates from 1991 and Hopper from about 2011 (see Sources checked).

- [REA on GitHub](https://github.com/morluto/rea) — github.com
- [REA supported targets](https://github.com/morluto/rea/blob/main/docs/reference/supported-targets.md) — github.com

## Step 3. Prepare your machine and agent

| | |
| --- | --- |
| **From the video** | [3:19 How to install it](https://youtu.be/8DF7IS0I2Vo?t=199) |
| **What it is** | A computer with Node.js and npm, an AI coding agent that supports local MCP servers, and a trusted working folder. |
| **Why it matters** | REA runs on the computer that holds the target files, so a cloud-only chat will not do. |

1. **Check Node.js** — Run `node -v` and `npm -v`. REA 7.1.0 needs Node.js 22.23.4 or newer 22.x, 24.22.1 or newer 24.x, or 26.12.1+ (REA supported-targets doc). My lab used Node 24.22.3.
2. **Pick an agent** — The video names Claude Code, Codex, Cursor and Gemini CLI; the REA site also lists Claude Desktop, Windsurf and VS Code, and says any agent that supports local MCP servers can use manual registration.
3. **Make a working folder outside the target project** — `mkdir rea-work && cd rea-work`. REA’s README says to run setup from a trusted folder outside the project you plan to analyse.
4. **Use the right computer** — To study a Mac app, REA must run on that Mac. A cloud agent cannot see your local apps.

### Common mistakes

- ✗ Running setup inside the project you want to analyse. Package runners can pick up a project-local executable before REA starts.
- ✗ Using an old Node.js. Install an LTS version first.

### Beyond the video

- Keep an analysis folder separate from your own source. If you later build a version, the analysis notes and your code stay clearly apart (this matters for Step 11).

- [REA get-started guide](https://rea.tools/get-started/) — rea.tools

## Step 4. Install REA, with an approval step the video skips

| | |
| --- | --- |
| **From the video** | [3:29](https://youtu.be/8DF7IS0I2Vo?t=209) to [4:00](https://youtu.be/8DF7IS0I2Vo?t=240): “Hey AI, install reverse engineer anything MCP, please” |
| **What it is** | Either ask your agent to install REA, or run `npx rea-agents setup` yourself. |
| **Why it matters** | Setup changes your agent’s configuration and installs a skill. Review what it will change. |

1. **Use REA’s own prompt if you ask the agent** — rea.tools gives this wording: “Install REA and connect it to this coding agent using npx rea-agents setup. Show me the setup plan for approval, then verify the installation. When it’s done, tell me in plain words what I can ask you to do with REA, give me one example request, and tell me if I need to restart you first.”
2. **Or preview first** — Run `npx rea-agents setup --client codex --dry-run --json` (replace the client). In my lab this planned two changes: adding the REA MCP registration to ~/.codex/config.toml and installing the skill in ~/.agents/skills/reverse-engineer-anything. Nothing was written.
3. **Run setup and choose your agent** — Run `npx rea-agents setup`, pick the agent with the arrow keys and Space, review the plan, and approve. REA keeps a backup of existing configuration.
4. **Restart the agent** — Quit desktop apps fully; end and restart terminal agents. Then ask: “Check that REA is connected and tell me what I can ask you to do.”
5. **Check from a terminal** — `npx -y rea-agents@latest doctor --client codex --json` should report healthy: true.

### Common mistakes

- ✗ Skipping the restart. The agent will not see the new tools until it reloads.
- ✗ Closing the window of a desktop agent instead of quitting it. A running Claude Desktop can overwrite the new registration, so REA tells you to quit it fully first.

### Beyond the video

- The video says “Claude handles the rest”. That is true only after you approve the plan. Never let an agent run an install you have not read.
- npm warned in my lab that prebuild-install is no longer maintained. REA’s installation doc says this comes from a transitive native dependency (such as Frida) and does not mean setup failed.
- Setup registers REA for the whole agent, so every project the agent opens can call it. REA documents a separate profile or project-only option if you want less reach.

- [REA installation and setup](https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md) — github.com

## Step 5. Add an analysis engine for native apps

| | |
| --- | --- |
| **From the video** | [2:07](https://youtu.be/8DF7IS0I2Vo?t=127) to [2:25](https://youtu.be/8DF7IS0I2Vo?t=145): “Ghidra, Hopper, IDA, and a few other engineering tools” |
| **What it is** | The program that turns compiled code into readable code. Web and Electron targets do not need one; native binaries do. |
| **Why it matters** | The video’s Mac Notes demo is a native app. It needs one of these engines, but the video never shows the choice or the licence. |

| Engine | Cost and licence | Platforms | Notes from REA docs |
| --- | --- | --- | --- |
| Hopper | Commercial; demo mode or licence | macOS 12+, Linux x86_64 | Setup can install or connect it, after asking |
| Ghidra | Free, Apache 2.0; open source from April 2019 | Windows x64 (experimental), macOS, Linux | Needs a 64-bit JDK 25+ and Ghidra 12.2+; set GHIDRA_INSTALL_DIR |
| IDA | Commercial (Hex-Rays) | Windows, macOS headless, Linux (see provider guide) | Needs your own licence and an MCP registration |

1. **Pick the one you are licensed for** — REA says you must legally obtain and be authorised to use commercial tools such as IDA, Hopper and JEB, and that it grants no keys or activation.
2. **Let setup help** — Setup offers Hopper separately and asks first; it can also save paths for an existing Ghidra install.
3. **Test the engine** — Run the doctor command again and confirm the engine shows as available.

### Common mistakes

- ✗ Using a cracked or shared key. REA’s licence section says cracked copies and stolen keys are not authorised.
- ✗ Expecting native analysis with no engine. In my dry run Ghidra, IDA and JADX all showed as not configured.

### Beyond the video

- A dry run shows what is missing before you try. In my lab each engine reported “not configured”, with install guidance.

- [REA supported targets and providers](https://github.com/morluto/rea/blob/main/docs/reference/supported-targets.md) — github.com
- [Ghidra on GitHub (NSA)](https://github.com/NationalSecurityAgency/ghidra) — github.com

## Step 6. Practise on a safe example first

| | |
| --- | --- |
| **From the video** | Not covered; added from REA’s get-started page |
| **What it is** | A six-file Electron notes app made for practice, with an “Export notes” button. |
| **Why it matters** | You learn how REA reports evidence before you point it at something you care about. |

1. **Download and unpack** — `curl -fsSL -o notes-example.zip https://rea.tools/examples/notes-example.zip && unzip notes-example.zip`
2. **Ask your agent** — “Use REA to find what happens when I click Export notes. Show where notes.csv is written, which fields it contains, and the relevant files and lines.”
3. **Or run it from a terminal** — `npx -y rea-agents@7.1.0 analyze-javascript-application $PWD/notes-example --json`
4. **Check the answer** — The expected answer: the button sends a notes:export message, the main process formats the notes as CSV and writes notes.csv to the Downloads folder, with columns id and title.

**Lab result (Dec 14, 2026, Linux box, Node 24.22.3, REA 7.1.0):** REA read 6 files, parsed 4 JavaScript files, reported 21 findings and 18 stated limitations, and found 1 IPC channel with its renderer sender paired to its main-process handler. It did not launch Electron. The code in main.js matched: `ipcMain.handle("notes:export", …)` writes notes.csv to the Downloads folder. The full result was too large for the agent budget, so REA saved the evidence bundle to ~/.cache/rea/evidence and returned a summary.

### Common mistakes

- ✗ Taking the summary as the whole answer. Ask for the retained Evidence (the pages that hold the line references).
- ✗ Skipping the limitations list. It tells you what REA did not check.

### Beyond the video

- “Evidence, limitations and unknowns” is the part of REA worth trusting. If an agent gives you an explanation with no file and line reference, ask for them.

- [REA first investigation](https://rea.tools/get-started/) — rea.tools

## Step 7. Ask for one narrow feature, not “the whole app”

| | |
| --- | --- |
| **From the video** | [4:10 Rebuilding the Mac Notes app](https://youtu.be/8DF7IS0I2Vo?t=250), prompt at [4:44](https://youtu.be/8DF7IS0I2Vo?t=284) |
| **What it is** | The video’s prompt: “Hey Claude, you see the notes app on my MacBook? Please use the reverse engineer anything MCP and rebuild the app for me. I want my own version.” The creator also says you can rebuild a small part of an app. |
| **Why it matters** | A narrow question gives checkable evidence. “Rebuild the whole app” gives a big, hard-to-verify pile. |

1. **Start with a question** — “Use REA to explain how Notes saves a draft” is easier to check than “rebuild Notes”.
2. **State the rules in the prompt** — Ask for your own design, your own code and your own assets; no copied icons or text.
3. **Ask for evidence and unknowns** — “For each claim, show the evidence and say what is still unknown.”
4. **Say what to leave alone** — Tell the agent not to bypass licence checks, DRM or access controls.
5. **Be kind to the agent if you like** — The video’s tip at [5:03](https://youtu.be/8DF7IS0I2Vo?t=303) is “be kind to your clanker”; harmless, but not a technique.

### Common mistakes

- ✗ The one-line “rebuild this app” prompt. The video shows it works for a demo, but nothing in it limits what gets copied.
- ✗ Not saying which parts you want. Notes has typing, drawing, graphs and attachments, and each is a separate investigation.

### Beyond the video

- For your own product, point REA at one feature of another app you want to understand, then write the requirement yourself (Step 8).
- On macOS, Apple’s licence prohibits reverse engineering of its software except where law allows. That makes the Notes demo a risk to repeat; a safer first target is an app you own or an open-source one.

## Step 8. Turn the findings into your own spec

| | |
| --- | --- |
| **From the video** | [3:06](https://youtu.be/8DF7IS0I2Vo?t=186): “compiles a list of instructions, how the app works, what it found, and … the bits it still hasn’t figured out”; [5:09](https://youtu.be/8DF7IS0I2Vo?t=309) |
| **What it is** | A written plan the agent will build from: behaviour, findings, open questions. The video says the agent wrote “an instruction list for itself”. |
| **Why it matters** | This is the step where you can keep the build independent of the original’s code. |

1. **Read the list** — It should have what the feature does, what REA saw, and what it could not work out.
2. **Rewrite it as behaviour** — Describe inputs, outputs and rules in your own words. For example: “speed starts at 6 and grows by 0.001 per update below 13” (REA’s dinosaur game showcase) rather than pasted code.
3. **Remove anything copied** — Strip literal strings, asset names, icons and code fragments that belong to the original.
4. **Keep the unknowns** — They are your test cases and your to-do list.

### Common mistakes

- ✗ Handing the agent the decompiled code and asking it to “port” it. That copies expression, not ideas.
- ✗ Losing the evidence. Keep the reference to each finding so you can later show where your spec came from.

### Beyond the video

- This is the “clean room” idea in miniature: one place records what the original does, another writes new code from that record (see Step 11).

## Step 9. Let the agent build, test and fix

| | |
| --- | --- |
| **From the video** | [3:15](https://youtu.be/8DF7IS0I2Vo?t=195): “It tests, it fails, it fixes, it tests again”; [5:25](https://youtu.be/8DF7IS0I2Vo?t=325): spins up “a bunch of agents” |
| **What it is** | The agent writes the new app from your spec and loops until the tests pass. |
| **Why it matters** | The loop only works if there is something to test against. |

1. **Write tests from the spec first** — Behaviour examples, not screenshots of the original.
2. **Run the build loop** — Let the agent code, run the tests, and fix. Review what it writes.
3. **Use your own look** — The video’s safer-ground advice at [10:15](https://youtu.be/8DF7IS0I2Vo?t=615) is to put your own design on it and use a different layout.
4. **Check with a reference** — REA’s DX-Ball showcase checked rebuilt C code against the original in 3,205 cases; that is the kind of check to aim for.
5. **Run it in a throwaway folder or VM** — Agent-generated code and any test target run on your machine.

### Common mistakes

- ✗ Believing the first green run. Check edge cases the spec marked unknown.
- ✗ Letting several agents write into the same folder without review.

### Beyond the video

- The video’s side-by-side at [5:33](https://youtu.be/8DF7IS0I2Vo?t=333) (“basically a carbon copy”) is about looks. Look-alike is exactly what a rights-holder would compare, so a close copy is a warning sign, not a goal.
- Keep a log of prompts and outputs. If anyone later asks how you built it, you can show it.

## Step 10. Compare, review and decide what you have

| | |
| --- | --- |
| **From the video** | [5:33](https://youtu.be/8DF7IS0I2Vo?t=333), [11:28 Building is the new owning](https://youtu.be/8DF7IS0I2Vo?t=688) |
| **What it is** | Compare your build with the original, list the differences, then decide how it will be used. |
| **Why it matters** | “Surprisingly close” is not “as good”, and the video says so ([11:21](https://youtu.be/8DF7IS0I2Vo?t=681): “Will it be perfect? Hell no.”). |

1. **List the gaps** — What works, what does not, what you left out on purpose.
2. **Review for copied material** — Search your repo for names, strings, icons and layouts from the original.
3. **Decide the use** — Private tool, learning exercise, open source, or product. Return to Step 1’s decision and Step 11.
4. **Record where it came from** — A short README: purpose, what was studied, how it was built.

### Common mistakes

- ✗ Counting visual similarity as success. The closer the copy, the larger the risk if you share it.
- ✗ Forgetting that a rebuilt app still needs its own licences, security review and support.

### Beyond the video

- “Building is the new owning” is the video’s conclusion. It is a fair point about control, but ownership of a rebuild only covers what you actually wrote. It gives you no right to the original’s code, assets or brand.

## Step 11. Know the legal limits before you share or sell (Beyond the video)

| | |
| --- | --- |
| **From the video** | [7:06 Is it legal?](https://youtu.be/8DF7IS0I2Vo?t=426), [9:30](https://youtu.be/8DF7IS0I2Vo?t=570) to [10:28](https://youtu.be/8DF7IS0I2Vo?t=628) |
| **What it is** | A map of the rules that actually apply, because the video’s short version leaves out some of them. It is general information, not legal advice. |
| **Why it matters** | Using something privately and publishing or selling it are treated very differently. |

| Question | What the law and sources say | Where the video differs |
| --- | --- | --- |
| Can anyone patent “features”? | Patents cover new and useful processes, machines and similar (35 U.S.C. 101), but abstract ideas are not eligible (Alice v. CLS Bank, 2014). Software functions can be patented if they qualify. Copyright, not patent, protects code. | The video says companies cannot patent features but can patent code. It is the other way round: code is copyright, and some methods can be patented. |
| Is a feature or idea protected by copyright? | No. Copyright does not extend to any idea, procedure, process, system or method of operation (17 U.S.C. 102(b)). Code, assets, icons and expressive design can be protected. | Matches the video’s “code is copyrighted, ideas and features aren’t”, but “different layout” is not a safe harbour: close copies of expression can still infringe. |
| Is looking inside software allowed? | Courts have found disassembly to gain interoperability information can be fair use (Sega v. Accolade, 9th Cir. 1992). The US DMCA has a narrow exception for interoperability (17 U.S.C. 1201(f)); the EU allows decompilation only where indispensable for interoperability, with limits on use (Directive 2009/24/EC, Article 6). | Not mentioned. The exceptions are narrow and do not cover rebuilding a competing product. |
| What if the licence forbids it? | Contract terms apply. Apple’s macOS licence bars reverse engineering except as far as law forbids the restriction. | Not mentioned. The video says that for personal use “there’s not much they can do”; the licence still binds you. |
| Does copying API-style code count as fair use? | In Google v. Oracle (2021), the Supreme Court held that Google’s copying of code lines needed to let programmers use their skills in a transformative program was fair use, after assuming the code was copyrightable. It is specific to its facts. | Not mentioned. It shows fair use can matter but is decided case by case. |
| What happens if you share a clone? | Takedowns and lawsuits follow. A Black Ops Zombies browser port was blocked (HTTP 451) after an Activision DMCA notice to Cloudflare. | The video says the port popped up “this month” and that nobody knows who made it. See Caveats. |

1. **Keep private use private** — Even then, check the licence.
2. **If you will share, use a clean-room process** — One person or team studies the original and writes a behavioural spec; a separate team that never saw the original’s code builds from that spec. ArtCraft’s developer says his Adobe-style apps are clean-room Rust rewrites from public specifications and observed behaviour, and that his team does not decompile commercial software or use Ghidra.
3. **Use your own name, design and assets** — No logos, icons, fonts, text or screenshots from the original.
4. **Ask a lawyer before you publish or sell** — The video itself says companies “might not win” but will make your life really difficult with lawsuits, especially if you replicate and sell their apps.

### Common mistakes

- ✗ Reading “ideas aren’t copyrighted” as “anything goes”. It protects the idea, not your copy of their expression.
- ✗ Publishing a rebuild as open source “because it is free”. Free to you does not mean free of rights for the owner.

### Beyond the video

- The same tools help defenders. REA has an `audit-release-exposure` command that reports what static analysis of a shipped artifact recovers; run it on your own releases to see what a stranger could read.

- [17 U.S.C. 102](https://www.law.cornell.edu/uscode/text/17/102) — law.cornell.edu
- [17 U.S.C. 1201](https://www.law.cornell.edu/uscode/text/17/1201) — law.cornell.edu
- [Directive 2009/24/EC, Article 6](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32009L0024) — eur-lex.europa.eu
- [35 U.S.C. 101](https://www.law.cornell.edu/uscode/text/35/101) — law.cornell.edu
- [Alice Corp. v. CLS Bank](https://www.law.cornell.edu/supremecourt/text/13-298) — law.cornell.edu
- [Sega v. Accolade](https://law.justia.com/cases/federal/appellate-courts/ca9/92-15655/92-15655.html) — law.justia.com
- [Google v. Oracle](https://supreme.justia.com/cases/federal/us/593/18-956/) — supreme.justia.com

## Step 12. Run it safely (Beyond the video)

| | |
| --- | --- |
| **From the video** | Not covered |
| **What it is** | Hygiene for working with tools that read other people’s software. |
| **Why it matters** | An agent with MCP tools can read files, run programs and write code. |

1. **Analyse untrusted programs in a disposable VM** — REA’s disclaimer notes that some workflows execute programs, attach to runtimes, capture network traffic or operate devices, and that local operation does not make them safe.
2. **Review what the agent plans to run** — Especially scripts and commands it generates for you.
3. **Protect captured data** — Traffic captures and evidence can hold credentials and personal data.
4. **Get REA only from its own sources** — REA’s README says to get it only from its repository, rea.tools or the rea-agents npm package. Pin a version (for example rea-agents@7.1.0) for repeatable work.
5. **Update on purpose** — Run `npx rea-agents@latest setup` again when you decide to, and read the plan.

### Common mistakes

- ✗ Pointing an agent with shell access at an unknown binary on your main machine.
- ✗ Copying setup commands from a random video comment or fork.

### Beyond the video

- The video’s “ask your AI to install it” is convenient. Pair it with a rule: the agent shows the plan, you read it, then approve.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| npx asks to download a package | Normal | Type y. npm’s package download approval and REA’s setup approval are separate. |
| Agent does not list REA tools | Not restarted, or Claude Desktop overwrote the registration | Quit the agent fully, restart, ask it to check REA. Quit Claude Desktop before running setup. |
| “No AI agent is connected yet” | No client selected in setup | Run setup again, select the agent with Space, press Enter. |
| doctor shows healthy: false | Missing analysis engine or wrong Node version | Read its remediation text. For native targets install or configure Ghidra, Hopper or IDA. |
| Ghidra not found | GHIDRA_INSTALL_DIR is not set | Install JDK 25+ and Ghidra 12.2+, then set the variable to the release folder. |
| npm warns about prebuild-install | Transitive dependency | Safe to ignore, per REA’s installation doc. |
| PowerShell blocks npx scripts | Script execution disabled | Use npx.cmd and npm.cmd. |
| Result is a summary only | Output over the agent budget (32 KB default) | Ask for the retained Evidence pages, or read the saved bundle under ~/.cache/rea/evidence. |

## Sources checked

*Each was opened on Dec 14, 2026.*

| Claim | Source | Result |
| --- | --- | --- |
| REA is MIT licensed, open source, active | [github.com/morluto/rea](https://github.com/morluto/rea), [npm rea-agents](https://www.npmjs.com/package/rea-agents) | Verified: MIT, not archived, v7.1.0 (Dec 9, 2026), pushed Dec 14, 2026; not renamed |
| Setup command and requirements | REA README, installation doc, [rea.tools/get-started](https://rea.tools/get-started/) | Verified; approval step and Node versions added |
| Ghidra free since 2019, built by the NSA | [NSA announcement](https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/1775584/ghidra-the-software-reverse-engineering-tool-youve-been-waiting-for-is-here/), [repo](https://github.com/NationalSecurityAgency/ghidra) | Verified: released Mar 5, 2019, source in April 2019, Apache 2.0; latest release Ghidra 12.2 (Oct 22, 2026) |
| IDA “came out in 1991” | [Hex-Rays history](https://hex-rays.com/blog/ida-celebrating-30-years-of-binary-analysis-innovation) | Verified: first release May 21, 1991 |
| Hopper “from 2011” | [Nibble Security interview](http://blog.nibblesec.org/2014/07/five-questions-with-vincent-benony.html), AlternativeTo | Approximately: about 2011 per search sources; not checked to the day |
| macOS licence forbids reverse engineering | [Apple macOS Tahoe licence](https://www.apple.com/legal/sla/docs/macOSTahoe.pdf) | Verified, with a carve-out where law prohibits the restriction |
| Black Ops Zombies browser port | [TalkEsport guide](https://www.talkesport.com/guides/how-to-play-black-ops-1-zombies-in-browser/) (updated Dec 13, 2026) | Port gone: HTTP 451 after an Activision DMCA notice to Cloudflare |
| Adobe and Microsoft clones | [Ars Technica, Oct 7, 2026](https://arstechnica.com/ai/2026/10/software-is-over-bold-ai-developer-takes-aim-at-adobe-with-open-source-clones/), [BlockBeats](https://en.theblockbeats.news/flash/371359), [Luca Di Domenico](https://lucadidomenico.studio/en/blog/artcraft-adobe-office-clones-clean-room-not-rea) | Real, but described as clean-room and “super early alpha”; the developer says he did not use REA |

## Caveats: where the video departs from best practice, and what is unverified

- **Legal check comes late.** The demo (4:10) comes before the legal discussion (7:06). This guide puts it first.
- **Install is shown as one sentence.** The video omits the Node.js requirement, the approval plan, the restart, and the need for Ghidra, Hopper or IDA on native apps like Notes.
- **Patent claim is reversed.** See Step 11.
- **Personal use is not risk-free.** Licence terms can still apply to “use it on your own”.
- **Adobe and Microsoft clones.** The video places them next to REA. Reports say they are clean-room rewrites and the developer says he did not use REA; Ars Technica describes them as AI-powered reverse engineering of the look, feel and function, and says they are far from finished.
- **“Nobody knows who made” the Black Ops port.** TalkEsport reports a developer, Luckey Faraday, saying Activision filed DMCA notices on his AI-assisted Call of Duty browser projects including a Kino der Toten recreation. I could not confirm that his project is the same one as the vel.gg link the video refers to.
- **Unverified:** Halo and Mario merged with REA; Apple TV remotes reverse engineered in 45 minutes; the Notes side-by-side (no code or repo shown); Activision’s “definitely didn’t approve it” statement; the exact Notes run in the video (it did not show which engine was used, how long it took, or the licence terms).
- **Not tested:** I did not run REA against a native macOS app or install Hopper, Ghidra or IDA in the lab, so the Notes demo is not reproduced.

## Final checklist

- [ ] I know why I may analyse the target and what I will do with the result.
- [ ] I read the target’s licence and did not touch DRM, licence checks or anti-cheat.
- [ ] Node.js version is supported and I run setup from a trusted folder.
- [ ] I reviewed the setup plan (or a dry run) before approving it.
- [ ] I restarted the agent and the doctor check says healthy.
- [ ] A licensed analysis engine is installed if the target is native.
- [ ] I practised on REA’s notes example first.
- [ ] My prompt asks for one narrow feature, with evidence and unknowns.
- [ ] I wrote the spec in my own words and removed copied names, strings and assets.
- [ ] Tests exist and the build uses my own design.
- [ ] I did not publish or sell a rebuild without legal advice and a clean-room process.
- [ ] Untrusted programs were analysed in a disposable machine.

## Video chapters

| Time | Chapter | Used in |
| --- | --- | --- |
| [0:00](https://youtu.be/8DF7IS0I2Vo?t=0) | Buying isn’t owning | Intro |
| [0:25](https://youtu.be/8DF7IS0I2Vo?t=25) | What is Reverse Engineer Anything? | Step 2 |
| [1:59](https://youtu.be/8DF7IS0I2Vo?t=119) | How REA works | Steps 2 and 5 |
| [3:19](https://youtu.be/8DF7IS0I2Vo?t=199) | How to install it (just ask your AI) | Steps 3 and 4 |
| [4:10](https://youtu.be/8DF7IS0I2Vo?t=250) | Rebuilding the Mac Notes app | Steps 7 to 9 |
| [5:35](https://youtu.be/8DF7IS0I2Vo?t=335) | Reverse engineering isn’t new | Step 2 |
| [6:42](https://youtu.be/8DF7IS0I2Vo?t=402) | The GitHub hype | Step 2 |
| [7:06](https://youtu.be/8DF7IS0I2Vo?t=426) | Is it legal? | Steps 1 and 11 |
| [7:45](https://youtu.be/8DF7IS0I2Vo?t=465) | Black Ops Zombies in your browser | Step 11 |
| [9:19](https://youtu.be/8DF7IS0I2Vo?t=559) | What this means for software | Steps 10 and 11 |
| [11:28](https://youtu.be/8DF7IS0I2Vo?t=688) | Building is the new owning | Step 10 |

*Not legal advice. Guide built Dec 14, 2026 from the video transcript, the REA repository and documentation, and the sources above.*
