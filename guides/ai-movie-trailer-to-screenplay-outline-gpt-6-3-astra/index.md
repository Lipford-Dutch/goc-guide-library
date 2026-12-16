---
title: "From AI Movie Trailer to Screenplay Outline: GPT 6.3 Astra and SimpliGen Video Studio, Fact-Checked and Mapped to Beats, Scene Cards and Loglines"
source_url: "https://youtu.be/35QzlLzjhhY"
source_type: youtube
author: "SimpliGen"
channel: "SimpliGen"
topics: ["screenwriting", "story-outlines", "ai-video", "previsualization", "local-ai"]
tags: ["screenplay", "treatment", "beat-sheet", "save-the-cat", "logline", "scene-cards", "simpligen", "gpt-6.3-astra", "minimax-h3", "codex", "ai-video", "video"]
difficulty: intermediate
date: 2026-12-15
standards_cited: ["Save the Cat 15-beat sheet (Blake Snyder)", "Three-act structure", "Sequence approach (Paul Joseph Gulino, eight sequences)", "Logline elements: who, wants what, opposed by, risks what (Raindance)", "Screenplay scene headings: INT./EXT., location, time (Script Magazine, Dave Trottier)", "MiniMax H3 Community License Agreement (territory clause)", "U.S. Copyright Office, Copyright and AI Part 2 (2025)", "WGA MBA AI provisions (2023, expanded 2026)", "YouTube altered or synthetic content disclosure", "FTC Endorsement Guides, 16 CFR 255.5"]
duration: "7:35"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/7a5b1429-9f78-48cb-b3a2-9a01da6ea1e1"
pdf: guide.pdf
---

# From AI Movie Trailer to Screenplay Outline: GPT 6.3 Astra and SimpliGen Video Studio, Fact-Checked and Mapped to Beats, Scene Cards and Loglines

*Screenplay hook: use the video's AI-film workflow (logline pitch, character casting, shot timeline, review, retakes, story cards) as a previsualization and outlining method for your own screenplay outlines.*

Based on SimpliGen's video "GPT 6.3 Astra Makes 1 Hour+ AI Movies for $0/Month, Destroys Seedance2.5 & Higgsfield" (7:35, published Dec 12, 2026). The channel is the company that sells the product, so treat the video as an advertisement. This guide turns its demo into steps you can follow, checks its claims against the vendors' own pages and licences, and maps each technique onto standard screenplay outline structure, with a fill-in template and a worked example.

**PDF:** [Download this guide (PDF)](guide.pdf)

## At a glance

| Metric | Value | Detail |
| --- | --- | --- |
| Video | **7:35** | SimpliGen channel, published Dec 12, 2026; ends with a discount code |
| What the demo makes | **A trailer, 9 shots** | Not the "1 hour+" movie in the title; the trailer runs about 40 seconds on screen |
| Real cost to start | **$179 once** | SimpliGen + Video Studio list price; plus a Windows PC with an NVIDIA GPU, plus any Codex plan or API use |
| Licence flag | **MiniMax H3 excludes the US** | The video model's open-weight licence excludes the US, EU, UK and South Korea |

| | |
| --- | --- |
| **Source video** | SimpliGen, "GPT 6.3 Astra Makes 1 Hour+ AI Movies for $0/Month, Destroys Seedance2.5 & Higgsfield", 7:35, Dec 12, 2026. [youtu.be/35QzlLzjhhY](https://youtu.be/35QzlLzjhhY) |
| **Transcript** | Full transcript with per-line timestamps from youtube-transcript-api (173 caption lines). youtubetotranscript.com returned a Cloudflare check page, and YouTube caption download returned HTTP 429. Step links point to chapter starts and transcript lines. |
| **Is the video about writing?** | No. It is a product demo of an AI video tool. The screenwriting connection is practical: the demo's workflow mirrors how a screenwriter moves from logline to beat sheet to scene cards to a revised draft, and the rendered shots can serve as a previs or pitch piece for an outline. |
| **Checked on** | Dec 15, 2026: SimpliGen product, pricing, GPU and agent docs; OpenAI GPT-6.3 Astra model page and Codex pricing; MiniMax H3 model card and licence; U.S. Copyright Office, WGA, YouTube and FTC pages; Save the Cat, Script Magazine and Raindance pages. |

!!! warning "Read this before you buy or render"

    "$0/month" is not "$0". SimpliGen + Video Studio is a one-time purchase listed at $179 ($149 add-on if you already own SimpliGen), and it runs only on Windows 10/11 with an NVIDIA GTX 16-series or newer GPU. The agent in the demo is OpenAI Codex running GPT-6.3 Astra, a cloud service with plan limits. Separately, the MiniMax H3 Community License says its open weights and their outputs are not authorized for use in the United States. Check that before you render anything you plan to publish. This is not legal advice.

## Overview

**What the video shows.** An assistant panel inside SimpliGen Video Studio, driven by the Codex agent on GPT-6.3 Astra, takes a short brief, pitches a logline, waits for "go", casts two leads as portraits, lays nine shots on a timeline, renders each shot with picture and sound using the MiniMax H3 video model, accepts a human review note, re-renders one shot, adds two story cards and exports a trailer ([3:20](https://youtu.be/35QzlLzjhhY?t=200) to [6:30](https://youtu.be/35QzlLzjhhY?t=390)).

**What this guide adds for a screenwriter.** The same loop is a good way to test an outline: write the logline, cast the characters, break the outline into scene cards, previsualize the key beats, review what the pictures reveal about the story, and revise the outline. Your outline stays the human-authored document; the AI clips are sketches.

**The workflow at a glance**

```mermaid
flowchart TD
  a(["Your outline: logline, beats"]) --> b["Brief the agent<br/>Pitch first, build nothing until I say go"]
  b --> c{"Logline and pitch approved?"}
  c -->|"Revise"| b
  c -->|"Go"| d["Cast the leads<br/>One portrait per character"]
  d --> e["Scene cards on the timeline<br/>One card per shot, cast and sound noted"]
  e --> f["Render shots locally<br/>MiniMax H3, picture and sound"]
  f --> g["Human review<br/>Watch every clip yourself"]
  g --> h{"Shot matches the beat?"}
  h -->|"No: write a retake note"| f
  h -->|"Yes"| i["Story cards over the turns<br/>Cut and export"]
  i --> j(["Compare with the outline<br/>Revise beats, keep the script yours"])
```

## Prerequisites

| Need | Detail | Source |
| --- | --- | --- |
| Windows PC | Windows 10 or 11, 64-bit. No macOS or Linux version. | [SimpliGen GPU check](https://www.simpligen.io/gpu-check) |
| NVIDIA GPU | Local generation needs an NVIDIA GTX 16-series or newer; AMD and Intel graphics cannot generate locally. 16 GB+ VRAM runs the heavier video models. | [SimpliGen pricing](https://www.simpligen.io/pricing), GPU check |
| Memory and disk | 16 GB RAM minimum, 32 GB recommended for video; models of 10 to 30 GB, ideally on an SSD | SimpliGen GPU check |
| SimpliGen licence | $179 for SimpliGen + Video Studio, or $149 add-on for existing owners; bought through Gumroad | [Video Studio page](https://www.simpligen.io/video-studio) |
| An agent | The demo uses Codex with GPT-6.3 Astra. Codex is included in ChatGPT plans with usage limits; API-key use is billed by usage. | [Codex pricing](https://chatgpt.com/codex/pricing/) |
| Your outline | A logline and a beat outline or scene list for the story you want to test | This guide, template below |
| Optional cloud | Token packs from $5 if your GPU cannot run a model; local generation never costs tokens | SimpliGen pricing |

## Step 1. Separate the sales pitch from the workflow

| | |
| --- | --- |
| **From the video** | [0:00 Introduction](https://youtu.be/35QzlLzjhhY?t=0), [0:57 Local AI vs Cloud Subscriptions](https://youtu.be/35QzlLzjhhY?t=57) |
| **What it is** | The first three minutes claim GPT-6.3 Astra is "the best visual model", that it "destroys" Seedance 2.5, Higgsfield and Fable 5.2, and that you can make "one hour long AI movies for $0 a month". |
| **Why it matters** | Knowing which lines are claims and which are steps keeps you from buying on a promise the demo does not show. |

1. **List the claims.** "Best visual model", "perfect consistency across all characters and locations" (1:23), "1 hour+" movies, "$0 a month", "cancel your Seedance 2.5 and Higgsfield subscription" (0:58).
2. **Check who is speaking.** The channel is SimpliGen, the seller. The description links to its own purchase page.
3. **Note the hedge.** At 2:00 the narrator says of the local output: "Now, is it better than Seedance? Maybe not."
4. **Note what is shown.** The finished piece is a trailer built from nine shots (4:26), not a one-hour film.

### Common mistakes

- ✗ Taking the title as a tested comparison. No benchmark, side-by-side scoring or method is given.
- ✗ Reading "$0 a month" as "free". See Step 2.

### Beyond the video

- GPT-6.3 Astra is real: OpenAI lists it as a reasoning model for "complex coding, visual design, and research" that accepts text, image and audio input. OpenAI's launch page compares it with Claude Fable 5.2 and Gemini 4 Neon on coding and professional-work benchmarks, not on video generation quality ([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra), [model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra)).
- In the demo, Astra writes and directs; the pictures and sound come from MiniMax H3 (4:47). So the video quality depends on H3 and your hardware, not on Astra alone.

## Step 2. Work out the real cost and check the licence

| | |
| --- | --- |
| **From the video** | [2:59](https://youtu.be/35QzlLzjhhY?t=179): "Simpligen does come at a one-time cost. After that, you own it for life"; [7:20 Discount Code](https://youtu.be/35QzlLzjhhY?t=440) |
| **What it is** | A budget and permissions check before you install anything. |
| **Why it matters** | The cost is upfront hardware and a licence, and the video model carries territory terms the video never mentions. |

1. **Price the software.** SimpliGen alone is $49.99; SimpliGen + Video Studio is $179; the Video Studio add-on is $149 (SimpliGen pricing and Video Studio pages, checked Dec 15, 2026).
2. **Price the hardware.** A Windows PC with a suitable NVIDIA GPU, 32 GB RAM recommended for video.
3. **Price the agent.** Codex is in ChatGPT plans, from Free (limited) to Plus at $20/month and Pro from $100/month; API-key use is usage-based. GPT-6.3 Astra on the API is $8 per million input tokens and $40 per million output tokens.
4. **Check the model licence.** The MiniMax H3 Community License defines "Excluded Territories" as "the European Union, the United Kingdom, the Republic of Korea and the United States of America", and says you "may not use, reproduce, modify, distribute, or display the MiniMax H3 Works or any of their Outputs or results outside the Applicable Territory". MiniMax says people in those regions can contact it about a licence, and that its hosted API is available globally.
5. **Ask before you buy if you are in the US.** Ask SimpliGen support whether its H3 use is covered for US users, or choose another video model in the studio.

### Common mistakes

- ✗ Forgetting electricity, storage and render time. Local is not costless; it is paid once in hardware and time.
- ✗ Assuming a discount. The video says "almost 50% off" at 3:13 and "about 70% off" at 7:21, and calls it a "Black Friday" code on a video published Dec 12.

### Beyond the video

- The studio page says it can "render on your own PC, or in the cloud for tokens", so some shots may cost cloud tokens if your GPU cannot run the model.
- Keep a record of which model made each clip; licence terms differ by model.

| Cost item | Video says | Checked Dec 15, 2026 |
| --- | --- | --- |
| SimpliGen + Video Studio | One-time cost | $179 one-time |
| Video Studio add-on | Not stated | $149 |
| Monthly fee | "$0 a month" | No SimpliGen subscription; Codex plan or API may cost money |
| Cloud rendering | Not discussed | Optional token packs from $5 |
| Hardware | "your own PC" | Windows + NVIDIA GTX 16-series or newer |

## Step 3. Set up the studio and the agent

| | |
| --- | --- |
| **From the video** | [3:20 GPT 6.3 Astra & SimpliGen Studio Setup](https://youtu.be/35QzlLzjhhY?t=200): "On the right is the assistant… I pick Codex as the agent and then the brand new model, 6.3 Astra." |
| **What it is** | Install SimpliGen, activate the licence, and choose the agent and model in the in-app assistant. |
| **Why it matters** | The assistant can start renders and exports, so you want its approval cards working before you give it a big job. |

1. **Install SimpliGen** on Windows and paste the licence key from the Gumroad email; existing owners add the Video Studio key under Settings, "Your licences".
2. **Let the local engine install** on first launch.
3. **Open the assistant** and pick the agent (Codex) and the model (GPT-6.3 Astra).
4. **Keep approvals on.** SimpliGen's MCP reference says the in-app assistant's token is flagged so that generations, film renders and exports return an approval card, and nothing runs until you approve.

### Common mistakes

- ✗ Buying from a reseller. SimpliGen says the only official site is simpligen.io and the only official distribution is its linked Gumroad page.
- ✗ Connecting an outside agent with cloud spending allowed. SimpliGen's agent docs suggest a spend cap; set it to 0 for local-only.

### Beyond the video

- Outside agents such as Claude Code or Cursor can also connect through the @simpligen/mcp connector with a pairing token you can revoke (SimpliGen AI Agents docs).
- If video renders crash near the end, SimpliGen says low system RAM can be the cause and suggests raising the Windows page file.

## Step 4. Write the brief and ask for the logline first

| | |
| --- | --- |
| **From the video** | [3:38](https://youtu.be/35QzlLzjhhY?t=218) to [4:01](https://youtu.be/35QzlLzjhhY?t=241): "one rule, pitch first and build nothing until I say go." Astra returns "the log line. When a drought exposes a submerged village, a reservoir engineer discovers evidence that her father buried a secret there 30 years ago." |
| **What it is** | Give the story idea and require a pitch before any generation. |
| **Why it matters** | The logline is the first line of any outline. Approving it first stops the tool from rendering shots for a story you do not want. |

1. **Start from your own outline.** Paste your logline or a short premise, and say it is your story.
2. **Add the gate.** "Pitch first and build nothing until I say go."
3. **Test the logline** against four elements: who, wants what, opposed by whom or what, and risks what (Raindance).
4. **Approve or revise** before casting.

### Common mistakes

- ✗ Letting the tool invent the premise when you already have one. Say "use my logline unchanged".
- ✗ Accepting a logline with no opposition or stakes.

### Beyond the video

- The demo logline names the protagonist (a reservoir engineer), the inciting situation (a drought exposes a submerged village) and a question (her father's buried secret), but it does not state opposition or stakes. Tighten it before outlining.
- Keep your brief and outline in your own files; the outline is your authored work.

## Step 5. Cast the characters

| | |
| --- | --- |
| **From the video** | [4:03](https://youtu.be/35QzlLzjhhY?t=243) to [4:24](https://youtu.be/35QzlLzjhhY?t=264): "Cast the two leads first… Each lead gets a portrait… that portrait is the reference that keeps a face the same in every shot." |
| **What it is** | Create one reference portrait per main character in Character Studio. |
| **Why it matters** | Consistent faces make a previs readable; for the outline, the casting step forces you to define each character's look and role. |

1. **Ask for the leads to be cast first.**
2. **Approve each character card.** The demo says SimpliGen stops and asks before anything runs (4:13).
3. **Review each portrait** against your character descriptions.
4. **Write a character line** for each lead in your outline: role, want, flaw, look.

### Common mistakes

- ✗ Using a photo of a real person without consent. Use invented faces for invented characters.
- ✗ Approving portraits that do not match the character's age, role or period.

### Beyond the video

- SimpliGen's Characters docs say a base can be built from menus or from an uploaded photo; for previs, invented faces avoid likeness issues.
- Casting is also a story decision: the B Story in Save the Cat often carries the theme, so cast that character too.

## Step 6. Turn the outline into scene cards on the timeline

| | |
| --- | --- |
| **From the video** | [4:26](https://youtu.be/35QzlLzjhhY?t=266) to [4:38](https://youtu.be/35QzlLzjhhY?t=278): "all nine shots land on the timeline at once, each with its shot written out, its sound described, and Mara or Elias cast into the shots they're in. One card for all nine renders." |
| **What it is** | Each shot becomes a card with a description, sound and cast. |
| **Why it matters** | This is the scene-card (index-card) stage of outlining: one unit per card, in order. |

1. **Map each beat to one or more shots.** Use your beat sheet, not the tool's guesses.
2. **Give each card a scene heading** in standard form: INT. or EXT., location, time, for example "EXT. RESERVOIR SHORE - DAY" (Script Magazine, Dave Trottier).
3. **Check cast and sound** on every card.
4. **Approve the batch** only after reading every card.

### Common mistakes

- ✗ Letting nine shots stand in for a whole outline. Nine shots cover a trailer, not a feature.
- ✗ Mixing description into scene headings; description belongs in the action lines.

### Beyond the video

- Number cards by beat (for example "Midpoint - shot 5") so the timeline stays tied to structure.

## Step 7. Render and review the clips yourself

| | |
| --- | --- |
| **From the video** | [4:42 Local Rendering & Clip Review](https://youtu.be/35QzlLzjhhY?t=282): shots render "with MiniMax H3… at 1080p"; [5:33](https://youtu.be/35QzlLzjhhY?t=333): "Astra can't play video inside the app, so a visual review isn't something it can honestly do." |
| **What it is** | Render the approved shots and watch each one. |
| **Why it matters** | The human review is where story problems show up; the agent cannot watch the clips. |

1. **Render locally** and wait for the clips to land in order.
2. **Watch every clip**, with sound.
3. **Compare each clip with its beat.** Does it show what the beat needs?
4. **Write notes** in plain language, one problem per note.

### Common mistakes

- ✗ Trusting the agent's summary of a clip it cannot play.
- ✗ Skipping sound. H3 generates picture and sound together, and dialogue problems are easy to miss.

### Beyond the video

- MiniMax lists H3 output as 4 to 15 seconds per clip, 24 fps, with native stereo audio; base output is 768p, with 2K through a separate regeneration step. The video says 1080p, which is not one of the resolutions MiniMax lists; it may be a SimpliGen setting (unverified).
- Keep a review log: shot, beat, problem, decision.

## Step 8. Write retake notes and keep take history

| | |
| --- | --- |
| **From the video** | [5:44](https://youtu.be/35QzlLzjhhY?t=344) to [6:14](https://youtu.be/35QzlLzjhhY?t=374): in the doorway shot "the wall beside Mara turns from plaster into stone halfway through, and she walks past the house instead of into it." The new take "walks straight in", and "the first take stays in the clip's history." |
| **What it is** | Give a precise correction, approve the retake card, compare before and after. |
| **Why it matters** | A precise note is a rewrite note: say what should happen, in order. |

1. **Describe the fault** (continuity error, wrong action).
2. **Describe the fix as an action.** "One continuous move behind Mara through the doorway into the dark, half-flooded room."
3. **Approve the retake card.**
4. **Compare takes** and keep the better one.

### Common mistakes

- ✗ Vague notes like "make it better".
- ✗ Fixing a shot when the real problem is the beat in the outline.

### Beyond the video

- The demo itself contradicts "perfect consistency" (1:23): the wall changes material mid-shot, and one shot moved the characters from a kitchen to a workshop (5:15).

## Step 9. Add story cards and cut the trailer

| | |
| --- | --- |
| **From the video** | [6:21](https://youtu.be/35QzlLzjhhY?t=381) to [6:30](https://youtu.be/35QzlLzjhhY?t=390): "Astra adds two story cards over the turns. The water receded, and his secret surfaced." |
| **What it is** | Text cards placed at turning points, then export. |
| **Why it matters** | The turns are the act breaks and midpoint of your outline; cards make them visible. |

1. **Mark the turns** in your outline: end of Act 1, midpoint, end of Act 2.
2. **Place story cards** over those turns only if they help a viewer follow.
3. **Approve the export.**
4. **Watch the cut** against the outline.

### Common mistakes

- ✗ Using cards to explain what the scenes should show.
- ✗ Calling a trailer a movie. The result is a pitch piece.

### Beyond the video

- In a screenplay, on-screen text is written as a SUPER or title; keep it minimal.

## Step 10. Feed what you learned back into your outline

| | |
| --- | --- |
| **From the video** | Not in the video. This step is the screenwriting use of the workflow. |
| **What it is** | Compare the previs with your beat sheet and revise the outline. |
| **Why it matters** | Seeing beats played out shows pacing, missing setups and weak turns. |

1. **Lay the clips beside your beat sheet.**
2. **Mark beats** that were unclear, too long or missing.
3. **Revise the outline** in your own words.
4. **Record AI use** in your notes: which tool, which model, which shots.

### Common mistakes

- ✗ Replacing your outline with the tool's version.
- ✗ Treating rendered shots as final footage.

### Beyond the video

- Under the WGA agreements, generative AI is not a writer, and a company cannot require a writer to use AI; if you write under a WGA agreement, follow its AI terms.

## Screenplay hook: mapping the video to a Treatment / Story Blueprint

The video is not about writing. The connection is a workflow: its steps line up with the stages a screenwriter already uses, and its output can previsualize scenes before outlining. This guide keys that workflow to a **Treatment / Story Blueprint**, the numbered-section format used to turn a raw idea into an industry-readable blueprint: positioning, logline and pitch or promise, tone, theme, world rules, characters, narrative frame, the story in three acts, set pieces and images, open questions, and next steps. The next-steps workflow runs in this order: lock the story spine, **write three test scenes** before page one, build the beat sheet and scene outline, draft, then do separate passes.

| Video technique | Timestamp | Treatment / Story Blueprint section | Next-steps stage it supports |
| --- | --- | --- | --- |
| Brief with "pitch first" | [3:38](https://youtu.be/35QzlLzjhhY?t=218) | 1. Positioning; 2. Logline & Pitch/Promise | Lock the story spine: approve the promise before anything is rendered |
| Logline returned for approval | [3:50](https://youtu.be/35QzlLzjhhY?t=230) | 2. Logline & Pitch/Promise | Check who, wants, opposition and stakes |
| Tone carried in the brief | [3:42](https://youtu.be/35QzlLzjhhY?t=222) | 3. Tone, Genre, Comparables | Put tone words in every prompt so shots match the comps |
| Approval cards | [4:15](https://youtu.be/35QzlLzjhhY?t=255) | 4. Thematic Engine | Writer's checkpoints: does the shot serve the theme or only explain it? |
| Casting the leads | [4:03](https://youtu.be/35QzlLzjhhY?t=243) | 6. Characters | One portrait per principal; test looks against character function |
| Portraits as references | [4:20](https://youtu.be/35QzlLzjhhY?t=260) | 6. Characters; 7. Narrative Frame | Keep faces consistent across the frame and the story inside it |
| Locations and rules in shot descriptions | [4:29](https://youtu.be/35QzlLzjhhY?t=269) | 5. World Rules (and Locations, where the blueprint has them) | Check that each shot obeys the world's rules |
| Story cards over the turns | [6:21](https://youtu.be/35QzlLzjhhY?t=381) | 7. Narrative Frame | Prototype the opening and closing frame |
| Nine shots on the timeline | [4:26](https://youtu.be/35QzlLzjhhY?t=266) | 8. Treatment in Three Acts | Lay act turns in order before the scene outline |
| Watching raw shots in order | [5:09](https://youtu.be/35QzlLzjhhY?t=309) | 8. Treatment in Three Acts | Read-through of act flow and pacing |
| Shot description, sound and cast per card | [4:29](https://youtu.be/35QzlLzjhhY?t=269) | 9. Set Pieces / Image System | Prototype recurring images and set pieces before outlining |
| Retake note | [5:52](https://youtu.be/35QzlLzjhhY?t=352) | 9. Set Pieces / Image System; three test scenes | Fix a shot that explains instead of showing |
| Review log | [5:33](https://youtu.be/35QzlLzjhhY?t=333) | 10. Open Questions | Record which open questions a test scene helps answer |
| Trailer export | [6:28](https://youtu.be/35QzlLzjhhY?t=388) | 11. Next Steps | A short proof piece; the outline, draft and passes still come after |

**Three test scenes.** Both blueprints ask for three test scenes written before page one, and both use the same test: if a scene only explains, cut until a person is left, or revise before outlining. The AI previs loop (brief, cast, shot cards, render, human review, retake) is a cheap way to see whether a test scene plays visually before you write it. It does not replace writing the scene.

**Structure map.** Save the Cat splits a story into three acts: Act 1 (thesis), Act 2 (antithesis) and Act 3 (synthesis), with 15 beats. The sequence approach divides a feature into eight sequences of about ten to fifteen minutes (Gulino). Inside section 8, Treatment in Three Acts, label each act's movements with these beats so the turns are easy to find.

```mermaid
flowchart LR
  s1["Lock story spine<br/>Positioning, Logline, Theme, Characters"] --> s2["Three test scenes<br/>Write, then previs and review"]
  s2 --> g{"Scenes sustain tension<br/>without explanation?"}
  g -->|"No: revise"| s2
  g -->|"Yes"| s3["Beat sheet + scene outline<br/>Treatment in Three Acts"]
  s3 --> s4["First draft<br/>industry format"]
  s4 --> s5["Separate passes<br/>then synopsis and feedback"]
```

**Beat reference**

```mermaid
flowchart LR
  subgraph A1["Act 1: Setup"]
    b1["Opening Image"] --> b2["Theme Stated"] --> b3["Setup"] --> b4["Catalyst"] --> b5["Debate"] --> b6["Break into Two"]
  end
  subgraph A2["Act 2: Confrontation"]
    b7["B Story"] --> b8["Fun and Games"] --> b9["Midpoint"] --> b10["Bad Guys Close In"] --> b11["All Is Lost"] --> b12["Dark Night of the Soul"]
  end
  subgraph A3["Act 3: Resolution"]
    b13["Break into Three"] --> b14["Finale"] --> b15["Final Image"]
  end
  b6 --> b7
  b12 --> b13
```

## Reusable fill-in template: Treatment / Story Blueprint

Copy this table into your blueprint or outline document. Fill the "Your notes" column yourself. Use the video-technique column to decide what to previs, and the next-steps column to see when.

| Blueprint section | What it holds | Your notes (fill in) | Video technique to use | Next-steps stage | Previs? | Review note |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Positioning | How the title and premise set up audience expectations, and the turn | | Brief the agent with the costume and the turn | Lock the story spine | Optional | |
| 2. Logline & Pitch/Promise | Logline; one-breath pitch or promise | | "Pitch first, build nothing until I say go" | Lock the story spine | No | |
| 3. Tone, Genre, Comparables | Genre, tone, comparable films | | Put tone words in every prompt | Lock the story spine | Optional | |
| 4. Thematic Engine | Central question and secondary theme | | Approve only shots that serve the theme | Lock the story spine | No | |
| 5. World Rules | Numbered rules of the story world | | Check each shot against the rules | Lock the story spine | Optional | |
| 6. Characters | Principals, wants, needs, flaws, arcs | | Cast portraits; one per principal | Lock the story spine | Yes | |
| 7. Narrative Frame | Opening and closing frame, if any | | Story cards and frame shots | Lock the story spine | Optional | |
| 8. Treatment in Three Acts | Act I, Act II-A, Act II-B, Act III, present tense | | Shot cards on the timeline in act order | Beat sheet and scene outline | Yes | |
| 9. Set Pieces / Image System | Recurring images and set pieces to protect | | Prototype each image as a short shot | Before and during the three test scenes | Yes | |
| Three test scenes | Three scenes written before page one | | Brief, render, review, retake each scene | Three test scenes | Yes | |
| 10. Open Questions | Undecided story choices and recommendations | | Note which questions a previs helps test | Lock the story spine; revisit in passes | No | |
| 11. Next Steps | Scene outline, draft, separate passes | | Keep previs as reference, not as script | Scene outline, then draft, then passes | No | |

**Beat checklist inside section 8 (optional).** Opening Image, Theme Stated, Setup, Catalyst, Debate, Break into Two, B Story, Fun and Games, Midpoint, Bad Guys Close In, All Is Lost, Dark Night of the Soul, Break into Three, Finale, Final Image. Beat positions are the approximate percentages Save the Cat publishes; treat them as guides.

## Worked example (invented story, for illustration only)

**Example logline.** When a night-shift ferry engineer finds a passenger list with her own name crossed out, she must find who put it there before the last crossing, while the harbour master's silence suggests he already knows.

| Element | Example |
| --- | --- |
| Who | June, a night-shift ferry engineer |
| Wants what | To learn who crossed her name off the list |
| Opposed by | Whoever wrote the list; the harbour master, who will not talk |
| Risks what | Her life on the last crossing, and her trust in the only person who raised her |

| Beat | Example outline | Video technique applied (example) |
| --- | --- | --- |
| Opening Image | EXT. FERRY DECK - NIGHT. June alone on the empty deck, checking the engine log. | Cast June's portrait; render one establishing shot |
| Theme Stated | A deckhand jokes, "Nobody on this boat tells the truth after midnight." | Scene card with the line |
| Setup | June's routine, her late father the former harbour master, the new harbour master avoiding her | Scene cards |
| Catalyst | She finds the passenger list with her name crossed out. | Render the shot; check the list is readable |
| Debate | She asks the harbour master; he tells her to finish her shift. | Watch for pacing |
| Break into Two | She decides to search the harbour office before the last crossing. | Story card: "Before the last crossing" |
| B Story | Her younger brother, who wants to sell the family boat | Cast the brother |
| Fun and Games | She searches offices, questions crew, finds old logs. | Render two or three trailer shots |
| Midpoint | She learns the list was printed on her father's old typewriter. | Story card over the turn |
| Bad Guys Close In | The harbour master locks the office; the crew stop talking. | Review continuity of the office set |
| All Is Lost | The list turns up in her own locker. | Retake note if the shot does not show the locker clearly |
| Dark Night of the Soul | June sits in the engine room, doubting her memory. | Scene card with engine sound only |
| Break into Three | Her brother admits he saw the harbour master with the list. | Story card |
| Finale | On the last crossing she confronts the harbour master and learns the truth. | Render key shots; compare takes |
| Final Image | EXT. FERRY DECK - DAWN. June on the deck, the engine log closed. | Compare with the Opening Image |

This example is invented for the guide; it is not from the video.

**Example mapped to the Treatment / Story Blueprint (invented).**

| Blueprint section | Ferry-engineer example | Previs use |
| --- | --- | --- |
| 1. Positioning | Sells itself as a quiet night-shift mystery; turns into a story about trust | One ordinary deck shot that later feels watched |
| 2. Logline & Pitch/Promise | See the example logline above | Approve before rendering |
| 3. Tone, Genre, Comparables | Procedural mystery, quiet dread | Tone words: cold deck lights, low engine hum |
| 4. Thematic Engine | Trust versus suspicion | Keep shots on June's choices, not explanations |
| 5. World Rules | Night crossings only; the office is locked after the last run | Check shots obey these rules |
| 6. Characters | June, the harbour master, her brother | Cast three portraits |
| 7. Narrative Frame | Opens and closes on the ferry deck | Compare opening and closing shots |
| 8. Treatment in Three Acts | Acts follow the beat table above | Lay act turns on the timeline |
| 9. Set Pieces / Image System | The crossed-out list; the engine log; the typewriter | Prototype each image |
| Three test scenes | The list found; the harbour master refusing; the locker | Write, then previs and review each |
| 10. Open Questions | Who crossed out the name | Note what a test scene reveals |
| 11. Next Steps | Scene outline, draft, passes | Use previs as reference only |


## Beyond the video: best-practice additions

- **Keep the outline human-authored.** The U.S. Copyright Office says copyright protects human-authored expression, including creative selection, arrangement and modification, but not purely AI-generated material, and that prompts alone do not give enough control. Your written outline and script are the core of your authorship.
- **Disclose realistic AI video when publishing.** YouTube requires creators to disclose realistic AI-generated scenes that did not occur.
- **Treat the video as advertising.** It is made by the seller and ends with a discount code. The FTC Endorsement Guides address disclosure of material connections.
- **Check model licences by territory** before publishing, especially MiniMax H3 in the US.
- **Use invented characters** rather than real people's likenesses.
- **Keep a provenance log**: tool, model, version, prompt, date and approvals for each shot.
- **Previs the turns first**: Catalyst, Break into Two, Midpoint, All Is Lost, Break into Three and Final Image give the most outline feedback per render.

## Standards and sources

| Standard or source | What it supports | Link |
| --- | --- | --- |
| Save the Cat 15 beats | Beat names, acts and approximate positions | [savethecat.com/get-started](https://savethecat.com/get-started) |
| Sequence approach | Eight sequences of ten to fifteen minutes in a feature | [Gulino, The Sequence Approach (archive.org)](https://archive.org/stream/screenwritingthesequenceapproachpauljosephgulino/Screenwriting%20The%20Sequence%20Approach%20-%20Paul%20Joseph%20Gulino_djvu.txt) |
| Logline elements | Who, wants what, opposed by, risks what | [Raindance](https://raindance.org/the-four-elements-of-a-powerful-log-line/) |
| Scene headings | INT./EXT., location, time | [Script Magazine, Dr. Format](https://scriptmag.com/screenplays/ask-dr-format-a-crash-course-in-scene-headings) |
| SimpliGen product and prices | $179 / $149, Windows only | [Video Studio](https://www.simpligen.io/video-studio), [Pricing](https://www.simpligen.io/pricing) |
| SimpliGen system requirements | NVIDIA GTX 16-series+, RAM, disk | [GPU check](https://www.simpligen.io/gpu-check) |
| SimpliGen agents and approvals | MCP connector, approval cards, spend cap | [AI Agents](https://www.simpligen.io/docs/agents), [MCP reference](https://www.simpligen.io/docs/agents/mcp-reference) |
| OpenAI GPT-6.3 Astra | Model description, inputs, pricing | [Model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra), [Launch](https://openai.com/index/introducing-gpt-6-3-astra) |
| Codex pricing | Plan inclusion and limits | [Codex pricing](https://chatgpt.com/codex/pricing/) |
| MiniMax H3 | Clip length, resolution, audio | [Model card](https://huggingface.co/MiniMaxAI/MiniMax-H3) |
| MiniMax H3 licence | Excluded territories include the US | [Licence](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE), [Licence Q&A](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/QA-about-License.md) |
| U.S. Copyright Office, AI Part 2 | Human authorship and AI outputs | [Report](https://www.copyright.gov/ai/) |
| WGA AI provisions | AI is not a writer; consent rules | [WGA AI](https://www.wga.org/contracts/know-your-rights/artificial-intelligence) |
| YouTube disclosure | Realistic AI scenes need disclosure | [YouTube Help](https://support.google.com/youtube/answer/14328491) |
| FTC Endorsement Guides | Material connection disclosure | [16 CFR 255.5](https://www.ecfr.gov/current/title-16/section-255.5) |
| MPA and Seedance | Industry copyright dispute context | [Variety, Feb 20, 2026](https://variety.com/2026/film/news/motion-picture-association-bytedance-seedance-letter-1236668577/) |

## Troubleshooting

| Problem | Likely cause | What to do |
| --- | --- | --- |
| No local generation on a Mac or AMD GPU | SimpliGen local engine is Windows and CUDA only | Use a supported NVIDIA Windows PC, or paid cloud tokens |
| Render crashes near the end | System RAM or page file too small | Close other apps; raise the Windows page file (SimpliGen docs) |
| First render very slow | Model loading from a slow disk | Keep models on an SSD |
| Agent starts work before you approve the pitch | Brief lacked the gate | Say "pitch first and build nothing until I say go" |
| Face changes between shots | Shot not tied to the character portrait | Cast the character into the shot on its card |
| Setting or props change mid-shot | Model drift, as in the demo's doorway shot | Write a precise retake note |
| Agent says the clips look fine | It cannot play video in the app | Watch every clip yourself |
| Codex hits usage limits | Plan limits on GPT-6 Astra-class models | Wait for reset, use a lower model, or check your plan |
| Unsure whether you may publish H3 output in the US | Territory clause in the H3 licence | Ask SimpliGen or MiniMax, or use another model; get legal advice if needed |

## Caveats: where the video departs from best practice, and what is unverified

**Departs from best practice**

- **"$0/month" hides upfront costs.** The software is a one-time purchase ($179 with Video Studio), needs qualifying hardware, and the agent is a cloud service with plan limits.
- **The title promises "1 hour+" movies; the demo is a nine-shot trailer.** No long-form film is shown or timed.
- **"Perfect consistency" is contradicted by the demo**, which shows a wall changing from plaster to stone and a kitchen becoming a workshop.
- **Model licence not mentioned.** MiniMax H3's open-weight licence excludes the US, EU, UK and South Korea.
- **Discount claims conflict**: "almost 50% off" at 3:13 versus "about 70% off" at 7:21, with urgency language.
- **Seller-made video** presented as a comparison, with no method or benchmark.
- **No mention of AI disclosure, copyright or authorship** for published AI video.

**Unverified**

- That GPT-6.3 Astra is "the best visual model" or "destroys" Seedance 2.5, Higgsfield and Fable 5.2.
- That Seedance or Higgsfield cost "thousands" or "hundreds of thousands of dollars" for a movie.
- That the demo trailer was made for $0 beyond the licence.
- The 1080p figure for H3 output in SimpliGen.
- Whether SimpliGen holds rights to supply H3 to users in excluded territories.
- Whether the discount code still works.
- Render times and hardware used in the demo.

## Final checklist

- [ ] I know the real cost: licence, Windows + NVIDIA hardware, and any Codex plan or API use.
- [ ] I checked the video model licence for my country.
- [ ] I started from my own logline and outline.
- [ ] My logline names who, wants what, opposition and stakes.
- [ ] The agent was told to pitch first and wait for "go".
- [ ] Each lead has an approved portrait and a character line in my outline.
- [ ] Each scene card has a standard scene heading, action, sound, cast and beat label.
- [ ] I watched every clip myself, with sound.
- [ ] Retake notes describe the fix as an action.
- [ ] Story cards mark real turns only.
- [ ] I compared the previs with my beat sheet and revised the outline myself.
- [ ] I logged tool, model and prompts for each shot.
- [ ] I will disclose realistic AI video if I publish it.
- [ ] I filled in the outline template for my story.
- [ ] I mapped the video techniques to my Treatment / Story Blueprint sections.
- [ ] I wrote my three test scenes before building the scene outline.

## Video chapters

| Time | Chapter |
| --- | --- |
| [0:00](https://youtu.be/35QzlLzjhhY?t=0) | Introduction |
| [0:57](https://youtu.be/35QzlLzjhhY?t=57) | Local AI vs Cloud Subscriptions |
| [3:20](https://youtu.be/35QzlLzjhhY?t=200) | GPT 6.3 Astra & SimpliGen Studio Setup |
| [4:10](https://youtu.be/35QzlLzjhhY?t=250) | Character Casting & Timeline Planning |
| [4:42](https://youtu.be/35QzlLzjhhY?t=282) | Local Rendering & Clip Review |
| [5:54](https://youtu.be/35QzlLzjhhY?t=354) | Retakes, Story Cards & Final Trailer |
| [7:20](https://youtu.be/35QzlLzjhhY?t=440) | Discount Code |
