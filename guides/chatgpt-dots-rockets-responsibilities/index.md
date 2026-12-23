---
title: "ChatGPT Dots and the ROCKETS Framework: Handing an Always-On Agent Real Responsibilities, Step by Step"
source_url: "https://youtu.be/djB-2L5STiA"
source_type: youtube
author: "Riley Brown"
channel: "Riley Brown"
topics: ["ai-agents", "chatgpt", "automation", "productivity"]
tags: ["chatgpt", "dots", "openai", "ai-agents", "rockets-framework", "delegation", "scheduled-tasks", "codex", "video"]
difficulty: beginner-to-intermediate
date: 2026-12-23
standards_cited: ["OpenAI ChatGPT Learn: Meet dots", "OpenAI ChatGPT Learn: Tasks and memory (recurring tasks)", "OpenAI ChatGPT Learn: Control your dot (custom rules, stop work)", "OpenAI ChatGPT Learn: Connect computers and apps to your dot", "OpenAI Help Center: Dots privacy, security, and safety FAQs", "FTC Endorsement Guides, 16 CFR Part 255"]
duration: "20:29"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/50b462b8-38b2-416e-a1f9-8ef9eadb11f9"
pdf: guide.pdf
---

# ChatGPT Dots and the ROCKETS Framework: Handing an Always-On Agent Real Responsibilities, Step by Step

**PDF:** [Download this guide (PDF)](guide.pdf)

Based on Riley Brown's video "I Finally Understand ChatGPT Dots (It's Scary Good)" (20:29, published Dec 4, 2026, sponsored by OpenAI). The video shows how to stop giving ChatGPT's always-on "dot" agent one-off tasks and instead hand it ongoing responsibilities, each written as one row of seven fields in a Google Sheets template: the ROCKETS framework. This guide turns the walkthrough into numbered steps, fills in details that appear only on screen or in the linked template, and checks the product claims against OpenAI's own dots documentation.

## At a glance

| Metric | Value | Detail |
| --- | --- | --- |
| Video | **20:29** | Riley Brown, published Dec 4, 2026; 12 chapters; description links the ROCKETS Google Sheet template |
| Framework | **7 fields** | Responsibility, Operations and scope, Cadence and triggers, Key result, Engagement, Term, Status: one row per job |
| Worked examples | **3** | Keep the editor unblocked; track a work trial; make clips of every new YouTube video |
| Who gets a dot | **Plus and up** | OpenAI: dots are on Pro, Business, Enterprise, and rolling out to Plus since Dec 2, 2026; not on Free or Go; 18+ |

| | |
| --- | --- |
| **Source video** | Riley Brown, "I Finally Understand ChatGPT Dots (It's Scary Good)", 20:29, Dec 4, 2026. [youtu.be/djB-2L5STiA](https://youtu.be/djB-2L5STiA) |
| **Companion template** | The [ROCKETS Google Sheets template](https://docs.google.com/spreadsheets/d/1GiyLyVMQPzhSSjCchDIZ1h2mFmseRIhhNjlQRZmx52g/edit?gid=0) linked in the description (Instructions, ROCKETS, Examples and Prompts tabs). It is credited as "Based on Nick Baumann's post". |
| **Transcript and frames** | YouTube blocked caption downloads from the box (HTTP 429 and a bot check). The transcript came from the public SozAI transcript page, which gives timestamps only at paragraph starts, so step times below are linked to the video's own chapter markers and to approximate points inside chapters. Key frames were pulled from the downloaded video; "frame" notes mark details seen only on screen. |
| **Checked on** | Dec 23, 2026: the ROCKETS template, OpenAI's ChatGPT Learn pages for dots (Meet dots, Tasks and memory, Computers and apps, Control your dot), the OpenAI Help Center dots privacy and safety FAQ, OpenAI's GPT-6.1 Sol announcement, and Tella's MCP page. |

!!! warning "Read this first"

    The video is sponsored by OpenAI, so treat its enthusiasm as marketing. Three points matter in practice. First, changing a row's Status in the sheet does not by itself stop anything: OpenAI says pausing a dot "doesn't stop every delegated task or cancel future scheduled runs", so schedules must be cancelled in Scheduled separately. Second, texting a dot is a Pro beta in the U.S., Canada and Mexico, not a feature every plan has. Third, the video's sheet shows the work-trial row ending after 14 days (frame at 14:10), while the narration later says "until Jan 1"; the public template uses "Until Jan 1".

## Overview

The core idea. A task is something you ask for once and may have to repeat; you are the one who has to remember to ask again. A responsibility is a job you hand off, and the agent remembers to do it, checks on its own schedule, acts within limits you set, and tells you what matters ([3:14](https://youtu.be/djB-2L5STiA?t=194)). The example contrast on screen: "Update the deck and send it to Jamie" (task) versus "You are now responsible for managing all blockers for my video editor" (responsibility) (frame at 4:00).

What the video shows. A short tour of what a dot can do (its own computer and browser, plugins, Slack, text and app channels, voice, memory, Codex sessions, computer use on several computers), the tasks-versus-responsibilities idea, the seven ROCKETS fields, three responsibilities filled into a sheet, a test run where the dot starts a Codex session on the presenter's Mac to cut clips, and advice to start with one or two responsibilities.

What this guide adds. Plan and channel limits, how OpenAI's approvals and custom rules map onto the "Operations and scope" field, how to really stop a responsibility (pause versus cancel), least-privilege access, prompt-injection risk, usage limits for frequent checks, and a sign-off checklist.

**How the pieces connect**

```mermaid
flowchart LR
  U[You] -- chat, call, Slack or text --> D[Your dot]
  SH[ROCKETS sheet: one row per job] -. read by .-> D
  D --> CL[Its own cloud computer and browser]
  D --> AP[Connected apps and plugins]
  D --> LC[Your connected computers]
  D --> CX[Codex or Work tasks]
  D -- updates and approval requests --> U
```

The workflow at a glance

```mermaid
flowchart TD
  A["1 Audit what the dot already tracks"]
  B["2 Pick one pain point"]
  C["3 Fill one ROCKETS row"]
  D["4 Hand off and run a test"]
  E{"5 Test run checked and correct?"}
  F["6 Set Status Active, add check link"]
  G["7 Review Fridays, refine Key result"]
  A --> B
  B --> C
  C --> D
  D --> E
  E -->|"No: fix"| C
  E -->|"Yes"| F
  F --> G
  G -.->|"corrections become rules"| C
```

## Prerequisites

| Item | What the video shows | Notes (verified) |
| --- | --- | --- |
| A ChatGPT plan with dots | "Your ChatGPT subscription now comes with a persistent and useful AI agent"  [0:29](https://youtu.be/djB-2L5STiA?t=29) | OpenAI's Meet dots page: Pro is available; Plus is "rolling out gradually"; Business and Enterprise depend on workspace settings; users must be 18+. Not every subscription has a dot yet. |
| A copy of the ROCKETS template | Template linked in the description  [0:29](https://youtu.be/djB-2L5STiA?t=29) | Use File > Make a copy, or the one-step copy link on the Instructions tab, so you edit your own copy. |
| Connected apps the job needs | Slack, Gmail, Notion, ClickUp, GitHub, YouTube | Plugins are connected in ChatGPT's Plugins tab; the dot follows the permissions you granted (for example, read email without sending). |
| Optional: your own computer(s) | Dot settings show a MacBook Pro and a Mac mini connected (frames at 2:40 and 18:20) | Local access starts turned off and is granted from the ChatGPT desktop app on that computer with Allow access. The computer must be online with the ChatGPT app open. |
| Optional: texting | Blockers are sent "over text" as well as in the thread  [10:48](https://youtu.be/djB-2L5STiA?t=648) | Texting is rolling out in beta to ChatGPT Pro users in the U.S., Canada and Mexico. |
| Optional: Tella MCP for clips | "To get video footage, use TeleMCP" (auto-caption spelling)  [15:10](https://youtu.be/djB-2L5STiA?t=910) | Tella publishes a hosted video-editing MCP server for ChatGPT, Codex and others, connected with OAuth. |

## The ROCKETS fields

The on-screen framework card (frame at 7:30) and the template define seven fields, one row per job.

| Field | Question to answer | Example from the video's editor row |
| --- | --- | --- |
| R: Responsibility | What am I handing off, and what outcome do I want? | Keep my editor unblocked. |
| O: Operations and scope | Where to look, what it can do alone, and what needs my approval. | Check editor handoffs for missing access, footage or instructions. Alert Riley; don't change permissions or contact others without instruction. Slack, Gmail, Notion (Scripts), ClickUp (Deals). |
| C: Cadence and triggers | What to watch for, or when to check. Include the time zone. | Every 30 minutes, including overnight. |
| K: Key result | What a good result looks like and how it checks its own work. | Each blocker has a clear action and source. Stop reminders only after Riley or later evidence confirms resolution. |
| E: Engagement | When to message me, where, and when to stay quiet. | Urgent alert in normal thread and over text, missing item, action and link. Repeat unresolved blockers; stay quiet when clear. |
| T: Term | When to stop, or when we look at it again. | Ongoing. |
| S: Status and execution | Proposed, active, blocked, paused or done, with proof. | On / verified (the video's sheet uses an On/Off dropdown; the template uses Proposed, Active, Blocked, Paused, Done). |

## Step-by-step guide

### Step 1. Know what your dot is and what it can reach (0:33-3:14)

- What: Understand the agent you are about to give jobs to.
- How: A dot is ChatGPT's always-on agent, available in the web, mobile and desktop apps ([0:33](https://youtu.be/djB-2L5STiA?t=33)). The presenter lists its own computer, browser, plugins, channels (Slack, text, the ChatGPT app), real-time voice, memory, and the ability to start Codex sessions ([1:57](https://youtu.be/djB-2L5STiA?t=117)). His dot's settings show two connected Macs (frame at 2:40).
- Why: The scope and approval fields only make sense once you know which tools and machines the agent can touch.
- Common mistakes: Assuming every ChatGPT plan includes a dot; assuming the dot can use your laptop (local access starts turned off); assuming texting works on every plan.

### Step 2. Move from tasks to responsibilities (3:14-4:24)

- What: Reframe repeated requests as jobs the agent owns.
- How: List the things you keep asking for again and again. For each, ask whether it is really an ongoing outcome, such as "keep my editor unblocked", rather than a single action ([3:14](https://youtu.be/djB-2L5STiA?t=194)).
- Why: With tasks, the agent does the work but you still carry the job of remembering and tracking it ([3:59](https://youtu.be/djB-2L5STiA?t=239)). A responsibility moves that tracking to the agent.
- Common mistakes: Writing a responsibility as a one-time action; handing off vague outcomes with no way to tell when they are done.

### Step 3. Make your own copy of the ROCKETS template (4:24)

- What: Get an editable sheet with one row per responsibility.
- How: Open the template from the description and choose File > Make a copy (or the one-step copy link on the Instructions tab). Review the Instructions, Examples (24 filled rows) and Prompts tabs.
- Why: A shared written record lets you and the agent see every job, its limits and its status in one place.
- Common mistakes: Trying to edit the original; sharing your copy more widely than needed, since rows can name people, clients and internal tools.

### Step 4. Audit what your dot already tracks (11:19-12:22)

- What: Find out what the dot is already keeping an eye on before adding more.
- How: Paste the audit prompt credited to Nick Baumann of OpenAI: "What are you keeping an eye on for me right now? Give me a short list of the responsibilities you're tracking. For each one, tell me what I asked you to handle, when you check, and when I should expect to hear from you. Flag anything we talked about but never set up." The presenter adds a request to redact names and companies for the demo, and to sort by importance over the past month ([11:19](https://youtu.be/djB-2L5STiA?t=679)).
- Why: The template says to keep, combine or stop existing jobs before adding new ones, so you avoid overlaps.
- Common mistakes: Skipping the audit; taking the list as complete. On screen, the dot itself notes it "couldn't verify complete coverage" of separate ChatGPT, Codex and Work conversations (frame at 11:40).

### Step 5. Pick your first responsibility (7:40-8:36)

- What: Choose one job worth handing off.
- How: Pick your biggest pain point, ideally something digital that uses your own tools ([7:40](https://youtu.be/djB-2L5STiA?t=460)). The presenter's was his video editor getting blocked by missing information, input or access ([8:11](https://youtu.be/djB-2L5STiA?t=491)).
- Why: Starting small lets you learn how the agent behaves before you depend on it.
- Common mistakes: Creating many responsibilities at once; picking work that needs judgment or physical action the agent cannot do.

### Step 6. R: Write the responsibility and outcome (4:41)

- What: Name the job and the result you want.
- How: Write a short outcome statement in the Responsibility column, such as "Keep Editor unblocked" ([4:41](https://youtu.be/djB-2L5STiA?t=281)).
- Why: The outcome anchors every later field: sources, schedule, quality bar and notifications.
- Common mistakes: Naming a tool instead of an outcome; combining several unrelated jobs in one row.

### Step 7. O: Define operations and scope (4:56-5:24)

- What: Say where the agent looks, what it may do alone, and what needs your approval.
- How: List the sources (for the editor row: Slack, Gmail, Notion (Scripts), ClickUp (Deals)). Then state allowed actions and forbidden ones: "Alert Riley; don't change permissions or contact others without instruction" ([4:56](https://youtu.be/djB-2L5STiA?t=296), frame at 9:20). The presenter notes the more the agent can do alone the more useful it is, but if an action could be harmful it should ask unless it can be right nearly every time ([5:12](https://youtu.be/djB-2L5STiA?t=312)).
- Why: This is the field that limits damage. It maps directly onto OpenAI's custom rules, which choose whether the dot takes an action without asking, only when you say so, asks first, or hands it back to you.
- Common mistakes: Leaving approval rules implicit; granting write access when read access is enough; assuming a sheet entry overrides OpenAI's built-in safeguards (it does not).

### Step 8. C: Set cadence and triggers (5:24-5:57)

- What: Decide what starts a run: a schedule, an event, or both.
- How: Write the interval or event and the time zone. The editor row checks every 30 minutes, including overnight; the template adds "(America/New_York)" ([5:24](https://youtu.be/djB-2L5STiA?t=324)).
- Why: OpenAI's recurring-task guidance asks for what to check, when to run including time zone and end date, which changes deserve a notification, and where to deliver results. Most runs should do nothing; the template calls a quiet check a working check.
- Common mistakes: Omitting the time zone; checking far more often than the job needs, which uses more of your plan's allowance; assuming connecting a source starts monitoring (OpenAI says it does not).

### Step 9. K: Define the key result and self-check (5:57-6:16)

- What: Describe good work and how the agent verifies it.
- How: Give examples of good output and a check the agent can run itself ([5:57](https://youtu.be/djB-2L5STiA?t=357)). For editor blockers, every blocker needs a clear action and source, and reminders stop only when you or later evidence confirm it is fixed. The editor row's access check opens shared docs in an incognito browser to confirm they really open ([9:09](https://youtu.be/djB-2L5STiA?t=549)).
- Why: OpenAI notes that a completed run does not by itself confirm the requested result was achieved.
- Common mistakes: "Make it good" with no measurable bar; no reference example; no stop condition for reminders.

### Step 10. E: Set engagement rules (6:16-6:59)

- What: Decide when the agent messages you, where, and when it stays quiet.
- How: Route by urgency. The presenter suggests texts only for urgent matters and the ChatGPT app for everything else ([6:16](https://youtu.be/djB-2L5STiA?t=376)). The editor row sends urgent alerts to the normal thread and over text, and stays quiet when clear.
- Why: Clear routing prevents both missed urgent items and notification fatigue.
- Common mistakes: Letting routine updates go to text; not saying what to do when nothing changed; planning on text alerts without a Pro plan in a supported country.

### Step 11. T: Set the term (6:59-7:20)

- What: Say when the job stops or comes up for review.
- How: Mark it temporary or ongoing, and whether it runs daily or only on weekdays ([6:59](https://youtu.be/djB-2L5STiA?t=419)). Examples: "Ongoing" for editor blockers; the work trial ends on a date.
- Why: Temporary jobs without an end date keep running and keep messaging you.
- Common mistakes: Leaving Term blank; forgetting to cancel the underlying schedule when the term ends.

### Step 12. S: Track status with proof (7:20-7:40)

- What: Record whether the job is proposed, active, blocked, paused or done.
- How: Start at Proposed. The template says to mark Active only after a run you checked, and to add the check link and last verified result ([7:20](https://youtu.be/djB-2L5STiA?t=440)).
- Why: Status tells you which jobs are real and verified, and pausing keeps the row so it is easy to restart.
- Common mistakes: Treating the Status cell as a switch. It is a record; the actual schedule lives in ChatGPT's Scheduled section and must be paused or cancelled there.

### Step 13. Let the dot draft the row, then refine it (12:22-14:45)

- What: Have the agent fill in a first draft from what it already knows.
- How: Share your sheet link and ask: "Please add number one to the sheet. Fill it out to the best of your ability. Put it beneath [row name]" ([12:45](https://youtu.be/djB-2L5STiA?t=765)). Then review each field yourself: the presenter shortens the cadence to twice daily, 9 AM and 7 PM, and sets the term and status ([13:46](https://youtu.be/djB-2L5STiA?t=826)).
- Why: The agent knows its own history, but you own the limits, schedule and end date.
- Common mistakes: Accepting the draft unchanged; leaving old values in place. The frame at 14:10 shows the trial row first saved as Off with "14 days: October 21-November 3, 2026. Ended", and a later frame at 15:05 shows it On with "Until Jan 1".

### Step 14. Hand off, test once, then turn it on (14:45-17:21)

- What: Prove the responsibility works on something real before relying on it.
- How: Fill the clips row: check YouTube for new videos, make five to seven clips per new video using the Tella MCP for footage, once a day at 6 PM, key result "high quality short form video that looks like my other clips", message in ChatGPT with the clip links, ongoing ([14:45](https://youtu.be/djB-2L5STiA?t=885)). Then ask: "Hey, let's spin up a Codex session to test this one from the sheet", naming the video and the Mac ([16:45](https://youtu.be/djB-2L5STiA?t=1005)). Wait for it to finish and review the output ([17:21](https://youtu.be/djB-2L5STiA?t=1041)).
- Why: The template says to mark a job Active only after a run you have checked, and to fix access or instructions first.
- Common mistakes: Turning a job on without a test; not checking access to the computer and tools first. An earlier clipping attempt shown on screen was stopped before any automation was created (frame at 16:40).

### Step 15. Review the result and refine every Friday (18:12-19:08)

- What: Turn feedback into rules.
- How: The finished run returned seven clips of 25 to 83 seconds, and nothing was published or scheduled (frame at 19:00). The presenter tells the dot the clip was great, asks to keep going daily, and to review every Friday until they are in a rhythm and "make only really good clips" ([18:12](https://youtu.be/djB-2L5STiA?t=1092)).
- Why: Each correction becomes a rule in Key result, so quality improves without re-explaining.
- Common mistakes: Giving feedback in chat but never writing it into the row; judging quality from one clip.

### Step 16. Grow slowly: one or two, then up to about 10-12 (19:08-20:29)

- What: Scale the number of responsibilities carefully.
- How: Start with one or two, add about two a week, and level off around 10 to 12 ([19:08](https://youtu.be/djB-2L5STiA?t=1148)). Keep checking that you get the result you want in the time you want.
- Why: Too many jobs recreate the overwhelm the framework is meant to fix.
- Common mistakes: Creating dozens of responsibilities; never retiring ones that no longer help.

## The three worked examples

Taken from the template's Examples tab, which records the presenter's three rows.

| Field | Keep my editor unblocked | Track the work trial | Make clips of every new YouTube video |
| --- | --- | --- | --- |
| Operations and scope | Check handoffs across Slack, Gmail, Notion and ClickUp; test shared docs in an incognito browser; never change permissions or contact anyone without instruction. | Read Slack #devteam updates and GitHub commits, PRs and issues; update the trial-progress page and keep edits; no code changes, outreach or hiring decisions. | Check YouTube; make 5-7 vertical clips with the Tella MCP; confirm Mac and Tella access first; if blocked, log the video as pending. |
| Cadence and triggers | Every 30 minutes, including overnight (America/New_York). | Twice daily, 9 AM and 7 PM (America/New_York). | Daily at 6 PM (America/New_York), plus a Friday review. |
| Key result | Each blocker has a clear action, owner and source link; reminders continue until resolved. | Every item links to its source; compare against the original prototype; separate reported, checked, tested and approved. | Clips that look like his other clips: strong hook, no word gaps, good pacing, clean captions, framing and audio. |
| Engagement | Main thread and text for urgent alerts; quiet when clear. | Main ChatGPT thread with page link for material progress or blockers; otherwise quiet. | ChatGPT message with every clip link. |
| Term | Ongoing. | Until Jan 1. | Ongoing, review Fridays. |

## Copy-paste prompts

From the template's Prompts tab; swap the bracketed parts.

| When | Prompt |
| --- | --- |
| Audit | "What are you keeping an eye on for me right now? Give me a short list of the responsibilities you're tracking. For each one, tell me what I asked you to handle, when you check, and when I should expect to hear from you. Flag anything we talked about but never set up." |
| Add a row | "Here's my ROCKETS sheet: [link]. Add number [1] from your list to the sheet. Fill it out to the best of your ability and put it beneath [row name]." |
| Hand off and test | "Read my ROCKETS row at [link]. Check for overlap and ask me if anything's missing. Set up the check, run it once, and show me what happened. Give me the check link and flag anything that blocked you." |
| Test in Codex | "Spin up a Codex session to test [responsibility] from the sheet. Read the instructions and run it now on my [MacBook]." |
| Refine | "That result was [great / off because...]. Update the Key result for this row so next time [what should change]. Let's review it every Friday until we're in a rhythm." |
| Pause or stop | "Set [row] to Paused and stop the check. Confirm nothing is still scheduled for it." |
| Weekly health check | "Read every row in my ROCKETS sheet. Tell me which ones overlap, which have no verified run, which haven't reported in 7 days, and which you'd retire." |

## Beyond the video: best-practice additions

1. Stopping a job takes more than changing Status. OpenAI's Control your dot page says Pause stops the dot's current main task but "doesn't stop every delegated task or cancel future scheduled runs". To pause or retire a responsibility, also open Scheduled and disable or delete the recurring task, and stop any delegated Codex or Work task in its original thread. Then ask the dot to confirm nothing is still scheduled, as the template's pause prompt does.
2. Put approval limits in custom rules, not only in the sheet. Custom rules (Settings > Personalization > Custom rules on desktop and web) set whether the dot acts without asking, only when you say so, asks first, or hands the action to you. OpenAI notes rules are instructions the dot tries to follow and can make mistakes, and they cannot override built-in safeguards.
3. Pre-approve narrowly. For recurring sends, OpenAI says to specify who receives anything, what it says, and when or under what conditions. Approving one message does not give ongoing permission to contact people.
4. Use least privilege. Give read access where the job only reports. Plugin permissions can allow reading email without allowing sending. Grant local computer access only on machines you choose, and use Revoke access when done.
5. Plan for prompt injection. The dot reads Slack messages, email, docs and web pages that could contain hidden instructions. OpenAI says its protections reduce but "do not eliminate" this risk, so keep consequential actions behind approval.
6. Watch usage. Codex and Work tasks a dot starts count toward your plan's limits, and Plus dots have a daily limit on the dot's own work. A check every 30 minutes around the clock is 48 runs a day, so match cadence to need.
7. Keep an always-on computer secure. The presenter says he never turns off the laptop the dot uses ([18:48](https://youtu.be/djB-2L5STiA?t=1128)). Keep the OS and apps updated, lock the screen, and avoid leaving sensitive sessions open on a machine an agent can operate.
8. Protect personal data in shared sheets. Rows can include names, trial participants and internal links. Limit sharing, and redact as the presenter did for the demo.
9. Verify results, don't just read summaries. Open the check link or output, and confirm sources. The dot itself flagged that it could not verify coverage of every conversation.
10. Review memory. The template suggests storing "if it can solve the blocker directly, it will" in memory. OpenAI's Help Center says individual dot memories currently can't be viewed, deleted or directly edited, and deleting them means deleting the dot, so keep standing instructions you may need to change in the sheet or custom instructions.

Decision table: can the dot act alone?

| Question, in order | If yes | If no |
| --- | --- | --- |
| Is it a sensitive action, such as changing a password or moving money? | You do it yourself (take over). | Go to the next question. |
| Could it cause harm if it is wrong? | The dot asks for approval first. | Go to the next question. |
| Is it explicitly allowed in the ROCKETS row or a custom rule? | The dot proceeds and logs the result. | The dot asks before acting. |

## Standards and sources

- OpenAI, Meet dots (ChatGPT Learn): always-on agent, channels, plan availability. [learn.chatgpt.com/docs/dots](https://learn.chatgpt.com/docs/dots)
- OpenAI, Tasks and memory (ChatGPT Learn): recurring tasks need a schedule with time zone and end date; a completed run does not confirm the result. [learn.chatgpt.com/docs/dots/tasks-and-memory](https://learn.chatgpt.com/docs/dots/tasks-and-memory)
- OpenAI, Connect computers and apps to your dot (ChatGPT Learn): cloud computer, connecting several computers, plugin permissions. [learn.chatgpt.com/docs/dots/computers-and-apps](https://learn.chatgpt.com/docs/dots/computers-and-apps)
- OpenAI, Control your dot (ChatGPT Learn): custom rules options; Pause does not cancel scheduled runs. [learn.chatgpt.com/docs/dots/controls](https://learn.chatgpt.com/docs/dots/controls)
- OpenAI Help Center, Dots privacy, security, and safety FAQs: approvals, proactive research limits, prompt injection. [help.openai.com/en/articles/20001529-dots-privacy-security-and-safety-faqs](https://help.openai.com/en/articles/20001529-dots-privacy-security-and-safety-faqs)
- OpenAI, Introducing GPT-6.1 Sol. [openai.com/index/introducing-gpt-6-1-sol/](https://openai.com/index/introducing-gpt-6-1-sol/)
- Riley Brown, ROCKETS template (Google Sheets), linked in the video description.
- Tella, Video Editing MCP. [www.tella.com/mcp](https://www.tella.com/mcp)
- FTC Endorsement Guides, 16 CFR Part 255: relevant because the video is sponsored by OpenAI.

## Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| You can't find your dot | Plan not eligible, Plus rollout not reached, or mobile web | Check plan; open chatgpt.com/dots in a desktop browser or the apps. |
| Dot can't use your Mac | Local access not allowed, computer asleep or app closed | On that computer, open the dot's profile, Computers, Allow access; keep it online with the ChatGPT app open. |
| Paused a row but updates keep coming | Status cell is only a record; schedule still active | Disable or delete the recurring task in Scheduled, stop delegated tasks in their own threads, and ask the dot to confirm. |
| Dot acts without asking | Limits only implied, or action pre-approved | Write explicit limits in Operations and scope and add a custom rule such as Ask before taking action. |
| Too many notifications | No 'stay quiet' rule or engagement routing | Add when to stay quiet and route routine updates to the main thread. |
| Text alerts never arrive | Texting is a Pro beta in the U.S., Canada and Mexico | Use the ChatGPT app or Slack, or check eligibility. |
| Runs happen at the wrong hour | Missing time zone | Add the time zone (for example America/New_York) to Cadence and triggers. |
| Shared doc reported as accessible but isn't | Checked while signed in | Have the check open the link in a signed-out or incognito browser, as in the editor row. |
| Clips run fails | No access to the Mac or Tella, or source footage missing | Confirm access first; log the video as pending and check for existing clips before retrying. |
| Daily limit reached | Plus daily limit or Codex/Work usage | Reduce cadence, pause low-value jobs, or review plan limits. |

## Caveats and fact-check

| Claim or detail | What we found | Status |
| --- | --- | --- |
| "Your ChatGPT subscription now comes with" a dot | OpenAI: Pro, Business and Enterprise; Plus rolling out gradually since Dec 2, 2026; not Free or Go; 18+ | Overstated |
| Dot can message you by text | Texting is a Pro beta in the U.S., Canada and Mexico | Plan and region limited |
| Codex has GPT-6.1 Soul | Auto-caption spelling; OpenAI's model is GPT-6.1 Sol. Dots themselves use GPT-6 family models including GPT-6 Astra and GPT-6.1 Terra | Caption error |
| With Codex, you can use any model | Not verified against OpenAI documentation | Unverified |
| Nick "Bowman" (chapter title) | The template and the X article shown on screen credit Nick Baumann (@nickbaumann_) (frame at 1:25) | Spelling correction |
| Multiple computers | OpenAI: you can connect more than one computer and say which to use; the video's profile lists several Macs | Verified |
| Tella MCP | Tella publishes a hosted video-editing MCP server for ChatGPT and Codex | Verified (name) |
| Work-trial term | Frame at 14:10 shows "14 days: October 21-November 3, 2026. Ended"; narration says until Jan 1; template says Until Jan 1 | Inconsistent on screen |
| Status values | Video sheet uses On/Off; template uses Proposed, Active, Blocked, Paused, Done | Minor difference |
| Pausing a responsibility | Video treats Status as the control; OpenAI says Pause does not cancel scheduled runs | Gap |
| Sponsorship | Description: "Thanks to OpenAI for sponsoring this video" | Disclosed by creator |

## Final checklist

- [ ] I confirmed my plan includes a dot.
- [ ] I made my own copy of the ROCKETS template.
- [ ] I audited what my dot already tracks and removed overlaps.
- [ ] I picked one or two responsibilities, starting with my biggest digital pain point.
- [ ] Each row names the outcome, sources, allowed actions and approval points.
- [ ] Each schedule includes a time zone, and temporary jobs have an end date.
- [ ] Each row defines a measurable key result and a self-check.
- [ ] Engagement says where to notify me and when to stay quiet.
- [ ] I set custom rules for actions that need approval.
- [ ] I granted only the access each job needs.
- [ ] I ran a test, reviewed the result, and only then set Status to Active with the check link.
- [ ] I scheduled a Friday review and write corrections into Key result.
- [ ] When pausing or retiring a job, I also cancelled its schedule in Scheduled and confirmed nothing remains.

