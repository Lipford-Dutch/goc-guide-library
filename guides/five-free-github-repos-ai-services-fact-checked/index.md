---
title: "5 Free GitHub Repos You Can Turn Into AI Services: Step-by-Step Guide, Fact-Checked"
source_url: "https://youtu.be/LxHeTQWqDjE"
source_type: youtube
author: "Corey Ganim"
channel: "Corey Ganim"
topics: ["ai-services", "github", "lead-generation", "freelancing"]
tags: ["ai-services", "github", "scrapling", "dify", "open-seo", "openshorts", "presenton", "treg", "cold-email", "can-spam", "fact-checked"]
difficulty: intermediate
date: 2026-12-14
standards_cited: ["CAN-SPAM Act (15 U.S.C. 7704)", "16 CFR 316.5", "Dify Open Source License", "Van Buren v. United States (2021)", "hiQ Labs v. LinkedIn (9th Cir. 2022)", "OWASP Top 10 for LLM Apps 2025"]
duration: "18:50"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/107af3f4-095f-4e83-abba-74f7daad11e0"
pdf: guide.pdf
---

# 5 Free GitHub Repos You Can Turn Into AI Services: Step-by-Step Guide, Fact-Checked

Corey Ganim’s 18:50 video (AI Operator Academy, Sep 16, 2026) names five free GitHub projects and a service you can sell on each: competitor price alerts, a staff-handbook chatbot, local SEO scorecards, short-form video clips and branded sales proposals. He pairs them with a lead-finding tool, treg.to. This guide turns the video into a build-sell-deliver plan, checks every repo, price and claim against its own source on Dec 14, 2026, and adds the legal and contract steps the video skips.

**PDF:** [Download this guide (PDF)](guide.pdf)

Source video: [5 Github repos that print $$$](https://youtu.be/LxHeTQWqDjE) by Corey Ganim. Timestamps open the video at that point and are accurate to the nearest caption line.

## At a glance

| Metric | Value | Detail |
| --- | --- | --- |
| Offers | **5** | All five repos live, none archived |
| Start here | **Step 3** | Open SEO audit, the video’s own pick |
| Licence traps | **2** | Dify multi-tenant and logo rules |
| Client results shown | **0** | Every income figure is a projection |

!!! warning "Read before you email anyone"

    The dollar figures in the video are the presenter’s projections; he shows no client results. Three things can hurt you if you copy the video as is: Dify’s licence bans running a multi-tenant service without written permission, scraping can breach a site’s terms, and cold email must meet CAN-SPAM rules (advertisement label, postal address, working opt-out). Steps 4, 5 and 9 cover each.

## Overview: the playbook and the five offers

```mermaid
flowchart TB
  a(["1. Pick a free repo"]) --> b["2. Agent runs it<br/>behind the scenes"]
  b --> c["3. Sell the outcome,<br/>not AI"]
  c --> d["4. Find buyers<br/>with treg.to"]
  d --> e["5. Email with proof first"]
  e --> f{"Compliant?"}
  f -->|"Yes"| g(["6. Deliver, contract, retain"])
  f -.->|"Fix first"| e
```

| Offer (repo) | Sell | Video’s price | Buyer |
| --- | --- | --- | --- |
| Competitor prices ([Scrapling](https://github.com/D4Vinci/Scrapling)) | Weekly price and stock alerts on 3–5 rivals | $500 + $300/mo | Shopify and DTC brands, $1–10M revenue |
| Handbook bot ([Dify](https://github.com/langgenius/dify)) | Private chatbot on SOPs and price sheets | $1,500 + $250/mo | 20–100 staff, high turnover |
| Local SEO ([Open SEO](https://github.com/every-app/open-seo)) | $499 audit, then a $199/mo scorecard | $499, $199/mo | Dentists, law, HVAC, med spas |
| Clips ([OpenShorts](https://github.com/mutonby/openshorts)) | 8–10 captioned clips per episode, posted | $400/mo | Podcasters, realtors, advisers, coaches |
| Proposals ([Presenton](https://github.com/presenton/presenton)) | Branded PPTX proposal from a form or call | $2,500 + $200/mo | Sales teams sending 20+ proposals a month |

**Monthly recurring revenue at 10 clients, using the video’s own prices (before your costs).** The video gives 10-client totals for Scrapling, Dify and Open SEO and four clients for Presenton ($800 a month); the Presenton and OpenShorts bars extend its per-client prices.

| Item | Value |
| --- | --- |
| OpenShorts | $4,000 |
| Scrapling | $3,000 |
| Dify | $2,500 |
| Presenton | $2,000 |
| Open SEO | $1,990 |

## Prerequisites

- A laptop and an AI coding agent with MCP support. The video uses Claude Code; treg.to documents a Claude Code setup.
- Docker with Docker Compose 2.35 or later for the Dify, OpenShorts and Presenton builds (Dify’s docs set 2 CPU cores and 4 GiB RAM as the minimum; OpenShorts asks for 8 GB+).
- A business email domain you control, with SPF, DKIM and DMARC set up, for outreach.
- A budget for API usage: treg.to credits ($1.00 free to start), DataForSEO (a $50 minimum top-up) and an LLM key for Dify, OpenShorts and Presenton.
- A US business address you can put in the footer of every email (CAN-SPAM requires a valid physical postal address).

## Step 1. Pick one offer and write it in one sentence

**What.** Choose a single repo-backed offer. The video’s formula: pick a free repo, let the AI agent run it behind the scenes, sell the outcome (not “AI”) to a named kind of business, then find buyers with a lead tool.

**Why.** One narrow offer is easier to sell, deliver and test than five. The video itself ends by telling you to pick one repo and start (18:01).

**Watch:** [Open the video at 0:00](https://youtu.be/LxHeTQWqDjE?t=0)

**How.**

1. Read the comparison table above and score each offer on: can you state the outcome in one sentence, do you already know where to find the buyer, how much legal exposure it carries, and how many hours a client really needs.
2. Default to Open SEO (Step 3): the video’s pick (17:01), the lowest legal exposure of the five in this fact-check, and it starts with a $499 paid audit.
3. Write one line: “I give [buyer] [outcome] for [price], and I prove it with [proof] before they pay.”

### Common mistakes

- Building all five offers before selling one.
- Selling “AI” or “automation” instead of the outcome the owner pays for.
- Choosing by the biggest price instead of by who you can actually reach.

### Beyond the video

- Set a kill rule before you start: if 100 compliant emails produce no replies, change the list or the proof before you change the offer.
- Check which offers you can deliver with your own skills: scraping and handbook bots need more upkeep than an audit.

## Step 2. Set up the lead tool (treg.to) in your AI agent

**What.** treg.to is an MCP server and command-line tool that gives your agent paid lookups for people, work emails and companies. The video uses it to find owners and managers and pull verified emails.

**Why.** One account replaces separate Apollo, Hunter and People Data Labs subscriptions and bills per result (3:01).

**Watch:** [Open the video at 2:58](https://youtu.be/LxHeTQWqDjE?t=178)

**How.**

1. Create a treg.to account. Its Claude Code page says every new verified account gets $1.00 of free credit, with no card.
2. Download the install script, read it, then run it. The page gives the command as curl -fsSL https://treg.to/install.sh | sh followed by treg login; saving the file first lets you read it before it runs.
3. Ask the agent for a small test: “find 10 founders or owners of US Shopify stores with 5–50 employees, with verified work emails”.
4. Check the cost per call before scaling. The people.search page says it costs $0–$0.10 per hit, can charge for providers that bill misses, and caps a call at $1 by default (X-Treg-Route-Max-Cost).
5. Save each contact with its source and date in a sheet. You need that for opt-outs and for proving where an address came from.

```bash
curl -fsSL https://treg.to/install.sh -o treg-install.sh
less treg-install.sh   # read it first
sh treg-install.sh
treg login
```

### Common mistakes

- Assuming a flat “8 cents a record” (3:30): the docs show a routed price of $0–$0.10 per hit, so budget on the cap.
- Emailing every returned address without running the email-verify endpoint.
- Keeping no record of where each contact came from.

### Beyond the video

- treg.to’s own accuracy and cost comparisons (for example 90.4% exact match, $0.0056 per correct work email) are the vendor’s benchmarks and I did not reproduce them.
- Treat phone numbers separately from emails. Calling or texting a number raises other rules (see the unverified list).

## Step 3. Offer 1: Competitor price and stock alerts with Scrapling

**What.** Scrapling is a Python scraping framework (BSD-3-Clause, 109,347 stars on Dec 14, 2026). The video says it keeps working after a site changes. You scrape 3–5 named competitors of a Shopify brand, write the results to a Google Sheet, and alert the client when a price drops or an item sells out.

**Why.** The client learns within minutes when a rival cuts a price or runs out of stock, so they can reprice and avoid losing the sale (2:01).

**Watch:** [Open the video at 1:02](https://youtu.be/LxHeTQWqDjE?t=62)

**How.**

1. Define the product with the client: which 3–5 competitor stores, which products, and what counts as an alert (price drop, stock out, back in stock).
2. Install the fetchers and browsers. The bare package does not include them, so importing scrapling.fetchers fails without the extras.
3. Use the built-in ShopifySpider for public Shopify stores (one item per variant) and turn on the robots_txt_obey option so Disallow and Crawl-delay rules are respected.
4. Export each run to CSV or JSONL, compare it with the last run, and push changes to the client’s sheet and an email or chat alert.
5. Run it on a small server on a schedule, and add a check that alerts you when a run returns zero rows, so a silent break does not go unnoticed.
6. Quote what the video quotes: $500 setup plus $300 a month, against about $40 a month of proxies and server (2:30).

```bash
pip install "scrapling[fetchers]"
scrapling install
```

### Common mistakes

- Scraping logged-in or non-public pages.
- Hammering a site with no delay or ignoring robots.txt.
- Selling “gets past bot walls” as the feature (1:31); that is the legal-risk part, not the benefit.
- Assuming the $40 a month covers every client; the video does not say whether it is per client.

### Beyond the video

- Collect public price and stock only, and say so in the contract.
- Prefer an official feed or API when one exists. If a site blocks you after a warning, stop; continuing after a cease-and-desist is the fact pattern in hiQ v. LinkedIn.
- Scrapling’s own README says the library is for educational and research use and tells you to follow each site’s terms and robots.txt.

## Step 4. Offer 2: Private handbook chatbot with Dify

**What.** Dify (the video says “Diffy”; the repo is langgenius/dify, 163,015 stars) builds AI apps and workflows. You load a client’s SOPs, handbook and price sheets into it as a Knowledge base and give staff a chatbot that answers from those documents.

**Why.** New hires get answers in seconds instead of asking the owner, which the video says cuts onboarding from weeks to days (5:30). Companies with three or more open roles are onboarding now, so the pain is live (6:32).

**Watch:** [Open the video at 4:40](https://youtu.be/LxHeTQWqDjE?t=280)

**How.**

1. Pick the hosting. Dify Cloud is run by Dify: Professional is $59 a month per workspace (1 workspace, 3 team members, 5,000 message credits). Self-hosting the Community edition is free and runs on your own server with Docker Compose, with a single workspace.
2. Create one workspace or one self-hosted instance per client. Never put two clients in one workspace.
3. Upload the client’s documents to a Knowledge base, build a chatbot app on it, and tell it to answer only from the retrieved documents and to say when it does not know.
4. Test with 20 real questions the owner says new hires ask. Fix the documents, not the prompt, when answers are wrong.
5. Hand over access, then schedule a monthly refresh when documents change (5:00).
6. Quote $1,500 setup plus $250 a month, and pass the $59 Dify Cloud fee to the client (6:17).

### Common mistakes

- Calling Dify Cloud “your own server”. The video says you pay $59 for Dify Cloud “where you host this on your own server” (5:30); the pricing page shows Cloud is Dify-hosted and self-hosting is the free Community edition.
- Running many clients in one workspace, which the licence restricts.
- Removing Dify’s logo or copyright from the web console or app.
- Uploading HR files, payroll or customer data without a written data agreement.

### Beyond the video

- The licence is a modified Apache 2.0: you may not use the source to operate a multi-tenant environment (one tenant is one workspace) without Dify’s written authorisation, and you may not remove the logo or copyright in the web frontend. One instance per client fits the video’s plan, but get Dify’s written confirmation or buy Enterprise before you scale.
- “Private” depends on the model provider you connect: the retrieved text is sent to that provider. Choose business terms with no training on your data, or a local model, and write it into the contract.
- Test for the OWASP LLM risks that apply to a document chatbot: prompt injection (LLM01) and sensitive information disclosure (LLM02). Give staff only the documents they are cleared to see.

## Step 5. Offer 3: Local SEO audit and monthly scorecard with Open SEO

**What.** Open SEO (every-app/open-seo, MIT, 30,571 stars) is an open source Semrush and Ahrefs alternative with keyword research, rank tracking, competitor insights, backlinks, site audits and AI visibility, plus an MCP server for your agent. You sell a $499 audit, then a $199 a month two-page scorecard.

**Why.** It is the video’s most beginner-friendly offer (8:30): the audit is a paid foot in the door, and the scorecard is cheaper than the client buying Semrush themselves (10:30). Cold emails can lead with the prospect’s three worst findings as proof (11:30).

**Watch:** [Open the video at 7:30](https://youtu.be/LxHeTQWqDjE?t=450)

**How.**

1. Choose hosting. Hosted openseo.so is $10 a month. Self-hosting runs on EveryApp (a Cloudflare $5 a month plan), Docker or Cloudflare.
2. Create a DataForSEO account and add its API key. OpenSEO does not include SEO data; you pay DataForSEO as you go (a $50 minimum top-up).
3. Connect OpenSEO’s MCP server and agent skills to your agent, then run each prospect’s domain through keyword, backlink, site-audit and AI-visibility checks.
4. Pick the three worst findings with specific numbers and put them in the cold email (Step 8).
5. Deliver the monthly scorecard from the video: 30 keyword rankings, clicks, top three competitors, a Google Business Profile audit and three recommended fixes (9:01).
6. For real click numbers, connect the client’s Google Search Console; OpenSEO has a Search Console integration that you configure when self-hosting.

### Common mistakes

- Counting the $10 a month as the whole cost. Data costs come on top.
- Calling third-party estimates “exact clicks” (9:01).
- Promising rankings; you are selling a report and fixes.
- Sending prospect findings you did not double-check.

### Beyond the video

- Hosted OpenSEO adds 28% on every DataForSEO request; self-hosting avoids that markup.
- The README’s workflow list does not name a Google Business Profile audit. The repo mentions Business Profile in code, but I could not confirm a full audit feature, so test it before you sell it.
- Add a plain-language note to the scorecard saying keyword volumes and traffic are estimates.

## Step 6. Offer 4: Done-for-you short clips with OpenShorts

**What.** OpenShorts (mutonby/openshorts, MIT, 10,545 stars) turns a long video into vertical 9:16 clips with face tracking and burned-in captions. It picks 3–15 moments of 15–60 seconds with a virality score. You run it for clients who already record long-form content, QA the clips, write the hooks and schedule them.

**Why.** Clients who do not clip today will not learn a tool; they will pay for finished clips (12:31). Buyers get 30–40 shorts a month from content they already record (13:01).

**Watch:** [Open the video at 12:05](https://youtu.be/LxHeTQWqDjE?t=725)

**How.**

1. Check prerequisites: Docker and Docker Compose, a Google Gemini API key (or a local OpenAI-compatible model), and 8GB+ RAM. Expect 5–8 minutes per 8-minute video on CPU.
2. Clone the repo and review the compose file and the example environment file before you run it, then start it with Docker Compose and add your keys under Settings.
3. Process a client episode, then review every clip yourself: trim, fix captions, write the hook.
4. Schedule posts to TikTok, Reels and Shorts from the client’s own accounts. The README lists Upload-Post for self-hosted posting.
5. For the pitch, make three free clips from their latest episode and send them privately (14:00). Quote about $400 a month for four episodes, at roughly 3 hours a month per client (14:22).

```bash
git clone https://github.com/mutonby/openshorts.git
cd openshorts
# review docker-compose.yml and .env.example first
docker compose up --build
```

### Common mistakes

- Posting clips unreviewed.
- Posting a prospect’s content publicly before they agree.
- Saying it costs “pennies per run” (12:31); the README gives about $0.65 a video in Low Cost mode and about $2 in Premium mode.
- Underestimating time on a CPU-only machine.

### Beyond the video

- Get written permission to edit and republish the client’s content, including guests and music.
- Keep the original files and a log of what was posted where.
- OpenShorts also offers a hosted GPU version from $12 a month; compare that with running your own box.

## Step 7. Offer 5: Branded sales proposals with Presenton

**What.** Presenton (presenton/presenton, Apache-2.0, 12,295 stars) is an open source AI presentation generator with an API. You load a client’s brand deck as a template and add a form, so a sales rep fills a few fields and gets an editable PowerPoint proposal; a call transcript can drive the same flow (15:32).

**Why.** Proposals go out the same day instead of waiting 2–3 days for marketing, and every deck is on brand (16:00).

**Watch:** [Open the video at 14:54](https://youtu.be/LxHeTQWqDjE?t=894)

**How.**

1. Start it with the Docker command from the README, then open it on port 5001.
2. Choose the LLM in the settings (OpenAI, Gemini, Anthropic, Ollama and others are supported) and add its key.
3. Build the client’s template from their PPTX or as an HTML and Tailwind theme, so layout and brand fonts are locked.
4. Wire a form to Presenton’s API, or an automation that sends a call summary, and export an editable PPTX.
5. Quote $2,500 setup plus $200 a month for hosting and template fixes, against Gamma at $400 a month for 10 seats as the video says (16:31).
6. Close by rebuilding the prospect’s last proposal on the call (17:01).

```bash
docker run -it --name presenton -p 5001:80 -v "./app_data:/app_data" ghcr.io/presenton/presenton:latest
```

### Common mistakes

- Sending a generated proposal without a human checking prices, scope and names.
- Sending a client’s pricing to an LLM provider without telling them.
- Promising “no designer in the loop” without testing the PPTX in the client’s PowerPoint or Keynote.

### Beyond the video

- Keep an approval step: the rep reviews and signs off every proposal before it leaves.
- Brand fonts and images in a template need their own licences.
- Recording a sales call can need every party’s consent in some states; I did not verify the state rules.

## Step 8. Find the buyers and build the proof-first email

**What.** For each offer, ask your agent to pull a short list of the right companies and people through treg.to, then attach a small piece of real proof (a screenshot, a finding, free clips, a rebuilt proposal) to the first email.

**Why.** The video’s logic: once they see proof, you have earned the permission to pitch (11:30).

**Watch:** [Open the video at 4:00](https://youtu.be/LxHeTQWqDjE?t=240)

**How.**

1. Use the filters in the table below as the starting search for your chosen offer.
2. Ask the agent to add job-post signals where the video does (3+ open roles for Dify, video-editor hires for OpenShorts, proposal-writer hires for Presenton).
3. Verify every email, drop duplicates, and keep the source in the sheet.
4. Make the proof before you write: run the SEO audit, take the screenshot, cut the three clips or rebuild the proposal.
5. Write a short email: one proof, one sentence on the outcome, one low-effort question.

### Common mistakes

- Sending the same generic pitch to every address.
- Proof that you cannot back up with a link or a screenshot.
- Skipping the verification step to save a few cents.

### Beyond the video

- Do not email addresses you cannot lawfully contact (see Step 9). A smaller, targeted list beats a bigger one.
- Keep each list tied to one offer, so reply rates tell you something.

**Starting searches by offer**

| Offer | Company filter | Titles | Proof in the email |
| --- | --- | --- | --- |
| Scrapling | Shopify stores, US, 5–50 staff | Founder, owner, e-commerce manager | Screenshot of a rival’s price drop |
| Dify | Home services, property management, insurance, staffing; 20–100 staff; 3+ open roles | Owner, COO, operations | A question: how often do new hires ask what your SOPs already answer? |
| Open SEO | Dentists, law firms, HVAC, med spas; 5–30 staff; metro areas | Owner or marketing lead | Their three worst findings, with numbers |
| OpenShorts | Podcasts with 20+ episodes and no shorts, or firms hiring a video editor | Host, founder, CEO | Three free clips from their latest episode |
| Presenton | Contractors, agencies, staffing, events, commercial real estate; 20–200 staff; hiring proposal writers | VP Sales, sales ops | Rebuild their last proposal on the call |

## Step 9. Send the first 10 emails, legally

**What.** The video’s challenge: pick one repo tonight, pull 100 leads, send 10 emails tomorrow, all in under 30 minutes (18:01). This step adds the US rules the video does not mention.

**Why.** The federal CAN-SPAM law applies to commercial email, including business-to-business, and it penalises each non-compliant message.

**Watch:** [Open the video at 18:01](https://youtu.be/LxHeTQWqDjE?t=1081)

**How.**

1. Use your real name and domain in the From line and routing details; do not mislead about who sent it.
2. Write a subject line that matches the content.
3. Identify the message as an advertisement or solicitation, clearly.
4. Include a valid physical postal address.
5. Include a clear way to opt out, honour it within 10 business days, and never charge or demand extra details to opt out.
6. Keep a suppression list and check every new send against it. Send 10, not 1,000, and record opens, replies and bounces.

### Common mistakes

- Hiding the sender or using a misleading subject.
- No postal address or no opt-out link.
- Ignoring unsubscribes.
- Texting or calling the numbers the tool returns without checking the rules.

### Beyond the video

- Set SPF, DKIM and DMARC and use a separate sending domain so a bad batch does not damage your main one.
- For recipients in the EU or UK, other rules apply; the video targets the US, so stay there.
- Log the date, list source and message for each send.

## Step 10. Deliver, price and contract it properly

**What.** Turn a reply into a client with a one-page scope, a data agreement and a delivery routine. The video skips this, but it decides whether the recurring revenue lasts.

**Why.** Recurring revenue only exists if the service keeps running and the client knows what they are paying for.

**Watch:** [Open the video at 18:01](https://youtu.be/LxHeTQWqDjE?t=1081)

**How.**

1. Write a scope: what is delivered, how often, what the client must provide, and what is not included.
2. Put client data, accounts and API keys in the client’s name where you can, and record who owns the output.
3. State where the data goes: which LLM or data provider sees what, and your retention rule.
4. Add monitoring and a monthly check: scrapers break, keys expire and documents change.
5. Track your real hours per client for two months, then reprice. Setup fees in the video are $500–$2,500; check them against your hours.

### Common mistakes

- No written scope, so every request becomes free work.
- Using one shared API key across clients.
- Promising uptime or results you cannot guarantee.

### Beyond the video

- Have a lawyer review your standard terms once. I did not verify local contract or insurance requirements.
- Keep each client’s data in its own folder, workspace or instance and delete it when the contract ends.

## Step 11. Run a 30-day test, then decide

**What.** Treat the first month as an experiment, not a business plan. Measure it, then double down, change the list, or stop.

**Why.** The video’s earnings are for 4–10 clients per offer; none of that is evidence until you have your own numbers.

**Watch:** [Open the video at 18:01](https://youtu.be/LxHeTQWqDjE?t=1081)

**How.**

1. Count emails sent, delivered, replied, calls booked, audits or pilots sold, and clients kept.
2. Log the real hours spent on each client against the video’s estimates (10 hours a month for Scrapling and Open SEO, 3 hours per OpenShorts client).
3. Compute margin: price minus API, hosting and proxy costs minus your hours.
4. After 30 days, decide: continue, change the list or proof, switch offers, or stop.

### Common mistakes

- Judging by the revenue slide instead of your own replies and hours.
- Adding a second offer before the first one has a paying client.

### Beyond the video

- Set your own pass and fail thresholds before you start so you cannot move them afterwards.

## Beyond the video: best-practice additions

- Legal first: CAN-SPAM for every email, each site’s terms before scraping, Dify’s licence before you host more than one client, and a written content licence before you edit a client’s video.
- Data protection: tell the client which LLM and data providers see their data, and keep clients in separate workspaces, instances and API keys.
- AI risk: test chatbots against prompt injection and sensitive information disclosure (OWASP LLM01 and LLM02) before handover.
- Human review: nothing AI-made (clips, proposals, SEO findings) goes to a client’s customer without a person checking it.
- Costs: add data, API, hosting and your own hours to every price; the video counts only some of them.
- Proof over promise: the video’s own method (show proof first) is the strongest part; keep it and drop the income projections.

## What the video says, and what I found

*Checked against each project’s own pages on Dec 14, 2026.*

| Claim in the video | What I found (Dec 14, 2026) | Verdict |
| --- | --- | --- |
| Five repos are free and open source | Scrapling BSD-3-Clause, Open SEO MIT, OpenShorts MIT, Presenton Apache-2.0. Dify is a modified Apache 2.0 licence with extra conditions (GitHub shows it as “other”). | Mostly true |
| “Diffy”, 156,000 stars | The repo is langgenius/dify with 163,015 stars. Not archived, pushed today. | Name wrong, stars fine |
| Dify Cloud is $59 a month and you host it on your own server | Professional is $59 a month per workspace and is hosted by Dify. Self-hosting is the free Community edition, single workspace. | Partly wrong |
| Open SEO about $19,000 stars, about $10 a month in hosting | 30,571 stars. The README gives a $10 a month hosted subscription; self-hosting needs your own DataForSEO API key (pay as you go, $50 minimum top-up), and hosted adds 28% to data requests. | Cost understated |
| Semrush is about $250 a month | Semrush’s pricing page lists SEO at $139, SEO plus AI Search at $199 and a higher tier at $299 a month on monthly billing. | In range, not exact |
| OpenShorts almost 5K stars, costs “pennies” a run | 10,545 stars, MIT. The README gives about $0.65 a video in Low Cost mode and about $2 in Premium mode. | Cost understated |
| Opus Clip costs $29 a month | Opus Clip lists Starter at $15 a month and Pro at $29 monthly ($14.50 on annual billing). | Matches Pro only |
| Presenton over 10K stars, number 1 trending repo of the day once | 12,295 stars, Apache-2.0. I could not verify the trending claim. | Stars fine, trending unverified |
| Gamma costs $400 a month for 10 seats | gamma.app timed out when fetched. A third-party price list shows Pro at $25 a seat monthly, about $250 for 10 seats. | Unverified, probably high |
| Treg searches 60+ providers, about 8 cents a record | The people.search page says routed across 27 providers at $0–$0.10 per hit, and some providers bill misses. The site lists 119 platforms and 4,300+ endpoints. | Different figures |
| Open SEO audits Google Business Profile and shows clicks | The README lists keyword, rank, competitor, backlink, site audit and AI visibility workflows, and the repo has a Search Console integration. A Business Profile audit is not named in the README. | Partly unverified |
| 10 clients means $3,000 a month for about 10 hours (Scrapling), $1,990 for about 10 hours (Open SEO) | The arithmetic holds (10 × $300; 10 × $199), but the hours (about 1 hour per client) are the presenter’s estimate with no evidence. | Math right, hours unverified |

## Standards and sources

| Source | Used for | Checked |
| --- | --- | --- |
| [Scrapling repository](https://github.com/D4Vinci/Scrapling) | BSD-3-Clause, active, install steps, robots_txt_obey, ShopifySpider, disclaimer | Read Dec 14, 2026 |
| [Dify repository and LICENSE](https://github.com/langgenius/dify/blob/main/LICENSE) | Multi-tenant and logo conditions | Read Dec 14, 2026 |
| [Dify pricing](https://dify.ai/pricing) | Professional $59, Team $159, Community self-hosted free, Enterprise custom | Read Dec 14, 2026 |
| [Dify Docker Compose docs](https://docs.dify.ai/en/self-host/quick-start/docker-compose) | 2 CPU cores, 4 GiB RAM, Docker Compose 2.35.0+ | Read Dec 14, 2026 |
| [Open SEO repository](https://github.com/every-app/open-seo) | MIT, hosted $10/mo, DataForSEO key, 28% hosted markup, workflows, self-host options | Read Dec 14, 2026 |
| [DataForSEO pricing](https://dataforseo.com/pricing) | Pay as you go, $50 minimum top-up | Read Dec 14, 2026 |
| [OpenShorts repository](https://github.com/mutonby/openshorts) | MIT, Docker setup, Gemini key, $0.65 and $2 per video, hosted from $12/mo | Read Dec 14, 2026 |
| [Presenton repository](https://github.com/presenton/presenton) | Apache-2.0, Docker command, LLM providers, API, PPTX export | Read Dec 14, 2026 |
| [treg.to people.search](https://treg.to/catalog/endpoints/treg.people.search) and [Claude Code page](https://treg.to/agents/claude-code) | 27 providers, $0–$0.10 per hit, $1 free credit, install steps | Read Dec 14, 2026 |
| [Semrush pricing](https://www.semrush.com/pricing/), [OpusClip pricing](https://www.opus.pro/pricing) | Competitor price points | Read Dec 14, 2026 |
| [15 U.S.C. § 7704 (CAN-SPAM)](https://www.law.cornell.edu/uscode/text/15/7704) and [16 CFR § 316.5](https://www.law.cornell.edu/cfr/text/16/316.5) | Advertisement label, postal address, opt-out within 10 business days, no fee to opt out | Read Dec 14, 2026 |
| [Van Buren v. United States (2021)](https://supreme.justia.com/cases/federal/us/593/19-783/) and [hiQ Labs v. LinkedIn (9th Cir. 2022)](https://cdn.ca9.uscourts.gov/datastore/opinions/2022/04/18/17-16783.pdf) | How courts read the Computer Fraud and Abuse Act for scraping; not a licence to ignore a site’s terms | Read summaries and opinion text Dec 14, 2026 |
| [OWASP Top 10 for LLM Apps 2025](https://genai.owasp.org/llm-top-10/) | LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure | Read Dec 14, 2026 |

Repo status on Dec 14, 2026: all five repositories exist at the owner and name in the video’s description, none is archived, and none redirects to a new name.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| ModuleNotFoundError: scrapling.fetchers | Only the parser package is installed | pip install "scrapling[fetchers]", then scrapling install |
| Scrapling gets a challenge page or 403 | The site blocks bots | Slow down, respect robots.txt, use an official feed, or ask the client to get permission; do not escalate to bypass |
| Dify containers will not start | Docker Compose too old or too little memory | Use Compose 2.35.0+ and at least 2 cores and 4 GiB RAM |
| Open SEO shows no data | No DataForSEO key or no balance | Add the key and top up (minimum $50) |
| OpenShorts is very slow | CPU rendering | Expect 5–8 minutes per 8-minute video, or use a GPU or the hosted version |
| Presenton port is taken | Port 5001 in use | Change the -p mapping in the docker run command |
| treg.to costs more than expected | Routed lookups pay for misses | Lower the cost cap and verify emails before enriching |
| No replies after 100 emails | Weak proof, wrong list, or poor deliverability | Check SPF, DKIM and DMARC, tighten the list, make the proof more specific |

## Caveats: where the video departs from best practice

- Scraping: the video leads with “gets past bot walls”. Best practice is public data only, robots.txt obeyed, polite rates and an official feed where one exists.
- Dify: the video does not mention the multi-tenant or logo conditions, and says Cloud is self-hosted.
- Privacy: “a private chatbot” is only as private as the model provider you connect.
- Email: no mention of CAN-SPAM, postal address or opt-outs.
- Costs and hours: several are understated (Open SEO data costs, OpenShorts cost per run, one hour per client) and none are backed by client results.
- Commercial interest: the video promotes the presenter’s paid community (AI Operator Academy) several times (9:50, 18:30) and a $1 free credit tool; I found no sign of paid placement, but the video states none either.

## Not verified

- Gamma’s current price per seat (gamma.app did not load).
- Presenton’s “number one trending” status.
- Whether OpenSEO can audit a Google Business Profile end to end.
- treg.to’s accuracy and cost comparisons against other tools.
- Phone and text rules (TCPA and the Do Not Call list) and state call-recording consent rules; I did not fetch them.
- EU and UK email rules.
- Whether one Dify Community instance per client counts as multi-tenant to Dify; only Dify can say.
- The FTC’s CAN-SPAM guide page returned 404 when fetched, so I used the statute and rule text.

## Final checklist

- [ ] I picked one offer and wrote it in one sentence.
- [ ] I installed the tool and tested it on my own data first.
- [ ] I checked the licence and terms of the repo and of any site I scrape.
- [ ] I know which LLM or data provider sees client data, and the client does too.
- [ ] I made real proof for each prospect before emailing.
- [ ] Every email has an honest From and subject, an advertisement label, a postal address and a working opt-out.
- [ ] I keep a suppression list and honour opt-outs within 10 business days.
- [ ] I have a one-page scope and a data agreement ready.
- [ ] A person reviews anything AI-made before it reaches a client’s customer.
- [ ] I log hours and costs per client and review them at day 30.

*Found by Grok Bot on Dec 14, 2026. Not legal advice.*
