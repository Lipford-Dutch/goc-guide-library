---
title: "Claude Certified Developer – Foundations: Step-by-Step Prep Roadmap"
source_url: "https://www.linkedin.com/posts/zabihullah-atal_anthropic-claudeai-claudecode-share-7534219555167137792-VRH-/"
source_type: linkedin
author: "Zabihullah Atal"
channel: "Zabihullah Atal"
topics: ["claude", "certification", "ai-agents", "mcp", "claude-code"]
tags: ["claude-certified-developer", "anthropic", "claude-code", "agent-sdk", "mcp", "exam-prep", "ccdv-f"]
difficulty: intermediate
date: 2026-12-03
standards_cited: ["OWASP Top 10 for LLM Applications", "NIST AI Risk Management Framework", "NIST SP 800-218 SSDF", "OWASP Secrets Management Cheat Sheet", "Model Context Protocol specification", "JSON Schema", "RFC 6585 and RFC 9110", "AWS Builders Library: timeouts, retries and backoff with jitter", "SPDX License List"]
duration: "6h 58m"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/400eca79-cb43-4d13-8402-d8345c99a131"
pdf: guide.pdf
---

# Claude Certified Developer – Foundations: Step-by-Step Prep Roadmap

Built from Zabihullah Atal’s LinkedIn post of Dec 3, 2026, “Anthropic offers free Program to become a Claude Certified Developer.” The guide walks the post’s seven steps (what, how, why, common mistakes), adds three Beyond the source steps, and checks every claim against Anthropic’s exam guide v1.1, the Pearson VUE page, the Partner Academy FAQ and the current docs, all read on Dec 3, 2026.

**PDF:** [Download this guide (PDF)](guide.pdf)

## At a glance

| Metric | Value | Detail |
| --- | --- | --- |
| Exam fee, before any discount | **$125** | Select and Preferred partners 50% off; Global Premier 100% off through Dec 31, 2026 |
| 60 scored, 10 unscored | **70 items** | 120 minutes, scenario-based multiple choice |
| Passing scaled score | **720 / 1,000** | Scale runs 100 to 1,000 |
| Credential validity | **12 months** | Free on-time renewal assessment |

| | |
| --- | --- |
| **Source** | LinkedIn post by Zabihullah Atal, published Dec 3, 2026: “Anthropic offers free Program to become a Claude Certified Developer. Here Is Everything You Need to Get Started.” Public, no sign-in needed. |
| **Short link you sent** | [lnkd.in/p/e68wCZ-Y](https://lnkd.in/p/e68wCZ-Y) redirects (HTTP 301) to the post at linkedin.com/posts/zabihullah-atal_anthropic-claudeai-claudecode-share-7534219555167137792-VRH- |
| **What the post is** | A 7-step list of 11 links: Claude Academy, API docs, Agent SDK and MCP, Claude Code, the exam guide, a freeCodeCamp prep course, and the certification page. All 11 short links resolve (HTTP 200). |
| **Guide type** | A study roadmap. Steps 1 to 7 follow the post, with the facts checked. Steps 8 to 10 are Beyond the source additions. |
| **Exam** | Claude Certified Developer – Foundations, code CCDV-F, guide version 1.1, effective Dec 7, 2026. Proctored by Pearson (online or test center). |

!!! warning "Read this first"

    The headline says free, but only the training is free. The exam costs $125 for most people, and certification is currently available only to people at Claude Partner Network organizations, with a recognized company email. The exam content also updates on December 7, 2026, four days from today, so study from guide version 1.1.

## Can you sit the exam? (Beyond the source)

*From Anthropic’s Certification FAQ and the Pearson VUE page, Dec 3, 2026.*

```mermaid
flowchart LR
  a(["Want the credential"])
  b{"Does your employer belong to the Claude Partner Network?"}
  c{"Is your company email domain on the partner record?"}
  d["Register in Partner Academy, pay at Pearson<br/>Name must match your ID"]
  e["Ask your firm to join (membership is free)<br/>Or study for skills only"]
  f["Email partner-support@anthropic.com<br/>Domain changes take 7 to 10 days"]
  g(["Free path: Academy, docs, prep video, capstone"])
  a --> b
  b -->|"Yes"| c
  b -->|"No"| e
  e --> g
  c -->|"Yes"| d
  c -->|"No"| f
  f --> d
```

| Partner tier | Developer – Foundations fee | Note |
| --- | --- | --- |
| Registered (no discount) | $125 | Full price |
| Select or Preferred | $62.50 | 50% off, applied at Pearson checkout |
| Global Premier | $0 through Dec 31, 2026, then $62.50 | 100% off until the end of 2026 |

Prices come from the Partner Academy FAQ; the $62.50 figures are 50% of $125. Retakes cost the full fee, with the same tier discount.

## The roadmap

*Steps 1 to 7 are the post’s. Steps 8 to 10 are added.*

```mermaid
flowchart LR
  s1(["1. Academy"])
  s2["2. API"]
  s3["3. Agents and MCP"]
  s4["4. Claude Code"]
  s5["5. Exam guide"]
  s6["6. Prep course"]
  s8["8. Capstone build<br/>Beyond the source"]
  s9["9. Gap-weighted plan<br/>Beyond the source"]
  s7["7. Register and sit"]
  s10(["10. Results and renewal<br/>Beyond the source"])
  s1 --> s2
  s2 --> s3
  s3 --> s4
  s4 --> s5
  s5 --> s6
  s6 --> s8
  s8 --> s9
  s9 --> s7
  s7 --> s10
```

The post puts registration last (its step 7). In practice you register after the capstone and gap plan, which is why steps 8 and 9 come before it in the picture. Read the step numbers as labels, not strict order.

## Step 1. Start with Claude Academy

| | |
| --- | --- |
| **From the post** | Claude 101, Claude Code and Claude Platform courses on Anthropic's learning platform. |
| **What it is** | Anthropic's free, self-paced courses at academy.claude.com. The page lists four product tracks (Claude, Claude Code, Claude Tag, Claude Platform) and an AI Fluency track. |
| **Why it matters** | It gives you the vocabulary and a working account before you touch the exam blueprint. For a developer, the Claude Platform and Claude Code tracks map to the heaviest exam domains (Applications and Integration 20%, Agents and Workflows 17%). |

1. **Open academy.claude.com and pick tracks in this order** — Claude Platform first (API, Console, MCP), then Claude Code. Skip the general-user tracks if you already use Claude daily.
2. **Create a Claude Console account and an API key** — You need your own key for the hands-on labs. Create a separate key just for study and set a spend limit in the Console.
3. **Keep a gap log from day one** — One line per thing you could not do without looking it up, tagged with one of the 8 exam domains (Step 9). This turns the course into a study plan.

### Common mistakes

- ✗ Treating Academy course completion as the certification. It is not: the credential comes only from the proctored Pearson exam (Step 7).
- ✗ Confusing academy.claude.com (public) with the Anthropic Partner Academy (anthropic-partners.skilljar.com), where the exam prep courses and registration live and where access is for partner-network members.
- ✗ Following the post's three Academy links expecting three different courses. All three short links resolve to the same Academy home page, so you choose the courses yourself.

### Beyond the source

- Anthropic says more than 400,000 people completed Claude training this year through the Partner Academy, its free platform for partners (claude.com/resources/articles/four-role-based-claude-certifications).
- I could not open individual Academy course pages (the site is a script-driven app), so the names Claude 101 and Claude Code 101 are unverified here. The Claude Code docs do mention Claude Code 101 and Claude Code in Action as free Academy courses.

- [Claude Academy](https://academy.claude.com/) — academy.claude.com
- [Claude Code overview (mentions free Academy courses)](https://code.claude.com/docs/en/overview) — code.claude.com

## Step 2. Master the Claude API

| | |
| --- | --- |
| **From the post** | API documentation, Getting Started guide and tutorials. |
| **What it is** | The Claude Platform docs: the home page, the quickstart, and the tutorials. This is where the Messages API, tool use, streaming, caching and batch processing are specified. |
| **Why it matters** | Domain 2 (Applications and Integration) is the largest on the exam at 20%, and Domains 5 and 6 (Model Selection 12%, Prompt and Context Engineering 15%) lean on API mechanics too. |

1. **Make your first call with cURL** — Set ANTHROPIC_API_KEY, then send one request to the Messages API (code below). The quickstart also offers an ant CLI sign-in; either path is fine for study.
2. **Read stop_reason on every response** — end_turn means done, max_tokens means truncated, tool_use means run your tool, refusal means Claude declined. Never treat a response as complete without checking.
3. **Handle streaming events correctly** — A stream is message_start, then content blocks (start, deltas, stop), then message_delta (carries the final stop reason), then message_stop. content_block_stop closes one block, not the message.
4. **Add prompt caching with layered breakpoints** — The cached prefix is tools, then system, then messages. Put the content that never changes first and the content that changes often later (Step 8 has an example).
5. **Use the Batch API for work nobody is waiting on** — Batches are discounted 50 percent, hold up to 100,000 requests or 256 MB, and finish within 24 hours (most within an hour).
6. **Handle errors by class, not by reflex** — 429 rate_limit_error and 529 overloaded_error are retryable with backoff and the retry-after header; 400, 401, 403, 404 and 413 are not fixed by retrying.

### Common mistakes

- ✗ Ending a streamed answer at the first content_block_stop and never reading the stop reason, so a response cut off at max_tokens looks complete.
- ✗ Putting the cache breakpoint after the user's question. Every request then has a unique prefix and nothing is ever reused.
- ✗ Retrying every failure the same way. A 400 or 413 is a defect in your request; a 429 or 529 is a wait-and-retry.
- ✗ Hard-coding a model alias in production. Pin an exact model ID so behavior does not change under you, and re-run your evaluations before moving to a new one.

### Beyond the source

- Everything in this step is also in the cheat sheet below, with the doc link for each fact, so you can check it against the live docs before exam day.
- The docs change quickly (the quickstart now shows an anthropic-version header dated 2026-10-21). Re-read the page you are studying the week you sit the exam.

- [Claude API documentation home](https://platform.claude.com/docs/en/home) — platform.claude.com
- [Get started (quickstart)](https://platform.claude.com/docs/en/get-started) — platform.claude.com
- [Tutorials](https://platform.claude.com/docs/en/tutorials) — platform.claude.com
- [Stop reasons and fallback](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons) — platform.claude.com
- [Streaming Messages](https://platform.claude.com/docs/en/build-with-claude/streaming) — platform.claude.com
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) — platform.claude.com
- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) — platform.claude.com
- [Errors](https://platform.claude.com/docs/en/api/errors) — platform.claude.com

## Step 3. Learn to build AI agents

| | |
| --- | --- |
| **From the post** | Claude Agent SDK, Model Context Protocol (MCP), and an MCP introduction. |
| **What it is** | The Agent SDK is Claude Code's agent loop, tools, hooks, subagents and permissions as a library for Python and TypeScript. MCP is an open standard for connecting AI applications to tools, data and prompts. |
| **Why it matters** | Domain 1 (Agents and Workflows, 17%) and Domain 8 (Tools and MCP, 10%) together are 27% of the exam. The exam asks you to choose between a workflow and an agent, and between a built-in tool, a custom tool, a Skill and an MCP server. |

1. **Decide first whether you need an agent at all** — Anthropic's guidance is to find the simplest solution that works and add complexity only when needed. A workflow (predefined code paths) is more predictable; an agent (the model directs its own steps) is for open-ended problems.
2. **Read the Agent SDK overview and compare the four options** — Agent SDK (library, you run the process), Claude Code CLI (interactive), Client SDK (you write the tool loop), Managed Agents (Anthropic hosts the harness).
3. **Build a small agent with one custom tool** — A custom tool needs a name, a description, an input schema and a handler. The handler does the work and returns a minimal result to Claude.
4. **Learn what MCP exposes** — Servers can offer tools (actions), resources (data Claude can read) and prompts (reusable templates). Know the stdio versus HTTP transport choice and how authentication differs.
5. **Make required actions deterministic with hooks** — If something must always happen (or never happen), enforce it in a hook, not in a prompt (Step 4).

### Common mistakes

- ✗ Offering claude.ai login or its rate limits in a product built on the Agent SDK. The docs say not to; use API key authentication.
- ✗ Reaching for an agent framework before you can explain the underlying prompts and tool calls. Anthropic notes that extra abstraction layers can obscure what is happening and make debugging harder.
- ✗ Treating the post's MCP Introduction link as MCP documentation. It points to the Academy home page; the MCP docs are at modelcontextprotocol.io.

### Beyond the source

- Anthropic's Building effective agents article (Dec 19, 2024) carries a note that much of its tooling landscape has changed. Use it for the workflow-versus-agent reasoning, and the current Managed Agents docs for tooling.
- A tool description is part of your interface to the model. Write it like a docstring for a junior developer: purpose, when to use it and when not to, parameter formats, and an example.

- [Agent SDK overview](https://platform.claude.com/docs/en/agent-sdk/overview) — platform.claude.com
- [Model Context Protocol](https://modelcontextprotocol.io/) — modelcontextprotocol.io
- [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) — platform.claude.com
- [Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview) — platform.claude.com
- [Building effective agents](https://www.anthropic.com/research/building-effective-agents) — anthropic.com

## Step 4. Master Claude Code

| | |
| --- | --- |
| **From the post** | Claude Code documentation and the Claude Code GitHub repository. |
| **What it is** | Claude Code is Anthropic's agentic coding tool for the terminal, IDE, desktop and web. The exam covers how to operate and extend it: CLAUDE.md, settings, permission modes, Skills, plugins, hooks and subagents. |
| **Why it matters** | It is only 8% of the exam, but it is the surface you will use for the hands-on labs, and its hooks and permissions are the clearest examples of deterministic guardrails (Domain 7). |

1. **Install and verify** — On macOS, Linux or WSL the docs give a one-line native installer (code below). Open a new terminal, run claude --version, and fix your PATH if the command is not found.
2. **Learn the memory files** — CLAUDE.md files carry instructions into every session. They are context, not enforced configuration. Keep each under about 200 lines and move path-specific guidance into .claude/rules/.
3. **Learn settings scopes and precedence** — User, shared project (commit it), project local (keep out of git), and managed policy set by an organization.
4. **Learn the permission modes** — default (asks), acceptEdits, plan (read-only exploration), auto (a classifier decides), dontAsk (auto-deny), bypassPermissions (skips prompts; avoid).
5. **Add one hook that blocks something dangerous** — A PreToolUse hook can return a deny decision before a tool call runs. The docs' rm -rf example is in Step 8.
6. **Try Skills, subagents and headless mode** — A Skill is a SKILL.md with a description Claude matches on. Subagents isolate context. claude -p runs Claude Code non-interactively for scripts and CI.

### Common mistakes

- ✗ Writing a must-never-happen rule in CLAUDE.md and assuming it is enforced. The docs say to use a PreToolUse hook to block an action regardless of what Claude decides.
- ✗ Running bypassPermissions or auto mode on a machine with secrets and no sandbox.
- ✗ Letting CLAUDE.md files grow and contradict each other. The docs warn that Claude may pick one instruction arbitrarily when two conflict.
- ✗ Piping an installer straight into a shell without reading it. It is the documented method, but read the script and check the source first.

### Beyond the source

- The anthropics/claude-code repository is not open source. Its LICENSE.md reads All rights reserved, subject to Anthropic's Commercial Terms, and GitHub shows no SPDX license. It had about 157,988 stars and release v2.1.335 on Dec 3, 2026.
- For team use, commit .claude/settings.json so permissions and hooks are shared, and keep personal overrides in .claude/settings.local.json.

- [Claude Code overview and install](https://code.claude.com/docs/en/overview) — code.claude.com
- [How Claude remembers your project (CLAUDE.md)](https://code.claude.com/docs/en/memory) — code.claude.com
- [Settings files and precedence](https://code.claude.com/docs/en/settings) — code.claude.com
- [Configure permissions](https://code.claude.com/docs/en/permissions) — code.claude.com
- [Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide) — code.claude.com
- [Extend Claude with skills](https://code.claude.com/docs/en/skills) — code.claude.com
- [anthropics/claude-code on GitHub](https://github.com/anthropics/claude-code) — github.com

## Step 5. Study the certification exam guide

| | |
| --- | --- |
| **From the post** | The official Claude Certified Developer – Foundations exam guide (PDF) and the list of topics it covers. |
| **What it is** | Anthropic's exam guide, version 1.1, effective December 7, 2026 (exam code CCDV-F). It defines the audience, format, blueprint, sample items, scoring, registration and conduct rules. |
| **Why it matters** | It is the only authoritative statement of what is tested. The post's eight-topic list matches the blueprint's eight domains, but it leaves out the weights, the fee, the pass mark and the eligibility rules. |

1. **Download the PDF from the post's link and check the version line** — It must say Version 1.1, effective December 7, 2026. The file name carries Updated Dec 7 too. Version 1.0 (July 2026) is different.
2. **Read section 4 and section 5 first** — Format: 70 items (60 scored, 10 unscored and unmarked), 120 minutes, scenario-based multiple choice, scaled score 720 on a 100 to 1,000 scale, $125, valid 12 months.
3. **Self-assess against every objective** — For each of the 8 domains, rate yourself 1 to 5 on each skill line. Anything under 3 goes in your gap log.
4. **Work the three sample items in section 7** — They cover streaming terminal events, layered cache breakpoints and tool descriptions. Read the rationale for the wrong answers as carefully as the right one.

### Common mistakes

- ✗ Studying from the version 1.0 guide or from materials written before it. The video in Step 6 describes 53 questions; version 1.1 has 70 (60 scored).
- ✗ Looking for leaked exam questions. You must accept a non-disclosure agreement before the exam, and the guide says cheating or disclosing exam content can lead to invalidated results, a revoked credential, or a ban.
- ✗ Assuming a high score in one domain covers a weak one. Only the total scaled score decides pass or fail; the domain percentages on the report are for your information.

### Beyond the source

- The guide states that Anthropic does not guarantee that any particular resource ensures a passing result, and that the guide itself is subject to change without notice.
- The intended candidate has one to five years of engineering experience and at least six months of hands-on work with Claude. Prerequisites are none, but plan study time accordingly.

- [Exam guide v1.1 (PDF)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf) — cc.sj-cdn.net
- [Certification FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications) — anthropic-partners.skilljar.com

## Step 6. Take the free full-length prep course

| | |
| --- | --- |
| **From the post** | freeCodeCamp's Claude Certified Developer – Foundations preparation course. |
| **What it is** | A 6 hour 58 minute video, Claude Certified Developer Foundations (CCDV-F) Certification Course, from the freeCodeCamp.org channel, taught by Andrew Brown of ExamPro. Uploaded Sep 21, 2026 and watched about 419,530 times as of Dec 3. |
| **Why it matters** | It is a free walk-through with live demos of the agent SDK, hooks, caching, batch, skills, permissions, sandboxing and MCP. The teaching is hands-on, which is how the exam guide says to prepare. |

1. **Watch with the exam guide open** — Pause at each topic and map it to a blueprint domain using the timestamp table below.
2. **Repeat the follow-along labs in your own account** — The instructor says you will need to spend some tokens. Use a study-only API key with a spend limit.
3. **Use the free practice exam the video offers** — The video points to exampro.co for a free practice exam. It also sells optional paid materials; the instructor says so at the start.
4. **Re-check anything the video says about the exam against guide v1.1** — The video was published before the December 7 update. Trust the guide over the video wherever they differ.

### Common mistakes

- ✗ Relying on the video alone. It was recorded against guide version 1.0 and the instructor says he will keep updating it as people report what they see.
- ✗ Jumping to the description's chapter list. It does not match the current video (for example batch processing is listed at 2:09:40 but starts at 1:20:12), and chapters after 6:58:51 are later than the video's 6:57:40 end.
- ✗ Copying the instructor's comments on domain quality as fact. They are his opinion.

### Beyond the source

- The table below uses timestamps I located in the video's captions, not the description's chapters. Each link opens at the start of that segment, give or take a few seconds.
- Treat the instructor's pass arithmetic (53 questions, 14 wrong allowed) as out of date. Version 1.1 has 60 scored items and a scaled score; there is no simple count of misses.

- [CCDV-F Certification Course (YouTube, freeCodeCamp.org)](https://www.youtube.com/watch?v=C_1QKZAcJjk) — youtube.com
- [ExamPro course page named in the video](https://www.exampro.co/ccdv-f) — exampro.co

## Step 7. Register for the official certification

| | |
| --- | --- |
| **From the post** | Anthropic's certification program on Pearson VUE. |
| **What it is** | The Claude Certification Program page on Pearson VUE. Registration starts at the Anthropic Partner Academy, then continues to Pearson to pick online proctoring (OnVUE) or a test center, and to pay. |
| **Why it matters** | This is the only step that produces the credential. It is also where the post's free framing stops: the exam costs money for most people and is limited to partner organizations. |

1. **Confirm you are eligible** — Certification is currently available only to people at Claude Partner Network organizations. Registration needs a partner email address on a recognized company domain; personal addresses will not work. You must be 18 or older and in a supported country.
2. **Sign in to the Partner Academy and check your profile name** — Your first and last name must match your government ID exactly. You can change your own name once per year, and confirming your profile locks it.
3. **Click Register and continue to Pearson** — Choose OnVUE or a test center, pick a date, and pay at Pearson checkout. Your partner discount, if any, is applied automatically and the price is locked when you schedule.
4. **Request accommodations before you schedule** — They must be approved by Pearson first. Do not book your appointment until the request is approved.
5. **Prepare for exam day** — Bring a valid, unexpired government photo ID. No phones, watches, headphones or study materials. A name mismatch at check-in forfeits the fee.

### Common mistakes

- ✗ Using a personal email. Registration fails with the message that you are not signed in with a partner company employee email.
- ✗ Scheduling from the Pearson dashboard after a cancellation instead of from the Partner Academy. The partner discount then does not apply.
- ✗ Missing the cancellation window. The exam guide gives up to one hour before for OnVUE and 48 hours for a test center, while Pearson's page says at least 48 hours; assume 48 hours.
- ✗ Waiting for a December 31 discount deadline. Global Premier partners get 100% off only through Dec 31, 2026, and the price is set when you schedule.

### Beyond the source

- Anthropic says Claude Partner Network membership is free for firms (claude.com/partners), so for someone at a firm the route is usually to ask the firm to join and register you.
- Passing earns a Credly badge by email. Add a personal email to your Credly profile so you keep the badge if you change employers.

- [Claude Certification Program on Pearson VUE](https://www.pearsonvue.com/us/en/anthropic.html) — pearsonvue.com
- [Claude Partner Network](https://claude.com/partners) — claude.com
- [Role-based certifications announcement](https://claude.com/resources/articles/four-role-based-claude-certifications) — claude.com
- [Pearson accommodations](https://www.pearsonvue.com/us/en/test-takers/accommodations.html) — pearsonvue.com

## Step 8. Build the capstone the exam guide recommends (Beyond the source)

| | |
| --- | --- |
| **From the post** | Not in the post. The exam guide's How to Prepare section asks for it. |
| **What it is** | One tool-using Claude agent or workflow, built with the Agent SDK or your own harness, that includes custom tools or an MCP server, structured outputs, prompt caching, an evaluation run against a golden set, and deterministic guardrails. |
| **Why it matters** | Each requirement maps to an exam domain. Building all of them once is the fastest way to find out which ones you only think you understand. |

1. **Pick a small, real task** — For example an order-support assistant with a lookup tool. Small enough to finish, rich enough to fail in interesting ways.
2. **Write the tool with a precise description and schema** — Name the identifier format, give an example, say when not to call it, and return a structured error that names the expected format.
3. **Return structured output and validate it** — Use schema-validated output, and parse any free-text fallback defensively before it reaches downstream code.
4. **Layer prompt-cache breakpoints by change cadence** — Static instructions and tools first, then slow-changing documents, then the question.
5. **Build a golden set and an evaluator** — 20 to 50 labeled cases, a regression run on every prompt or model change, and an LLM-as-judge you have calibrated against human labels.
6. **Add one deterministic guardrail** — A PreToolUse hook (or a server-side check) that blocks a destructive action even if the model is told to do it.
7. **Log traces and diagnose three failures** — Find whether each failure came from your integration layer or from model output, and fix the cause, not the symptom.

### Common mistakes

- ✗ Letting the model decide whether a required action runs. If it must happen, run it in code or a hook.
- ✗ Judging quality by eye. Without a golden set you cannot tell whether a prompt change helped.
- ✗ Embedding an API key in client code. Proxy through a server, use workspace-scoped keys, separate environments, and rotate.

### Beyond the source

- Treat anything an agent reads (web pages, email, documents) as untrusted input. OWASP lists prompt injection as the top LLM risk, and the exam tests layered mitigations.
- Keep the repository private, add a README that records model IDs and versions you pinned, and re-run the golden set before upgrading them.

- [Define success and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) — platform.claude.com
- [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) — platform.claude.com
- [Mitigate jailbreaks and prompt injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks) — platform.claude.com

## Step 9. Plan study time by exam weight and your gaps (Beyond the source)

| | |
| --- | --- |
| **From the post** | Not in the post. |
| **What it is** | Turn the blueprint weights and your gap log into a study plan, then schedule the exam for a date you can defend. |
| **Why it matters** | A weight tells you how many scored items to expect from a domain, not how hard it is for you. The best use of time is heavy domains where your self-score is lowest. |

1. **Rank domains by weight times gap** — Weight from the chart below; gap from your 1 to 5 self-rating (5 minus rating). Study the highest products first.
2. **Cover the three biggest domains twice** — Applications and Integration (20%), Agents and Workflows (17%) and Prompt and Context Engineering (15%) together are 52% of scored items.
3. **Do a timed run of the sample items and the free practice exam** — Use 120 minutes for 70 items as a pacing target (about 1.7 minutes per item).
4. **Schedule, then reschedule only if you must** — Rescheduling keeps your locked price; cancelling releases it.

### Common mistakes

- ✗ Skipping the small domains. Claude Code and Security and Safety are 8% each, which is still about five scored items apiece.
- ✗ Booking the exam before you have a gap log, then cramming.

### Beyond the source

- Pacing arithmetic is mine: 120 minutes divided by 70 items, counting the 10 unscored items you cannot identify.

- [Exam guide v1.1 (PDF)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf) — cc.sj-cdn.net

## Step 10. After the exam: results, retakes and renewal (Beyond the source)

| | |
| --- | --- |
| **From the post** | Not in the post. |
| **What it is** | What happens on pass or fail, and how the 12-month credential is kept current. |
| **Why it matters** | The credential lapses after 12 months, and a lapse means paying the full fee again. |

1. **Read your result** — Pass or fail plus a scaled score from 100 to 1,000, and percent-correct by domain. You see it on screen at the end; test-center candidates also get a printed report.
2. **If you pass, accept the Credly badge** — Credly emails you, usually within minutes for online exams. You can share it on LinkedIn and download a certificate PDF.
3. **If you do not pass, use the domain breakdown** — Wait the required period: 14 days after the first attempt, 30 after the second, 90 after the third. Up to four attempts in a rolling 12 months, and each attempt costs the exam fee.
4. **Put renewal on your calendar** — On-time renewal is a free, non-proctored assessment on the Partner Academy after you review what changed. Anthropic says full details will come before the first credentials reach renewal.

### Common mistakes

- ✗ Letting the credential lapse. You then retake the full exam at the full fee.
- ✗ Assuming renewal is guaranteed to be an assessment. The guide says Anthropic may require a full retake if the exam changes significantly.

### Beyond the source

- Exam content changes on Dec 7, 2026. If you test before that date you are tested on the earlier content, so confirm which guide version applies to your appointment.

- [Certification FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications) — anthropic-partners.skilljar.com

## Exam blueprint and weights

*Share of scored items per domain, from exam guide v1.1, section 5.*

| Item | Value |
| --- | --- |
| 2. Applications and Integration | 20% |
| 1. Agents and Workflows | 17% |
| 6. Prompt and Context Engineering | 15% |
| 5. Model Selection and Optimization | 12% |
| 4. Eval, Testing, and Debugging | 10% |
| 8. Tools and MCP | 10% |
| 3. Claude Code | 8% |
| 7. Security and Safety | 8% |

| Domain | What the guide says you must do |
| --- | --- |
| 1. Agents and Workflows | Choose workflow or agent for the requirements; build Agent SDK agents and hooks; diagnose a misbehaving agent from a trace. |
| 2. Applications and Integration | Apply Messages API mechanics; judge surface behavior and boundaries; set configuration and SDLC integration; fix failing integration code. |
| 3. Claude Code | Operate it across surfaces (CLAUDE.md, settings, permission modes, headless); pick and package an extension (Skill, plugin, hook, subagent). |
| 4. Eval, Testing, and Debugging | Design evaluations (golden sets, calibrated LLM-as-judge); diagnose failure modes from traces. |
| 5. Model Selection and Optimization | Understand tokens, context, sampling, adaptive thinking and effort; pick a model tier; diagnose and cut cost. |
| 6. Prompt and Context Engineering | Manage long sessions; revise prompts; use structured output with defensive parsing; ground answers in documents with citations. |
| 7. Security and Safety | Defend against prompt injection; apply guardrails and least privilege; handle API keys correctly. |
| 8. Tools and MCP | Design tools and responses; build and integrate MCP servers; choose between built-in tools, custom tools, Skills and MCP. |

## Video timestamps by domain (Beyond the source)

*Located in the video’s captions on Dec 3, 2026, not from the description’s chapter list. Each link opens at the start of the segment, give or take a few seconds.*

| Topic | Domain | Watch |
| --- | --- | --- |
| Exam guide walk-through (version 1.0) | All | [▶ 6:53](https://youtu.be/C_1QKZAcJjk?t=413) |
| Workflows and state machines | 1 | [▶ 15:09](https://youtu.be/C_1QKZAcJjk?t=909) |
| Subagents and multi-agent design | 1 | [▶ 18:10](https://youtu.be/C_1QKZAcJjk?t=1090) |
| Agent SDK | 1 | [▶ 28:58](https://youtu.be/C_1QKZAcJjk?t=1738) |
| Managed agents lab | 1 | [▶ 34:01](https://youtu.be/C_1QKZAcJjk?t=2041) |
| Stop reasons | 2 | [▶ 65:05](https://youtu.be/C_1QKZAcJjk?t=3905) |
| Streaming messages | 2 | [▶ 68:24](https://youtu.be/C_1QKZAcJjk?t=4104) |
| Prompt caching | 2, 5 | [▶ 76:16](https://youtu.be/C_1QKZAcJjk?t=4576) |
| Batch processing | 2, 5 | [▶ 80:12](https://youtu.be/C_1QKZAcJjk?t=4812) |
| Session hygiene | 6 | [▶ 98:40](https://youtu.be/C_1QKZAcJjk?t=5920) |
| MCP servers primer | 8 | [▶ 102:56](https://youtu.be/C_1QKZAcJjk?t=6176) |
| CLAUDE.md files | 3 | [▶ 105:48](https://youtu.be/C_1QKZAcJjk?t=6348) |
| Prompt versioning | 2 | [▶ 121:23](https://youtu.be/C_1QKZAcJjk?t=7283) |
| Rules files | 3 | [▶ 136:36](https://youtu.be/C_1QKZAcJjk?t=8196) |
| Agent skills | 3 | [▶ 150:06](https://youtu.be/C_1QKZAcJjk?t=9006) |
| Subagents in Claude Code | 3 | [▶ 179:59](https://youtu.be/C_1QKZAcJjk?t=10799) |
| Headless mode | 3 | [▶ 199:43](https://youtu.be/C_1QKZAcJjk?t=11983) |
| Auto mode | 3 | [▶ 208:27](https://youtu.be/C_1QKZAcJjk?t=12507) |
| Tokens and capacity | 5 | [▶ 232:49](https://youtu.be/C_1QKZAcJjk?t=13969) |
| Sampling | 5 | [▶ 237:31](https://youtu.be/C_1QKZAcJjk?t=14251) |
| Effort command | 5 | [▶ 247:23](https://youtu.be/C_1QKZAcJjk?t=14843) |
| Model choice for the agentic loop | 5 | [▶ 257:52](https://youtu.be/C_1QKZAcJjk?t=15472) |
| Compact and clear | 6 | [▶ 272:40](https://youtu.be/C_1QKZAcJjk?t=16360) |
| Refinement loop | 6 | [▶ 284:32](https://youtu.be/C_1QKZAcJjk?t=17072) |
| JSON Schema and structured output | 6 | [▶ 289:56](https://youtu.be/C_1QKZAcJjk?t=17396) |
| Prompt injection and jailbreaks | 7 | [▶ 296:29](https://youtu.be/C_1QKZAcJjk?t=17789) |
| Data leakage and PII | 7 | [▶ 302:56](https://youtu.be/C_1QKZAcJjk?t=18176) |
| Permission rules | 7 | [▶ 313:20](https://youtu.be/C_1QKZAcJjk?t=18800) |
| Sandboxing | 7 | [▶ 322:37](https://youtu.be/C_1QKZAcJjk?t=19357) |
| Hooks | 1, 7 | [▶ 330:29](https://youtu.be/C_1QKZAcJjk?t=19829) |
| API keys and authentication | 7 | [▶ 369:27](https://youtu.be/C_1QKZAcJjk?t=22167) |
| Permission modes | 3, 7 | [▶ 372:06](https://youtu.be/C_1QKZAcJjk?t=22326) |
| Tool descriptions | 8 | [▶ 380:41](https://youtu.be/C_1QKZAcJjk?t=22841) |
| MCP resources versus tools | 8 | [▶ 398:25](https://youtu.be/C_1QKZAcJjk?t=23905) |
| MCP prompts | 8 | [▶ 407:56](https://youtu.be/C_1QKZAcJjk?t=24476) |
| Custom tools | 8 | [▶ 415:07](https://youtu.be/C_1QKZAcJjk?t=24907) |

## Cheat sheet from the docs (Beyond the source)

*Each table was read from the linked Anthropic docs page on Dec 3, 2026. Re-check before you rely on a number.*

| stop_reason | Meaning | What to do |
| --- | --- | --- |
| end_turn | Claude finished naturally | Use the response |
| max_tokens | Hit your max_tokens limit | Raise the limit or continue the response; treat as truncated |
| stop_sequence | A stop sequence fired | Read stop_sequence to see which |
| tool_use | Claude is calling a tool | Run the tool and return the result |
| pause_turn | A server-tool loop reached its iteration limit | Send the assistant content back to continue |
| refusal | Claude declined to respond | Read stop_details and retry on a fallback model |
| model_context_window_exceeded | Response filled the context window | Treat as truncated |

| HTTP status | Error type | Retry? |
| --- | --- | --- |
| 400 | invalid_request_error (BadRequestError) | No: fix the request |
| 401, 403, 404 | authentication, permission, not found | No: fix credentials or the path |
| 413 | ContentTooLargeError | No: shrink the request |
| 429 | rate_limit_error | Yes: honor retry-after, back off |
| 529 | overloaded_error | Yes: back off and retry |

| Prompt caching and batch | Fact |
| --- | --- |
| Cached prefix order | tools, then system, then messages, up to the block with cache_control |
| 5-minute cache write | 1.25 times the base input price |
| 1-hour cache write | 2 times the base input price |
| Cache read | 0.1 times the base input price (some models differ; see the table) |
| Breakpoints | Up to 4 explicit breakpoints; lookback window is 20 blocks |
| Batch API | 50% discount; up to 100,000 requests or 256 MB; results within 24 hours; discounts can stack with caching |

| Claude Code permission mode | Behavior |
| --- | --- |
| default (Manual) | Prompts before most edits, shell commands and network requests |
| acceptEdits | Auto-accepts file edits and common filesystem commands in the working directory |
| plan | Reads and explores; does not edit your source files |
| auto | No routine prompts; a background classifier checks actions first |
| dontAsk | Auto-denies anything that would prompt |
| bypassPermissions | Skips prompts, even for protected paths; use only in an isolated environment |

| Where | Path | Scope |
| --- | --- | --- |
| CLAUDE.md, managed policy | /etc/claude-code/CLAUDE.md (Linux, WSL) | Whole organization |
| CLAUDE.md, user | ~/.claude/CLAUDE.md | You, all projects |
| CLAUDE.md, project | ./CLAUDE.md (and CLAUDE.local.md, gitignored) | The repository |
| Settings, user | ~/.claude/settings.json | You, every project |
| Settings, shared project | .claude/settings.json (commit it) | Everyone on the repo |
| Settings, project local | .claude/settings.local.json (gitignored) | You, this project |
| Settings, managed | managed-settings.json or MDM | Everyone the org deploys to |

## Hands-on labs (Beyond the source)

*Illustrative snippets built from the docs. Replace the model placeholder with an exact model ID from the Models overview, and run them in a study-only project.*

Lab 1. First call with cURL, using a study-only key.

```bash
export ANTHROPIC_API_KEY="sk-ant-..."   # study-only key with a spend limit
export CLAUDE_MODEL="<exact model ID from the Models overview>"

curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d "{\"model\": \"$CLAUDE_MODEL\", \"max_tokens\": 300, \"messages\": [{\"role\": \"user\", \"content\": \"Explain prompt caching in two sentences.\"}]}"
```

Lab 2. Never treat a response as complete without reading the stop reason.

```python
import os, anthropic

client = anthropic.Anthropic()          # reads ANTHROPIC_API_KEY
MODEL = os.environ["CLAUDE_MODEL"]      # pin an exact model ID

resp = client.messages.create(
    model=MODEL, max_tokens=512,
    messages=[{"role": "user", "content": "Summarize prompt caching."}],
)
if resp.stop_reason == "max_tokens":
    print("TRUNCATED: raise max_tokens or continue the response")
elif resp.stop_reason == "refusal":
    print("Declined: retry on a fallback model")
else:
    print(resp.content[0].text)
```

Lab 3. A tool description that tells the model what to pass and what not to. Illustrative, in the style of the guide’s sample item on tool descriptions.

```json
{
  "name": "get_order_status",
  "description": "Look up the status of ONE order by its order_id, an alphanumeric ID such as A1B2C3, never a customer name. Use when the customer asks where an order is. If no order_id was given, ask for it instead of calling this tool. Returns status and carrier, or an error naming the expected ID format.",
  "input_schema": {
    "type": "object",
    "properties": {
      "order_id": {"type": "string", "description": "Alphanumeric order ID, e.g. A1B2C3. Not a name."}
    },
    "required": ["order_id"]
  }
}
```

Lab 4. Layer cache breakpoints by how often content changes, and leave the question outside the cache.

```json
{
  "model": "<exact model ID>",
  "max_tokens": 1024,
  "system": [
    {"type": "text", "text": "<static instructions and tool guidance>",
     "cache_control": {"type": "ephemeral"}},
    {"type": "text", "text": "<per-customer policy document, changes a few times a day>",
     "cache_control": {"type": "ephemeral"}}
  ],
  "messages": [{"role": "user", "content": "<the customer question>"}]
}
```

Lab 5. A deterministic guardrail: a PreToolUse hook that denies rm -rf (from the Claude Code hooks docs). Save the settings entry in .claude/settings.json and the script as .claude/hooks/block-rm.sh, then run chmod +x on it. It needs jq installed.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "if": "Bash(rm *)",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh",
            "args": []
          }
        ]
      }
    ]
  }
}
```

```bash
#!/bin/bash
# .claude/hooks/block-rm.sh
COMMAND=$(jq -r '.tool_input.command')

if echo "$COMMAND" | grep -q 'rm -rf'; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Destructive command blocked by hook"
    }
  }'
else
  exit 0  # no decision; normal permission flow applies
fi
```

## Standards and best practices (Beyond the source)

*Each link returned HTTP 200 on Dec 3, 2026.*

| Standard or guidance | Where it applies in this roadmap |
| --- | --- |
| OWASP Top 10 for LLM Applications (LLM01 Prompt Injection) | Domain 7: layered defenses for agents that read untrusted content (Steps 3, 8) |
| NIST AI Risk Management Framework | Governing, mapping, measuring and managing AI risk around your capstone (Step 8) |
| NIST SP 800-218 Secure Software Development Framework | Secure SDLC for AI features: pinning, review, CI (Steps 4, 8) |
| OWASP Secrets Management Cheat Sheet | API key handling: no client-side keys, rotation, scoping (Steps 1, 8) |
| Model Context Protocol specification | Domain 8: resources, tools, prompts, transports and authorization (Step 3) |
| JSON Schema | Tool input schemas and structured output validation (Steps 2, 8) |
| RFC 6585 (429 Too Many Requests) and RFC 9110 (HTTP semantics) | Retry-After and retryable versus non-retryable errors (Step 2) |
| AWS Builders’ Library: timeouts, retries and backoff with jitter | Resilient retry logic around 429 and 529 (Step 2) |
| Anthropic: Building effective agents | Workflow versus agent decision and tool interface design (Step 3) |
| SPDX License List | Reading a repository’s real license, as with Claude Code’s All rights reserved notice (Step 4) |

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — genai.owasp.org
- [LLM01 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) — genai.owasp.org
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — nist.gov
- [NIST SP 800-218 SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) — csrc.nist.gov
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — cheatsheetseries.owasp.org
- [OWASP LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) — cheatsheetseries.owasp.org
- [MCP specification](https://modelcontextprotocol.io/specification/latest) — modelcontextprotocol.io
- [JSON Schema specification](https://json-schema.org/specification) — json-schema.org
- [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585) — rfc-editor.org
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) — rfc-editor.org
- [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) — aws.amazon.com
- [SPDX License List](https://spdx.org/licenses/) — spdx.org

## Where the post departs, and what is unverified

| Item | In the post or source | What the primary sources say |
| --- | --- | --- |
| Free | “Anthropic offers free Program to become a Claude Certified Developer” | Training is free. The exam is $125 before any partner discount. Certification is currently only for people at Claude Partner Network organizations, with a company email. |
| Who is offering | Framed as an Anthropic announcement | It is a third party’s summary. The programme is Anthropic’s, but the post is not from Anthropic. |
| What the exam page leaves out | No fee, pass mark, validity, age or regional limits | $125, 720 of 1,000, 12 months, 18 or older, supported countries only; Pearson cannot process payments in some countries. |
| Three Academy links | Claude 101, Claude Code and Claude Platform each get a link | All three short links go to the Academy home page, not to individual courses. The MCP Introduction link does too. |
| Claude Code GitHub repository | Listed as a learning resource | It is a real, active repository (about 157,988 stars, v2.1.335 on Dec 3, 2026), but the license is All rights reserved, not open source. |
| Exam guide version | Link text says Updated Dec 7 | That is version 1.1, effective Dec 7, 2026. Older material (and the Sep 21 video) was written against version 1.0 with 53 questions. |
| Prep course | “Free full-length preparation course” | Free to watch, but made by ExamPro, which sells optional paid practice exams and notes. The course says so in its first minute. |
| Video chapters | Description lists chapters up to 7:46:06 | The video ends at 6:57:40 and the chapter times drift (batch is at 1:20:12, not 2:09:40). Use captions, as this guide does. |
| Cancellation window | Not covered in the post | The exam guide says up to 1 hour before for OnVUE and 48 hours for test centers; Pearson’s page says at least 48 hours. I could not reconcile them. |
| Prep not a guarantee | “Everything you need to get started” | The exam guide says no single course is required and no resource guarantees a pass. |

!!! note "Unverified in this guide"

    Individual Claude Academy course names and contents; the Partner Academy prep courses (they need a partner login); the quality of ExamPro’s free practice exam; how Academy completion counts toward anything; the exact cancellation window for OnVUE; and any claim about pass rates. None of these were readable without signing in or paying.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| You aren’t signed in with a partner company employee email | Your email domain is not on your organization’s partner record, or you used a personal address | Sign in with the company email. If it still fails, email partner-support@anthropic.com; adding a domain takes 7 to 10 days, so do it before you plan to sit. |
| Partner discount missing at checkout | You scheduled from a cancelled entry on the Pearson dashboard | Start again from the Partner Academy and choose Register. |
| Turned away at check-in | Name on the profile does not match the ID, or the ID is expired | Match the name exactly before scheduling; the name locks for a year once confirmed. A mismatch forfeits the fee. |
| Cannot pay for the exam | Pearson cannot process payments from some countries | Check the FAQ’s list of countries; test-center options and ID rules differ by location. |
| claude: command not found | Install directory is not on PATH | Open a new terminal, then follow the docs’ Fix your PATH steps. |
| Streamed answer ends mid-sentence | You ended on the first content_block_stop and never read the stop reason | Treat message_stop as the end and read the stop reason from message_delta. |
| Almost no cache reads | Breakpoint after the changing question, or the prefix changes every request | Put breakpoints after static content, in order of change frequency, and keep timestamps out of the cached prefix. |
| Model calls a tool with the wrong argument | Vague tool description | Name the identifier format with an example, say when not to call it, and return a structured error. |
| Hook does not block a command | Matcher or if condition does not match, or script not executable | Check the matcher, run chmod +x on the script, and confirm jq is installed. |

## Final checklist

*Your to-do list. Nothing is ticked for you, as of Dec 3, 2026.*

- [ ] Confirm your employer is in the Claude Partner Network and your company email domain is on its record
- [ ] Create a Console account and a study-only API key with a spend limit
- [ ] Download exam guide v1.1 and confirm it says effective December 7, 2026
- [ ] Self-rate all 8 domains and start a gap log
- [ ] Complete the Claude Platform and Claude Code tracks on the Academy
- [ ] Watch the prep video with the guide open and repeat the labs
- [ ] Build the capstone: custom tool or MCP server, structured output, caching, golden-set eval, one hook
- [ ] Work the three sample items and the free practice exam against a 120-minute clock
- [ ] Check your profile name against your government ID before you confirm it
- [ ] Register through the Partner Academy, choose OnVUE or a test center, and note the cancellation deadline
- [ ] Add a personal email to your Credly profile
- [ ] Put the 12-month renewal date in your calendar after you pass

## What I checked

*Status as of Dec 3, 2026.*

- [x] Resolved lnkd.in/p/e68wCZ-Y to the public LinkedIn post (no sign-in needed)
- [x] Resolved all 11 short links in the post to their destinations (all HTTP 200)
- [x] Downloaded and read the exam guide v1.1 (effective Dec 7, 2026)
- [x] Read the Pearson VUE page, the Partner Academy FAQ and Anthropic’s certification announcement
- [x] Pulled the video’s full captions and compared them with its description and chapters
- [x] Read the Claude docs pages cited in the cheat sheet
- [x] Checked each standards link (HTTP 200)
- [ ] Opened Claude Academy course pages *(script-driven app, not readable)*
- [ ] Read the Partner Academy prep courses *(needs a partner login)*
- [ ] Took the ExamPro practice exam

## Sources

- [The LinkedIn post (Zabihullah Atal, Dec 3, 2026)](https://www.linkedin.com/posts/zabihullah-atal_anthropic-claudeai-claudecode-share-7534219555167137792-VRH-/) — linkedin.com
- [Claude Certified Developer – Foundations exam guide v1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf) — cc.sj-cdn.net
- [Certification FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications) — anthropic-partners.skilljar.com
- [Claude Certification Program (Pearson VUE)](https://www.pearsonvue.com/us/en/anthropic.html) — pearsonvue.com
- [Four role-based certifications](https://claude.com/resources/articles/four-role-based-claude-certifications) — claude.com
- [Claude Partner Network](https://claude.com/partners) — claude.com
- [Claude Academy](https://academy.claude.com/) — academy.claude.com
- [CCDV-F prep course (freeCodeCamp.org on YouTube)](https://www.youtube.com/watch?v=C_1QKZAcJjk) — youtube.com
- [Claude API docs](https://platform.claude.com/docs/en/home) — platform.claude.com
- [Claude Code docs](https://code.claude.com/docs/en/overview) — code.claude.com
- [Model Context Protocol](https://modelcontextprotocol.io/) — modelcontextprotocol.io
- [anthropics/claude-code](https://github.com/anthropics/claude-code) — github.com

