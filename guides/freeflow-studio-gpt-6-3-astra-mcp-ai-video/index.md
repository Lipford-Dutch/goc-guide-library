---
title: "GPT-6.3 Astra + FreeFlow Studio via MCP: Timed Cloud-GPU AI Video Workflow, Step by Step and Fact-Checked"
source_url: "https://youtu.be/-qwrEh-h36Q"
source_type: youtube
author: "Zerø Limit AI"
channel: "Zerø Limit AI"
topics: ["ai-video", "mcp", "chatgpt", "cloud-gpu", "runpod"]
tags: ["ai-video", "freeflow", "mcp", "gpt-6.3-astra", "chatgpt", "runpod", "ltx-2.5", "minimax-h3", "fact-check", "video"]
difficulty: intermediate
date: 2026-12-20
standards_cited: ["Model Context Protocol (MCP) remote servers with OAuth", "OpenAI Help Center: Connecting custom MCP servers in ChatGPT", "Runpod GPU pricing (A100 PCIe, billed per second)", "LTX-2.x Community License Agreement", "MiniMax H3 Community License Agreement (territory clause)", "FTC Endorsement Guides, 16 CFR Part 255", "YouTube altered or synthetic content disclosure"]
duration: "17:10"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/9fef303d-936c-46f4-9b24-9f8629b371ae"
pdf: guide.pdf
---

# GPT-6.3 Astra + FreeFlow Studio via MCP: Timed Cloud-GPU AI Video Workflow, Step by Step and Fact-Checked

Based on Zerø Limit AI's video "Run UNLIMITED AI Videos With NEW GPT-6.3 Astra — No GPU, No Monthly Fees!" (17:10, published Dec 12, 2026). The video shows FreeFlow Studio, a browser tool that rents a cloud GPU from your own RunPod account by the hour, connected to ChatGPT (GPT-6.3 Astra) through MCP so the assistant can plan scenes and submit renders. This guide turns the demo into numbered steps and checks its claims against FreeFlow's, Runpod's, OpenAI's and the model vendors' own pages. Several on-screen details, visible only in the video frames, change the picture.

**PDF:** [Download this guide (PDF)](guide.pdf)

## At a glance

| Metric | Value | Detail |
| --- | --- | --- |
| Video | **17:10** | Zerø Limit AI, published Dec 12, 2026; ends with the discount code STUDIO5 (frame at 16:25) |
| Software cost | **$19.99 once** | "$0/month" is true only for the monthly fee; FreeFlow Studio is a one-time purchase (Whop lists $19.99, "50% off $39.99") |
| GPU cost | **$2.09/hr** | NVIDIA A100 80GB PCIe, as shown in Studio; Runpod lists $2.09/hr on Secure Cloud, billed per second, including setup time |
| Engine actually used | **H3 Fast** | The prompt asked for LTX-2.5, but the machine was started with H3 only; every queue item and result reads "H3 Fast" (frames) |

| | |
| --- | --- |
| **Source video** | Zerø Limit AI, "Run UNLIMITED AI Videos With NEW GPT-6.3 Astra — No GPU, No Monthly Fees!", 17:10, Dec 12, 2026. [youtu.be/-qwrEh-h36Q](https://youtu.be/-qwrEh-h36Q) |
| **Transcript** | Full transcript with per-line timestamps from youtube-transcript-api. Key frames were inspected because several important details (engine, balance, spending limit, plan table) appear only on screen. "Frame" notes below mark details taken from the picture rather than the narration. |
| **Checked on** | Dec 20, 2026: FreeFlow home page and MCP page, the Whop listing linked in the description, Runpod pricing, OpenAI's custom MCP help article, LTX licensing page, MiniMax H3 licence, and CNBC's GPT-6.3 Astra report. |

> **Read this before you buy or render.** "$0/month" is not "$0": you pay $19.99 once for Studio, then pay RunPod for GPU time (about $1 for 30 minutes). The narration says the demo used "just $1", but the RunPod balance on screen was **$24.27**, and the **$1.64** figure is the spending cap Studio asked the user to allow for a 30-minute session. The prompt asked for **LTX-2.5**, yet the clips were rendered with **MiniMax H3 Fast**. The MiniMax H3 Community License excludes the European Union, the United Kingdom, the Republic of Korea and the United States; FreeFlow's own FAQ says to use LTX-2.5 in those regions. The demo also did not produce a finished one-minute film: the assistant reported that it could assemble the six clips "into one film", and no assembled film is shown. Finally, custom MCP servers in ChatGPT are not on every plan. This is not legal advice.

## Overview

**What the video shows.** After a sales-style intro, the presenter signs in to FreeFlow, opens Studio, connects ChatGPT through Studio's MCP setup, connects a RunPod account, starts a 30-minute GPU session, asks GPT-6.3 Astra for a one-minute, six-scene "Paper Boat" film in 16:9, queues the scenes, reviews and downloads clips, and stops the machine. It then tours characters, picture and voice inputs, the assistant list and pricing.

**What this guide adds.** Exact costs read from the screen, the engine mismatch, licence territory limits, ChatGPT plan limits for custom MCP servers, MCP security basics, prompt preparation, download and retention habits, and a sign-off checklist.

**The workflow at a glance**

```mermaid
flowchart LR
  A[1 Buy Studio, sign in, connect RunPod] --> B[2 Connect assistant via MCP, optional]
  B --> C[3 Prepare scene prompts before the clock starts]
  C --> D[4 Choose engine and session length, approve cap, start]
  A --> C
  D --> E{5 Right engine loaded and licensed for your region?}
  E -- No --> D
  E -- Yes --> F[6 Queue scenes and review each clip]
  F --> G[7 Download clips, stop machine, confirm deletion]
```


**How the pieces connect**

```mermaid
flowchart TD
  U[You, in a browser] --> C[ChatGPT, Claude or Gemini CLI]
  U -- manual prompts --> S[FreeFlow Studio]
  C -- MCP over HTTPS with OAuth --> S
  S -- starts and stops the GPU --> R[RunPod A100 80GB, paid from your balance]
  R -- rendered clips --> S
  S -- download clips before stopping --> U
```

## Prerequisites

| Item | What the video / vendor says | Notes |
| --- | --- | --- |
| FreeFlow account | Sign in, then Studio or Finder ([2:02](https://youtu.be/-qwrEh-h36Q?t=122)) | Studio is a one-time purchase; the MCP is included in Finder ($9.99 once) and Everything ($19.99 once), per FreeFlow's MCP page |
| RunPod account and credit | "Connect your RunPod account… add a small balance" ([4:03](https://youtu.be/-qwrEh-h36Q?t=243)) | GPU time is "paid directly to RunPod" (Studio panel). Budget for setup time too: FreeFlow says RunPod bills "while the machine is on, including setup" |
| A device with a browser | No GPU needed | Works on laptop or phone, per FreeFlow |
| An AI assistant (optional) | ChatGPT, Claude, Gemini and coding apps ([13:42](https://youtu.be/-qwrEh-h36Q?t=822); frame at 2:48 lists ChatGPT, Claude and "Codex, Claude Code, Gemini CLI, Cursor, Antigravity") | Custom MCP in ChatGPT is web only and plan-dependent; see Step 3 |
| Scene prompts | "Prepare your prompts before your session begins" ([4:25](https://youtu.be/-qwrEh-h36Q?t=265)) | Saves paid GPU minutes |

## Video chapters

| Start | Chapter |
| --- | --- |
| [0:00](https://youtu.be/-qwrEh-h36Q?t=0) | Introduction to FreeFlow |
| [1:13](https://youtu.be/-qwrEh-h36Q?t=73) | Platform Setup and Interface |
| [2:33](https://youtu.be/-qwrEh-h36Q?t=153) | Connecting AI Assistants |
| [3:43](https://youtu.be/-qwrEh-h36Q?t=223) | Starting a GPU Session |
| [5:04](https://youtu.be/-qwrEh-h36Q?t=304) | Generating AI Video Workflow |
| [7:20](https://youtu.be/-qwrEh-h36Q?t=440) | Advanced Features and Tools |
| [10:12](https://youtu.be/-qwrEh-h36Q?t=612) | Queue Management and Results |
| [12:45](https://youtu.be/-qwrEh-h36Q?t=765) | Session Shutdown and Summary |
| [14:20](https://youtu.be/-qwrEh-h36Q?t=860) | Workflow Flexibility and MCP |
| [15:14](https://youtu.be/-qwrEh-h36Q?t=914) | Pricing and Final Thoughts |

## Step-by-step guide

### Step 1. Separate the pitch from the workflow ([0:00](https://youtu.be/-qwrEh-h36Q?t=0)–[1:13](https://youtu.be/-qwrEh-h36Q?t=73))

- **What:** Understand what is being sold: timed cloud-GPU sessions instead of per-clip credits, plus an optional AI-assistant connection.
- **How:** Note the claims: "over $100 every month" on other generators, "zero dollars a month", "unlimited", no GPU. Write down what you would actually pay: the one-time Studio price plus GPU time.
- **Why:** "Unlimited" here means no per-video counter inside the time you booked, not free. FreeFlow's FAQ says: "Turn your machine on and make as many videos as fit in your time. You only pay for the time it is on."
- **Common mistakes:** Treating "$0/month" as free; comparing against a $100/month plan without pricing your own usage; assuming the description's "$0/MONTH STUDIO SUBSCRIPTION" means no purchase.

### Step 2. Sign in and open Studio ([2:02](https://youtu.be/-qwrEh-h36Q?t=122)–[2:30](https://youtu.be/-qwrEh-h36Q?t=150))

- **What:** Get to the Studio workspace.
- **How:** Click sign in. The home screen has two sections, **Studio** and **Finder**. Finder helps discover free AI tools; Studio generates videos. Open Studio.
- **Why:** The Finder MCP and the Studio connection are different things. FreeFlow's MCP page says the Finder MCP "does not make videos or images".
- **Common mistakes:** Connecting the Finder tool-finder MCP and expecting it to render video; buying twice because sign-in failed (FreeFlow says to use password recovery instead of paying again).

### Step 3. Connect your AI assistant through MCP (optional) ([2:33](https://youtu.be/-qwrEh-h36Q?t=153)–[3:31](https://youtu.be/-qwrEh-h36Q?t=211))

- **What:** Let ChatGPT, Claude or another supported assistant talk to Studio.
- **How:** Click the setup / **Connect AI** option, copy the connection link, open it in a new tab and follow the instructions. Back in the assistant, paste the connection-check prompt shown on the site: "check my FreeFlow Studio connection". The presenter uses GPT-6.3 Astra. The reply is a status table (frame at 5:30): MCP connection Connected, Account access Verified, Saved projects Accessible, GPU machine Off, **AI spending limit $0.00**, and available models H3 Fast, H3 Quality, H3 Cinema and LTX-2.5.
- **Why:** The assistant can plan scenes and submit jobs, but the spending limit of $0.00 means the assistant cannot start a paid machine; the presenter must start it in Studio (frame at 6:12: "Your $0 AI spending limit means only you can start the new machine").
- **Common mistakes:** Skipping the connection check; assuming the assistant can start or pay for the GPU; connecting from a phone app (OpenAI says custom MCP servers are web only).

**ChatGPT plan check (not covered in the video).** OpenAI's help article says "Custom MCP server connections and full MCP support are available for ChatGPT Business and Enterprise/Edu customers on ChatGPT web", and that Pro users can connect custom MCP servers "with read/fetch permissions". Its current steps: Plugins → plus → **Add custom MCP server**, then acknowledge the risk warning; Developer Mode no longer needs to be turned on first. If "Add custom MCP server" is missing on your plan, use Studio manually (Step 9).

### Step 4. Connect RunPod and check your balance ([3:43](https://youtu.be/-qwrEh-h36Q?t=223)–[4:12](https://youtu.be/-qwrEh-h36Q?t=252))

- **What:** Link the cloud account that pays for GPU time.
- **How:** In the **Set up** panel, under **Connect your cloud**, follow the steps to connect RunPod and add credit. The panel then shows "RunPod connected" and a balance: **$24.27** in the frame at 3:48.
- **Why:** RunPod bills your own account. Knowing the balance lets you check real spend afterwards.
- **Common mistakes:** Believing the narration's "just $1" ([4:09](https://youtu.be/-qwrEh-h36Q?t=249)); the screen shows more than $24. Leave a little headroom: a 30-minute session asks you to "Allow up to $1.64" (frame at 4:18).

### Step 5. Choose session length, approve the cap and start the machine ([4:12](https://youtu.be/-qwrEh-h36Q?t=252)–[4:22](https://youtu.be/-qwrEh-h36Q?t=262))

- **What:** Start a timed GPU session.
- **How:** Pick **30 min**, **1 hour** or **2 hours**. Tick the box that allows spending up to the shown amount from your RunPod balance, then press **Start machine**. Machine options (frame at 4:18): "Getting ready takes about 6 minutes. The limit allows up to 15 in case RunPod is slow. The machine is an A100 80GB at $2.09 to $2.19 an hour." The box reads "Allow up to $1.64 from my RunPod balance. The machine deletes itself at the time limit."
- **Why:** The time limit is your cost control: the machine deletes itself when time is up.
- **Common mistakes:** Choosing a longer session than you have prompts for; starting before prompts are ready; forgetting that setup minutes are billed.

| Session length | Spend cap shown in the video | Source |
| --- | --- | --- |
| 30 min | up to $1.64 | Frame at 4:18 and at 16:25 |
| 1 hour | up to $2.74 | Frame at 3:48 (1 hour selected) |
| 2 hours | not shown | — |

### Step 6. Prepare prompts while the machine starts ([4:25](https://youtu.be/-qwrEh-h36Q?t=265)–[5:04](https://youtu.be/-qwrEh-h36Q?t=304))

- **What:** Have every scene prompt ready before the GPU is idle.
- **How:** Write the scenes in advance, or have the assistant write them while the machine gets ready. The presenter selects 30 minutes, and the timer shows about 45 minutes while getting ready (frame at 4:32); he says extra time was added.
- **Why:** You pay for time, so writing prompts on the clock wastes money.
- **Common mistakes:** Relying on bonus time; assuming startup is free (FreeFlow says setup is billed).

### Step 7. Brief the assistant with a clear film spec ([5:04](https://youtu.be/-qwrEh-h36Q?t=304)–[5:50](https://youtu.be/-qwrEh-h36Q?t=350))

- **What:** Give the assistant a structured request.
- **How:** The demo asks for "a new film called 'Paper Boat'": a 1-minute realistic cinematic short, 6 scenes, 10 seconds each, LTX-2.5 engine, 16:9 (frame at 5:30). The on-screen plan table (frame at 14:40) lists: Film title Paper Boat; Visual style Realistic cinematic; Total duration 1 minute; Scenes 6; Duration per scene 10 seconds; Engine LTX-2.5; Aspect ratio 16:9; Prompt enhancement Off; Scene continuity Enabled for scenes 2–6; scene 01 continue-from-previous Off, scene 02 On.
- **Why:** A fixed spec (length, scene count, aspect ratio, engine) stops the assistant inventing settings.
- **Common mistakes:** Not stating the engine; not checking afterwards which engine actually rendered (see Step 8).

| Plan item | Demo value |
| --- | --- |
| Film title | Paper Boat |
| Scenes × length | 6 × 10 seconds = 1 minute |
| Engine requested | LTX-2.5 |
| Engine rendered (frames) | H3 Fast |
| Aspect ratio | 16:9 |
| Prompt enhancement | Off |
| Scene continuity | Enabled for scenes 2–6 |

### Step 8. Confirm the machine is ready and check which engine is loaded ([5:50](https://youtu.be/-qwrEh-h36Q?t=350)–[6:18](https://youtu.be/-qwrEh-h36Q?t=378))

- **What:** Start generating only when the machine is ready, and verify the model.
- **How:** Wait for **Ready** in "Your cloud machine". Tell the assistant "yes get started". In the frames at 6:12–6:32, the assistant reports: "Studio shows a running A100 with only H3 ready" and "Studio rejected scene 1 because the running machine was started with H3 only." It offers an LTX-2.5 session instead, noting the 30-minute limit and $1.64 maximum. The user replies "Generate it with H3". Later queue items and results are labelled "H3 Fast · 10 s".
- **Why:** The engine decides quality, speed and **licence**. MiniMax H3's licence excludes the US, EU, UK and South Korea; FreeFlow says to use LTX-2.5 in those regions.
- **Common mistakes:** Accepting a substitute engine without checking its licence for your country; assuming the narration ("specify the LTX 2.5 engine") matches what rendered.

```mermaid
flowchart TD
  A[Requested engine in prompt] --> B{Machine loaded that engine?}
  B -- Yes --> C[Generate]
  B -- No --> D{Is the loaded engine licensed where you live and for your use?}
  D -- Yes --> E[Accept knowingly, note it in your records]
  D -- No or unsure --> F[Stop machine, restart with the licensed engine]
```

### Step 9. Queue scenes and let the machine work through them ([6:18](https://youtu.be/-qwrEh-h36Q?t=378)–[7:20](https://youtu.be/-qwrEh-h36Q?t=440), [8:18](https://youtu.be/-qwrEh-h36Q?t=498)–[8:30](https://youtu.be/-qwrEh-h36Q?t=510))

- **What:** Submit several scenes so they wait in line and render one after another.
- **How:** Either ask the assistant to queue them or type into Studio and press **Generate**; "It waits in line and starts by itself". The frame at 7:05 shows "Waiting in line (5)", each item "H3 Fast · 10 s". The presenter recommends "stacking your prompts".
- **Why:** A full queue keeps the paid GPU busy.
- **Common mistakes:** Rendering one clip and waiting; queueing more than fits in the remaining time. The frames show each 10-second H3 Fast clip taking about 150–318 seconds ("done in 179 s", "done in 318 s").

### Step 10. Use characters, pictures and voice for consistency ([7:20](https://youtu.be/-qwrEh-h36Q?t=440)–[8:00](https://youtu.be/-qwrEh-h36Q?t=480))

- **What:** Keep a recurring character recognisable and drive shots from references.
- **How:** Open **Characters** to save a character once; in Studio, type @ and its name (frame at 10:50 shows a saved character "maya"). **Use my picture** starts a video from an uploaded image; **Use my voice** uploads a voiceover for speech. Reuse the same character name in later prompts.
- **Why:** Repeating one saved reference is more reliable than re-describing a face each time.
- **Common mistakes:** Uploading photos or voices of real people without their permission; expecting perfect consistency (a Whop reviewer notes "room for improvement in… facial realism").

### Step 11. Review and download every finished clip ([8:04](https://youtu.be/-qwrEh-h36Q?t=484)–[11:20](https://youtu.be/-qwrEh-h36Q?t=680))

- **What:** Check quality and save files.
- **How:** Play each result, then press **Download**. The presenter says the platform "keeps your finished videos for up to seven days" ([10:55](https://youtu.be/-qwrEh-h36Q?t=655)). After the machine stops, the frame at 13:20 shows "Machine deleted, video no longer available" on some tiles, so download before stopping.
- **Why:** Cloud copies are temporary and tied to the machine.
- **Common mistakes:** Stopping the machine first; trusting the assistant's review. In the frames the assistant reviews frames and audio itself; watch every clip yourself.

### Step 12. Stop the machine and confirm it is gone ([12:43](https://youtu.be/-qwrEh-h36Q?t=763)–[13:04](https://youtu.be/-qwrEh-h36Q?t=784))

- **What:** End billing.
- **How:** Download everything, then click **Stop machine**. The panel says "Stopping deletes the machine so you stop paying." You can start another session later.
- **Why:** You pay while the machine is on.
- **Common mistakes:** Walking away with the machine running (it does delete itself at the time limit); forgetting to check the RunPod balance afterwards.

### Step 13. Check the real cost and decide on the purchase ([15:14](https://youtu.be/-qwrEh-h36Q?t=914)–[16:25](https://youtu.be/-qwrEh-h36Q?t=985))

- **What:** Work out total cost.
- **How:** Add the one-time Studio price ($19.99 on the linked Whop page) to GPU time. On screen the balance went from $24.27 (3:48) to $23.35 (13:20 and 16:25), about $0.92 across the demo, which appears to include more than one machine start. The GPU rate shown is $2.09 per hour. How many separate machine starts the demo used is not stated, so treat $0.92 as the on-screen change, not a measured cost per session.
- **Why:** "One-time" refers only to the software fee.
- **Common mistakes:** Counting only the "$1" figure; ignoring the assistant's own subscription if you use a paid plan.

| Cost item | Amount | Source |
| --- | --- | --- |
| FreeFlow Studio | $19.99 once (Whop shows $39.99 crossed out) | Whop listing linked in the description; FreeFlow FAQ |
| FreeFlow Finder (MCP, tool finder) | $9.99 once | FreeFlow MCP page |
| GPU time | $2.09/hr A100 PCIe (Studio shows $2.09–$2.19) | Runpod pricing; Studio frames |
| 30-minute session cap | up to $1.64 | Studio frame |
| Demo spend seen on screen | about $0.92 ($24.27 → $23.35) | Frames at 3:48, 13:20, 16:25 |
| Discount code shown | STUDIO5 | Frame at 16:25 |

## Beyond the video: best-practice additions

1. **Pick the engine for your country before you start.** MiniMax H3's Community License limits use to the "Applicable Territory", which excludes the EU, UK, Republic of Korea and USA. FreeFlow's FAQ says "Use LTX-2.5 in the EU, UK, South Korea or the USA." If you are in one of those places, start the machine with LTX-2.5 and do not accept an H3 fallback without checking.
2. **Check commercial-use terms.** FreeFlow says it "doesn't claim ownership" and that commercial use "depends on the model licence and what's in your video". LTX-2.x is free for entities under $10,000,000 annual revenue, subject to its terms and use restrictions; larger entities need a paid agreement.
3. **Treat MCP connections as permissions, not just links.** OpenAI warns that connecting to unsafe or untrusted MCP servers can increase exposure to risks including prompt injection, and labels custom MCP servers elevated risk. Connect only servers you trust, review the tool list, and keep confirmation prompts on for actions that spend money or delete things.
4. **Keep the assistant from spending.** The demo's $0.00 AI spending limit is a good default: you start the machine yourself.
5. **Revoke access you no longer use.** Disconnect the assistant and RunPod (Studio shows a **Disconnect** button) when you are done with the tool.
6. **Consent and likeness.** Only upload pictures or voices of people who agreed, and don't imitate real people or copyrighted characters.
7. **Label synthetic media where required.** Platforms such as YouTube ask creators to disclose realistic altered or synthetic content; check the rules of wherever you publish.
8. **Plan for assembly.** Six 10-second clips are not a film until they are trimmed and joined with audio in an editor. Budget time for that.
9. **Keep a session log.** Record date, engine, session length, balance before and after, and which clips you kept. It makes costs and licence choices auditable.
10. **Disclosure awareness.** The video links a purchase page and shows a discount code. The FTC's Endorsement Guides expect material connections to be disclosed; look for that disclosure when judging reviews.

## Standards and sources

| Source | What it supports |
| --- | --- |
| [FreeFlow home page](https://freeflowai.app/) | $19.99 one-time price; RunPod bills while the machine is on, including setup; auto shut-off; LTX-2.5 advice for EU, UK, South Korea, USA |
| [FreeFlow MCP page](https://freeflowai.app/mcp.html) | MCP server `https://freeflowai.app/api/mcp`, OAuth; Finder $9.99 / Everything $19.99; the Finder MCP does not make videos; ChatGPT setup on the web |
| [Whop: FreeFlow Studio](https://whop.com/freeflowai/freeflow-everything/) | "$0/Month", $19.99 once, about $2 an hour cloud cost |
| [Runpod pricing](https://www.runpod.io/pricing) | A100 PCIe $2.09/hr on Secure Cloud, billed per second |
| [OpenAI: Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) | Plan availability, Plugins → Add custom MCP server, prompt-injection warning, web only |
| [LTX licensing](https://ltx.io/model/license) | LTX-2.x Community License; free under $10M annual revenue, with restrictions |
| [MiniMax H3 licence](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) | Excluded territories: EU, UK, Republic of Korea, USA |
| [CNBC on GPT-6.3 Astra](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html) | Model announced Dec 11, 2026, matching "just dropped yesterday" |
| FTC Endorsement Guides, 16 CFR Part 255 | Disclosure of material connections |

## Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| "Add custom MCP server" missing in ChatGPT | Plan or workspace role does not allow it; mobile app | Use ChatGPT on the web; check plan/workspace permissions; otherwise prompt Studio manually |
| Connection check fails | Connector not installed or enabled; approval not finished | Finish installing, enable its tools, start a new chat, type @ and select it (FreeFlow MCP page) |
| Assistant won't start the machine | AI spending limit is $0.00 | Start the machine yourself in Studio |
| Scene rejected for the wrong engine | Machine started with a different model loaded | Stop and restart with the engine you need, or knowingly accept the loaded one after checking its licence |
| "Found Studio sign-in requirement" / assistant uses the browser | Connector could not do a step (frame at 6:32 and 8:40) | Do that step yourself in Studio; check continuity options on the website |
| Continuity between scenes missing | Connector cannot set "continue from previous scene" (frame at 8:40) | Set scene continuity in the Studio website, or use **Continue** on a finished clip |
| Machine slow to get ready | RunPod capacity | Studio allows up to 15 minutes; prepare prompts meanwhile |
| Clips missing after stopping | Machine deleted with its copies | Download before stopping; keep files within the stated 7-day window |
| Balance dropping while idle | Machine still running, setup time billed | Stop the machine; check the RunPod balance |

## Caveats: where the video departs from best practice, and what is unverified

| Claim or moment | What the evidence shows | Status |
| --- | --- | --- |
| "No monthly fees", "$0/month" | No monthly fee, but $19.99 one-time plus GPU time | Misleading if read as free |
| "using just $1" ([4:09](https://youtu.be/-qwrEh-h36Q?t=249), [15:53](https://youtu.be/-qwrEh-h36Q?t=953)) | Balance on screen $24.27; $1.64 is the 30-minute spend cap | Contradicted by frames |
| "specify the LTX 2.5 engine" ([5:12](https://youtu.be/-qwrEh-h36Q?t=312)) | Machine had only H3; user chose "Generate it with H3"; results labelled H3 Fast | Contradicted by frames; licence implications not mentioned |
| "entire AI movie" / one-minute film | Six separate 10-second clips; assistant says it can check whether it can assemble them; no assembled film shown | Overstated |
| "unlimited" | Unlimited only within paid session time | Needs context |
| Extra time (30 min showing about 45) | Shown on screen; reason not explained | Unverified |
| Videos kept up to seven days | Narration only; frames show clips unavailable after machine deletion | Partly unverified; download early |
| Control "from your phone" | FreeFlow says it works on a phone; OpenAI says custom MCP setup in ChatGPT is web only | Depends on assistant and device |
| Works with "free options" of assistants | Not demonstrated | Unverified |
| GPT-6.3 Astra "dropped yesterday" | CNBC reported the announcement on Dec 11, 2026 | Consistent |
| GPU price | $2.09/hr on screen matches Runpod's listed A100 PCIe price | Verified |

## Final checklist

- [ ] I know the total cost: $19.99 once plus GPU time at about $2.09/hr.
- [ ] I checked which engine is licensed where I live and for my intended use.
- [ ] I confirmed my ChatGPT/assistant plan supports custom MCP servers on the web, or I will prompt Studio manually.
- [ ] I ran the connection check and noted the AI spending limit.
- [ ] I connected RunPod and recorded the balance before starting.
- [ ] I prepared all scene prompts before starting the machine.
- [ ] I chose the session length, approved the spend cap and started the machine myself.
- [ ] I confirmed the machine loaded the engine I asked for.
- [ ] I queued scenes and kept the GPU busy.
- [ ] I reviewed every clip myself.
- [ ] I downloaded every clip I want to keep before stopping.
- [ ] I stopped the machine and confirmed it was deleted.
- [ ] I recorded the balance after and logged engine, time and cost.
- [ ] I got consent for any real person's picture or voice, and will label synthetic media where required.
