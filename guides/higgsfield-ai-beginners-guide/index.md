---
title: "Higgsfield AI for Beginners: Five-Level Step-by-Step Guide to Images, Video, Casting, Cinema Studio and Claude Automation"
source_url: "https://youtu.be/vUr95tjMedQ"
source_type: youtube
author: "Metics Media (presenter: Caleb)"
channel: "Metics Media"
topics: ["ai-video", "ai-image", "higgsfield", "claude", "mcp"]
tags: ["higgsfield", "ai-video", "ai-image", "seedance", "soul-id", "elements", "cinema-studio", "genjutsu", "claude", "mcp", "ai-disclosure", "fact-check", "video"]
difficulty: beginner-to-intermediate
date: 2026-12-23
standards_cited: ["Higgsfield Help Center: Soul ID, Seedance, Cinema Studio, credits and MCP connection", "Higgsfield pricing explained (official blog, Oct 2026)", "Higgsfield Terms of Use: ownership and commercial use of generations", "Anthropic Help Center: Using Skills in Claude", "Model Context Protocol (MCP) custom connectors", "YouTube Help: Disclosing use of GenAI content", "TikTok Support: AI-generated content labeling", "U.S. Copyright Office, Copyright and Artificial Intelligence Part 2: Copyrightability", "FTC Endorsement Guides, 16 CFR Part 255"]
duration: "1:11:28"
page_url: "https://cursor.com/canvas/store-6dc5dbe7-5708-4a11-8439-0bfe0e9a7646/0a6c60d6-4ca0-47d8-94ca-f711d7bca466"
pdf: guide.pdf
---

# Higgsfield AI for Beginners: Five-Level Step-by-Step Guide to Images, Video, Casting, Cinema Studio and Claude Automation

Based on Metics Media's video "The Ultimate Beginner's Guide to Higgsfield AI" (1:11:28, published Nov 16, 2026). The presenter, Caleb, takes a complete beginner through five levels: generating a first image, video and voiceover; casting consistent characters, props and locations as Elements, including an AI version of yourself with Soul ID; remixing a trending clip with Genjutsu; directing a multi-scene heist in Cinema Studio; and automating the whole loop by connecting Claude to Higgsfield over MCP. Prompts are written with Claude using a free Higgsfield skill that the video links. This guide turns the walkthrough into numbered steps, each with what, how, why and common mistakes, and checks the video's claims against Higgsfield's, Anthropic's, YouTube's and TikTok's own documentation.

**PDF:** [Download this guide (PDF)](guide.pdf)

> **Transcript note** YouTube caption downloads were rate-limited from the build machine, so this guide is based on a local Whisper transcription of the video's audio plus inspection of key video frames. Every timestamp link below points to the second where the step happens. Where a detail came from a frame rather than the narration, the guide says so.

## At a glance

The video is a solid beginner's path, and its core habits hold up: write structured prompts, draft at low quality before paying for 1080p, and save anything that must stay the same as an Element. The main corrections are about money, plans and publishing. The prices on screen are a limited "11.11" sale, Seedance 2.5 is not on the Starter plan, and the video never mentions labeling realistic AI clips before posting.

| Metric | Value | Detail |
| --- | --- | --- |
| Video length | **1:11:28** | 35 chapters in five levels, from first image to Claude automation |
| Plans shown | **$19 / $35 / $65** | Sale prices per month billed yearly, read from the frame at 5:08; list prices are $19 / $59 / from $129 |
| Image cost shown | **6.5 credits** | GPT Image 2 at batch size 1; batch size 4 cost 26 credits (11:10) |
| Soul ID photos | **20 or more** | Higgsfield's help center: 20 to 80 photos of one person; paid plan required |

## Overview

Higgsfield is a web platform that bundles many image, video and audio models behind one interface, with credits as the currency. The video's workflow pairs it with Claude: you describe an idea loosely, often by voice, Claude (with the Higgsfield skill installed) returns a prompt written for the target model, and you paste that prompt into Higgsfield. Later, the same Claude chat connects to Higgsfield through MCP and runs generations itself.

```mermaid
flowchart TD
  A["Idea, described by voice or typed"] --> B["Claude + Higgsfield skill writes the prompt"]
  B --> C["Higgsfield: image, video, audio or Cinema Studio"]
  C --> D{"Draft looks right?"}
  D -- No --> B
  D -- Yes --> E["Generate in 1080p or upscale"]
  E --> F["Download and edit: cuts, sound effects, music"]
  F --> G["Label realistic AI content, then post"]
```

## Prerequisites

| Item | What the video uses | Notes checked against official docs |
| --- | --- | --- |
| Higgsfield account with credits | Ultra plan; Plus and Starter can follow along | Every generation costs credits; the free plan has no monthly credits and can add a watermark |
| Seedance 2.5 access | Seedance 2.5 Draft for video and Cinema Studio | Higgsfield says Seedance 2.5 is available on Plus and above, not Starter |
| Soul ID | Used in Level 2 to cast the presenter | Training and using a Soul ID both require a paid plan |
| Claude account | Free plan is fine; presenter uses Opus 5.5 at max effort | Skills work on Free, Pro, Max, Team and Enterprise plans, with code execution enabled |
| Claude Desktop app | Download from claude.com/download | Skills can also be managed on claude.ai |
| Free Higgsfield skill | Google Drive link in the video description | A third-party skill file; review it before uploading (see Beyond the video) |
| 20+ photos of yourself | Frames pulled from the presenter's YouTube videos | Only for Soul ID; use photos you have the right to use |
| A video editor | Premiere Pro; CapCut or DaVinci Resolve also suggested | Needed for the final assembly, sound effects and music |

## Video chapters

| Time | Chapter | Time | Chapter |
| --- | --- | --- | --- |
| [0:00](https://youtu.be/vUr95tjMedQ?t=0) | Opening Video | [36:47](https://youtu.be/vUr95tjMedQ?t=2207) | Put Your Cast Into a Video |
| [2:13](https://youtu.be/vUr95tjMedQ?t=133) | Intro | [42:38](https://youtu.be/vUr95tjMedQ?t=2558) | Level 3: Remixing |
| [5:05](https://youtu.be/vUr95tjMedQ?t=305) | Pick Your Higgsfield Plan | [43:40](https://youtu.be/vUr95tjMedQ?t=2620) | Put Yourself Into a Trend |
| [5:42](https://youtu.be/vUr95tjMedQ?t=342) | Set Up Claude & Free Skill | [45:37](https://youtu.be/vUr95tjMedQ?t=2737) | Upscale and Post Your Clip |
| [8:06](https://youtu.be/vUr95tjMedQ?t=486) | Level 1: Generating | [47:45](https://youtu.be/vUr95tjMedQ?t=2865) | Level 4: Directing |
| [9:26](https://youtu.be/vUr95tjMedQ?t=566) | Set Up Your First Image | [49:16](https://youtu.be/vUr95tjMedQ?t=2956) | Start a Cinema Studio Project |
| [11:30](https://youtu.be/vUr95tjMedQ?t=690) | Write Your Prompt with Claude | [50:52](https://youtu.be/vUr95tjMedQ?t=3052) | Pick Your Model & Settings |
| [14:28](https://youtu.be/vUr95tjMedQ?t=868) | Turn Your Image Into a Video | [51:57](https://youtu.be/vUr95tjMedQ?t=3117) | Write Your Shots with Claude |
| [16:54](https://youtu.be/vUr95tjMedQ?t=1014) | Save Credits with Drafts | [53:26](https://youtu.be/vUr95tjMedQ?t=3206) | Generate Your Scene |
| [20:49](https://youtu.be/vUr95tjMedQ?t=1249) | Generate a Voiceover | [55:44](https://youtu.be/vUr95tjMedQ?t=3344) | Add Your Own Voice to a Scene |
| [23:27](https://youtu.be/vUr95tjMedQ?t=1407) | Find Everything You've Made | [57:15](https://youtu.be/vUr95tjMedQ?t=3435) | Make Your Second Scene |
| [24:08](https://youtu.be/vUr95tjMedQ?t=1448) | Level 2: Casting | [1:00:29](https://youtu.be/vUr95tjMedQ?t=3629) | Build a Story Scene by Scene |
| [25:42](https://youtu.be/vUr95tjMedQ?t=1542) | Plan Your Cast with Claude | [1:02:24](https://youtu.be/vUr95tjMedQ?t=3744) | Level 5: Automating |
| [27:37](https://youtu.be/vUr95tjMedQ?t=1657) | Create a Prop Element | [1:04:38](https://youtu.be/vUr95tjMedQ?t=3878) | Make a Whole Scene From One Chat |
| [28:40](https://youtu.be/vUr95tjMedQ?t=1720) | Use References: Logos and Photos | [1:09:16](https://youtu.be/vUr95tjMedQ?t=4156) | Finish Your Video in an Editor |
| [30:12](https://youtu.be/vUr95tjMedQ?t=1812) | Create a Character Element | [1:10:51](https://youtu.be/vUr95tjMedQ?t=4251) | Next Steps |
| [31:45](https://youtu.be/vUr95tjMedQ?t=1905) | Create a Location Element | | |
| [33:10](https://youtu.be/vUr95tjMedQ?t=1990) | Cast Yourself with Soul ID | | |

## Step-by-step guide

### Setup: plans, Claude and the Higgsfield skill

### Step 1: Choose a Higgsfield plan ([5:05](https://youtu.be/vUr95tjMedQ?t=305))

**What:** Create a Higgsfield account and pick a plan with credits. The presenter uses Ultra and says Starter and Plus can follow almost everything.

**How:**
1. Open the pricing page (the video's link is an affiliate link with a "65% OFF" offer).
2. Switch between monthly and yearly billing at the top right.
3. Compare Starter, Plus and Ultra, pick one, and complete sign-up.

**Why:** Every generation costs credits, and some models and features are limited by plan. Higgsfield's pricing explainer (Oct 2026) lists Starter at $19/month with 270 credits, Plus at $59 with 1,200, and Ultra from $129 with 3,000, 6,000 or 9,000. It also says Seedance 2.5 is available on Plus and Ultra only, and Soul ID needs a paid plan.

**Common mistakes:**
- Choosing Starter and then finding Seedance 2.5, the model used throughout the video, is not included.
- Treating the sale prices on screen as normal prices. The frames at 5:08 and 5:18 show an "11.11 special sale" with Plus at $35 and Ultra at $65 per month billed yearly, against list prices of $59 and $129.
- Forgetting that unused subscription credits do not roll over when they reset.

### Step 2: Install Claude Desktop and upload the free Higgsfield skill ([5:42](https://youtu.be/vUr95tjMedQ?t=342))

**What:** Set up Claude as the prompt writer and add the video's free Higgsfield skill so Claude follows Higgsfield prompting practices.

**How:**
1. Download and install the Claude Desktop app, then sign in.
2. Under the message box, pick a model. The presenter uses Opus 5.5; on the free plan you may only see Sonnet or Haiku, so use the best model available.
3. Pick an effort level. The presenter uses max, and notes that extra or high also work while using less of your allowance.
4. Download the free skill from the video description.
5. In Claude, click the plus icon, hover over Skills, click Browse skills, then Add, then Upload skill, and drop in the downloaded file.
6. Close the panel. Claude uses the skill on its own whenever you ask about Higgsfield.

**Why:** The skill encodes prompt formats for Higgsfield, including character sheets for Elements. Anthropic's help center confirms that custom skills can be uploaded on Free, Pro, Max, Team and Enterprise plans, and that code execution and file creation must be enabled for skills to work.

**Common mistakes:**
- Skills not appearing or not running because code execution is turned off in Settings.
- Running max effort for every small prompt and using up your Claude allowance faster than needed.
- Uploading a skill file from an unknown source without opening it first.

### Level 1: Generating images, video and voiceover

### Step 3: Learn the Higgsfield layout ([8:06](https://youtu.be/vUr95tjMedQ?t=486))

**What:** Get oriented on the home screen before generating anything.

**How:**
1. The Explore tab is a showcase of new and popular features; it changes often.
2. The top navigation holds Image, Video and Audio, where most work happens, plus tabs such as MCP, Cinema Studio and Genjutsu (visible in the frames).
3. The folder icon opens Assets, where everything you generate is saved.
4. Your profile in the top right shows your plan and remaining credits.

**Why:** Knowing where results and credits live makes it easy to track spending and find earlier generations.

**Common mistakes:** Expecting the Explore page to match the video; Higgsfield releases features often.

### Step 4: Set up your first image ([9:26](https://youtu.be/vUr95tjMedQ?t=566))

**What:** Open Create Image and set the model, aspect ratio, quality and batch size.

**How:**
1. Hover over Image and click Create image.
2. Read the bottom bar left to right: plus for reference uploads, @ for Elements, the model picker (default GPT Image 2 in the video), aspect ratio, quality and resolution, and batch size.
3. Set the aspect ratio to 16:9 if the image will become a full-frame video.
4. Keep batch size at 1 to start. The presenter shows one image costing 6.5 credits and a batch of 4 costing 26.

**Why:** Settings decide cost. Batch size multiplies the credit cost directly, so test with one image first.

**Common mistakes:**
- Leaving batch size high from an earlier session and burning credits.
- Choosing an aspect ratio that does not match the final video.

### Step 5: Write the image prompt with Claude ([11:30](https://youtu.be/vUr95tjMedQ?t=690))

**What:** Describe your idea loosely to Claude and let it return a prompt written for Higgsfield.

**How:**
1. In Claude, start a new chat.
2. Type, or click the microphone and speak: "Write me a prompt for Higgsfield" followed by the subject, action, setting and look. The demo asks for a monkey in a black cloak and helmet holding a glowing red lightsaber at a house party, shot like a real photo.
3. Wait for the reply, hover over the prompt and click copy.
4. Paste it into the Higgsfield prompt field and click Generate.

**Why:** Structured prompts give more predictable results. Higgsfield's Seedance guide recommends the order subject and action, setting and lighting, camera move, then mood or style.

**Common mistakes:**
- Copying Claude's commentary along with the prompt.
- Accepting the first result without checking it matches your idea.

### Step 6: Review, try other models and download ([13:38](https://youtu.be/vUr95tjMedQ?t=818))

**What:** Inspect the generated image, optionally regenerate with a different model, and save it.

**How:**
1. Click the image to open it.
2. If you dislike the style, close it and regenerate the same prompt with another image model.
3. Click Download at the bottom right to save the file.

**Why:** Each model has its own look, and availability depends on your plan and changes often.

**Common mistakes:** Regenerating many times on expensive models instead of changing the prompt; every completed generation is charged, including ones you do not keep.

### Step 7: Turn the image into a video ([14:28](https://youtu.be/vUr95tjMedQ?t=868))

**What:** Send the image to Create Video as the starting frame and write a motion prompt.

**How:**
1. With the image open, click Turn to video on the right, or go to Video, then Create video.
2. Check the video model card at the top; it opens on the last model used. The presenter picks Seedance 2.5.
3. Back in the same Claude chat, paste in the image so Claude can see it, and ask for a prompt that turns it into a five-second video, describing the action and camera feel.
4. Copy the returned prompt. You can also skip the starting frame and generate from text alone, or upload references with the plus button.

**Why:** Image references make video results more predictable than text alone, per Higgsfield's Seedance guide.

**Common mistakes:**
- Starting a new Claude chat and losing the context of the image.
- Assuming Seedance 2.5 is on every plan.

### Step 8: Save credits with drafts, then upgrade to 1080p ([16:54](https://youtu.be/vUr95tjMedQ?t=1014))

**What:** Test motion cheaply with the draft model, refine the prompt, and only then render the final quality.

**How:**
1. Paste the video prompt.
2. Set sound on or off, then change the model to Seedance 2.5 Draft.
3. Set duration to 5 seconds, keep 16:9, leave quality at 480p and set bitrate to high (settings read from the narration).
4. Click Generate draft and wait.
5. Review the motion. If it is wrong, either rerun or ask Claude for a more specific prompt, as the presenter does to get a circular lightsaber swing and a more reactive crowd.
6. When the draft is right, click Generate in 1080p at the bottom right, then download.

**Why:** Drafts are the cheapest way to learn how the model responds. Higgsfield's Seedance page says a draft checks composition, motion and timing at lower cost, and upgrading keeps the draft's prompt, references and settings.

**Common mistakes:**
- Rendering finals at 1080p while still exploring ideas.
- Expecting a perfect clip on the first try; the presenter stresses that video takes several iterations.

```mermaid
flowchart TD
  A["Paste prompt, choose Seedance 2.5 Draft, 480p"] --> B["Generate draft"]
  B --> C{"Motion and timing right?"}
  C -- No --> D["Ask Claude for a more specific prompt"]
  D --> B
  C -- Yes --> E["Generate in 1080p"]
  E --> F["Download final clip"]
```

### Step 9: Generate a voiceover ([20:49](https://youtu.be/vUr95tjMedQ?t=1249))

**What:** Create a narration clip with text to speech.

**How:**
1. Hover over Audio and click Text to speech.
2. Note the three audio options at the top: Text to speech, Voice change (keeps the words, swaps the voice) and Translate (changes the language). You can also upload your own recording.
3. Choose a voice model and click Select voice; the presenter uses the voice "Killian". Preview voices before choosing.
4. Paste the script, for example a mock trailer line, and click Generate.
5. Play the result and download it from the right side.

**Why:** A separate voiceover can be layered over clips in an editor.

**Common mistakes:** Picking a voice without previewing it against the tone of the clip.

### Step 10: Find everything you have made ([23:27](https://youtu.be/vUr95tjMedQ?t=1407))

**What:** Use Assets to locate past generations.

**How:** Click the folder icon at the top, then filter by Images or other types on the left.

**Why:** Reusing earlier generations as references or Elements saves credits.

**Common mistakes:** Regenerating an asset you already made because you did not check Assets.

### Level 2: Casting with Elements and Soul ID

### Step 11: Understand why casting matters ([24:08](https://youtu.be/vUr95tjMedQ?t=1448))

**What:** Learn why the same prompt gives a different-looking subject each time, and how Elements fix it.

**How:** The presenter reruns the Level 1 monkey prompt and gets a different monkey. The fix is to save anything that must stay the same as an Element, in one of three categories: Character, Location or Prop.

**Why:** Higgsfield's consistency guide says a reference anchors one generation but drifts across separate ones, while a saved Element is reused in every prompt with @.

**Common mistakes:** Trying to keep consistency by repeating long descriptions instead of saving Elements.

| Element type | Example in the video | Saved from |
| --- | --- | --- |
| Prop | Silver briefcase with a lime green handle and logo | A generated image with a logo reference |
| Character | Monkey in a black cloak and helmet; the presenter in a lime green puffer jacket | A character sheet image |
| Location | Living room set up for a house party; a heist vault | A generated establishing image |

### Step 12: Plan your cast with Claude ([25:42](https://youtu.be/vUr95tjMedQ?t=1542))

**What:** Ask Claude for the prompts to create each cast member.

**How:**
1. In Claude, ask for help writing prompts for a cast, and describe the prop, character and location.
2. Claude returns three prompts and recommends an image model and aspect ratio for each. In the demo it suggests GPT Image for the prop with the logo and FLUX.2 Pro for the monkey (model names as transcribed).

**Why:** Element images need to be made in a specific way, such as character sheets with several angles.

**Common mistakes:** Not writing down the exact Element names you will use; Claude may guess them later (see Step 19).

### Step 13: Create a prop Element with a logo reference ([27:37](https://youtu.be/vUr95tjMedQ?t=1657))

**What:** Generate the prop, using an uploaded logo as a reference, and save it as a Prop Element.

**How:**
1. Go to Image, then Create image, and paste the prop prompt.
2. Set the recommended model and the 1:1 aspect ratio.
3. Click plus, then Upload media, and select the logo file.
4. Click Generate and review the result.
5. At the bottom right, click the three dots, hover over Create element, choose Image element, name it (for example "briefcase"), set Category to Prop, and click Create.

**Why:** References let you place your own logo, product, room or person into a generation.

**Common mistakes:**
- Using a logo or brand you do not have rights to in commercial work.
- Saving the Element under the wrong category.

### Step 14: Use references well ([28:40](https://youtu.be/vUr95tjMedQ?t=1720))

**What:** Understand what references can do beyond logos.

**How:** Upload a product photo, a real location such as a room in your home or office, or a photo of a person you want in the video.

**Why:** References anchor the output to real material.

**Common mistakes:** Uploading photos of other people without their permission. Higgsfield's Soul ID guidance says to upload only photos of yourself or of someone who has given permission to use their likeness.

### Step 15: Create a character Element from a character sheet ([30:12](https://youtu.be/vUr95tjMedQ?t=1812))

**What:** Generate a multi-angle character sheet and save the best one as a Character Element.

**How:**
1. Remove the logo reference and paste the character prompt from Claude.
2. Set the recommended model (FLUX.2 Pro in the demo), 16:9, and batch size 4 to get options.
3. Click Generate and pick the most realistic sheet.
4. Save it with the three dots, Create element, Image element, name it, set Category to Character, and click Create.

**Why:** The three angles on the sheet help the character stay consistent across shots.

**Common mistakes:**
- Picking a stylized or cartoonish sheet when the project needs realism.
- Giving up after one batch; generating again gives four more options, at four times the cost.

### Step 16: Create a location Element with the same model ([31:45](https://youtu.be/vUr95tjMedQ?t=1905))

**What:** Generate the location and save it as a Location Element.

**How:**
1. Paste the location prompt and keep the same model used for the character.
2. Use batch size 4, generate, and pick the angle and look you like.
3. Save it as an Element named for the place, with Category set to Location.

**Why:** The presenter explains that mixing models between characters and locations can make them look slightly different and out of place together. The prop used a different model because it carried a real logo.

**Common mistakes:** Switching image models between cast members without a reason.

### Step 17: Cast yourself with Soul ID ([33:10](https://youtu.be/vUr95tjMedQ?t=1990))

**What:** Train a Soul ID so a real person's face stays consistent.

**How:**
1. Go to Image, then Soul ID character, then Create character.
2. Upload at least 20 photos with varied angles. The presenter used frames from his own videos.
3. Read and agree to the media upload agreement, then upload.
4. Name the character and leave the default model.
5. Click Create and wait for training to finish.
6. Hover over the trained character and click Generate to open Create image with the Soul ID selected.

**Why:** Higgsfield describes Soul ID as a trained identity layer: 20 to 80 photos of one person, trained once and reused. It recommends well-lit, recent photos with varied angles and expressions, at least one full-height shot, and no sunglasses or group shots. Expect "clearly the same person" rather than a pixel-identical face.

**Common mistakes:**
- Using too few photos, repeated poses, or head shots only.
- Assuming Soul ID works on the free plan; it requires a paid plan.
- Training on someone else's face without permission.

### Step 18: Make a character sheet of yourself and save it as an Element ([34:42](https://youtu.be/vUr95tjMedQ?t=2082))

**What:** Put your Soul ID into a specific outfit and full-body view, then save that as a Character Element.

**How:**
1. In Claude, upload a photo of yourself and ask for a character-sheet prompt of you in the outfit, noting that the photo is used in your Soul ID.
2. In Higgsfield, make sure your Soul ID is selected, paste the prompt and generate. The demo makes four versions.
3. Pick the best, then save it with Create element, Image element, a clear name such as "Caleb jacket", Category Character, and Create.

**Why:** Soul ID fixes the face; the character sheet fixes the wardrobe and body, so the outfit stays the same in every shot.

**Common mistakes:** Using a vague Element name that Claude will not guess correctly later.

### Step 19: Put your cast into a video ([36:47](https://youtu.be/vUr95tjMedQ?t=2207))

**What:** Generate a 15-second video that combines the prop, character, location and yourself.

**How:**
1. Ask Claude for a video prompt describing the action and style, for example a 15-second found-footage camcorder fight at the house party.
2. Go to Video, then Create video, clear earlier inputs and paste the prompt.
3. Check every @ Element tag in the prompt. Claude guessed the presenter's Element as "Caleb face", which showed in red. Delete the wrong tag, type @, and pick the correct Element, "Caleb jacket".
4. Set aspect ratio (4:3 for the camcorder look), duration 15 seconds, and keep Seedance 2.5 Draft at 480p.
5. Click Generate draft and review.
6. If you dislike the take, click Rerun; otherwise click Generate in 1080p.
7. Find saved Elements later under Assets, then Elements.

**Why:** Elements referenced with @ keep the cast consistent across shots.

**Common mistakes:**
- Not telling Claude the exact Element names.
- Leaving a red, unresolved @ tag in the prompt.

### Level 3: Remixing trends with Genjutsu

### Step 20: Put yourself into a trending clip ([43:40](https://youtu.be/vUr95tjMedQ?t=2620))

**What:** Use Genjutsu Motion Transfer to place your character into a trending video.

**How:**
1. Click Genjutsu in the top navigation. It has two tabs: Motion transfer (puts your characters and props into the movement of a video) and Object swap (changes one thing and leaves the rest).
2. Browse the motion library by category, such as Trending, Lifestyle, Fun or Pets.
3. Open a clip and click Recreate; the trend is applied on the left.
4. Remove the existing picture with the X, click to add your own, open Generations, and select your character sheet.
5. Add a prompt only if needed; the presenter says most trends only need the image swapped. Adjust any preset to fit your character.
6. Keep mode on Standard and quality at 480p, then click Generate.

**Why:** Reusing proven motion is faster than directing a new shot. A third-party summary of Higgsfield's Genjutsu launch says input clips run up to about 30 seconds and output goes up to 1080p.

**Common mistakes:**
- Generating the first try at high resolution.
- Remixing clips, music or characters owned by others without permission (see Beyond the video).

### Step 21: Upscale and post your clip ([45:37](https://youtu.be/vUr95tjMedQ?t=2737))

**What:** Upscale the 480p remix to 1080p and download it for posting.

**How:**
1. Go to Video, then Create video, then Edit video, then Upscale.
2. Click Add a video to upscale, open Generations, and pick the clip.
3. Change the upscaler from Flux upscale to Topaz Starlight Precise, which the presenter prefers and which can also upscale to 4K.
4. Click Generate, review, and download.

**Why:** Genjutsu has no "Generate in 1080p" button like Seedance drafts, so upscaling is a separate step.

**Common mistakes:** Posting 480p drafts, or posting realistic AI clips without the platform's AI label (see Beyond the video).

### Level 4: Directing in Cinema Studio

### Step 22: Start a Cinema Studio project ([49:16](https://youtu.be/vUr95tjMedQ?t=2956))

**What:** Create a project that keeps every scene of a story together.

**How:**
1. Prepare Elements first: a prop, a character and a couple of locations.
2. Hover over Video and click Cinema Studio, which opens a separate workspace.
3. On the left, click New project, name it (for example "heist"), and click Create.
4. Click the @ icon, then My elements, to see Elements made outside the project, and note their exact names for Claude.

**Why:** Create Video suits one clip; Cinema Studio keeps a multi-scene story in one place.

**Common mistakes:** Thinking Elements were lost because the project list looks empty; they are under My elements.

### Step 23: Pick the model and settings ([50:52](https://youtu.be/vUr95tjMedQ?t=3052))

**What:** Choose a video model and set format, resolution, duration and batch size.

**How:**
1. The default Cinema Studio model gives director controls, but the presenter finds it inconsistent and switches to Seedance 2.5 Draft, or Seedance 2.5 Flash if Draft is unavailable.
2. Set 16:9, 480p, and 15 seconds. The presenter builds stories in 10 to 15 second pieces and advises not going past 20 seconds.
3. Set batch size to 2 to get two takes per prompt.

**Why:** Shorter clips are easier to control, and two takes give a choice without paying for many.

**Common mistakes:** Very long single generations, which the presenter says get messy. Note that Cinema Studio 4.0 supports clips up to 30 seconds, so the 20-second advice is the presenter's preference.

### Step 24: Write your shots with Claude ([51:57](https://youtu.be/vUr95tjMedQ?t=3117))

**What:** Describe scene one to Claude, including model, length and Elements.

**How:**
1. Tell Claude you are making a short film in a Cinema Studio project, name the model, the scene number and length, and describe the action beat by beat.
2. Say you want to use saved Elements.
3. If Claude asks which Elements to use, pick the character, location and prop, or type their names.
4. Copy the returned prompt.

**Why:** Giving model, duration and Element names up front produces a prompt that fits the settings.

**Common mistakes:** Leaving out the duration, so the prompt describes more action than fits.

### Step 25: Generate, compare takes and keep the best ([53:26](https://youtu.be/vUr95tjMedQ?t=3206))

**What:** Generate two draft takes, pick one, upgrade it to 1080p, and tidy the project.

**How:**
1. Paste the prompt, confirm the character, prop and location appear, and click Generate draft.
2. Watch both takes in full and compare pacing and natural movement.
3. Click Generate in 1080p on the chosen take.
4. Remove unused drafts with the three dots, then Remove, so only approved finals remain.

**Why:** Comparing takes catches problems a single generation hides. The presenter also suggests combining the best halves of two takes in an editor.

**Common mistakes:** Removing a draft before you have checked whether part of it is better than the chosen take.

### Step 26: Add your own voice to a scene ([55:44](https://youtu.be/vUr95tjMedQ?t=3344))

**What:** Make a character speak a line in your real recorded voice.

**How:**
1. For an AI voice, simply tell Claude the character should speak and what to say.
2. For your own voice, record the line. The presenter recorded it in Premiere Pro and exported it as a video with a black screen, because he found a plain MP3 attachment did not carry the voice over properly.
3. Attach that file with the plus button.
4. Type @ in the prompt to confirm the file appears as "Video 1", and tell Claude the voice line is at @Video 1.

**Why:** The model needs to know which attached file holds the line and when it is spoken.

**Common mistakes:** Referring to the audio by the wrong name in the prompt. The black-screen workaround is the presenter's experience, not documented behavior.

### Step 27: Make your second scene ([57:15](https://youtu.be/vUr95tjMedQ?t=3435))

**What:** Continue the story with a scene that starts where the first ended.

**How:**
1. Tell Claude scene two picks up where scene one ended, describe the action, the spoken line and the attached voice file (@Video 1), and name the Elements, including the new location.
2. Paste the prompt, confirm the voice clip, character, prop and location are attached, and generate.
3. Review both takes for continuity errors. In the demo one take turned a single door into two doors when it opened.
4. Upgrade the better take to 1080p and remove unused previews.

**Why:** Watching for continuity errors, not just style, keeps scenes feeling like one story.

**Common mistakes:** Judging a take only by its best moment and missing a broken opening.

### Step 28: Build the story scene by scene ([1:00:29](https://youtu.be/vUr95tjMedQ?t=3629))

**What:** Repeat the loop for each new scene, adding Elements as the story needs them.

**How:**
1. Tell Claude what happens next.
2. Paste the prompt, generate two takes, pick the best and upgrade it.
3. Create new characters, locations, props or voices as needed.
4. At the end, download everything and combine it in an editor.

**Why:** Scene-by-scene building keeps each generation short and controllable.

**Common mistakes:** Trying to generate a whole story in one long clip.

### Level 5: Automating with Claude over MCP

### Step 29: Connect Higgsfield to Claude ([1:02:24](https://youtu.be/vUr95tjMedQ?t=3744))

**What:** Add Higgsfield as a custom connector in Claude so Claude can generate directly.

**How:**
1. In Higgsfield, hover over MCP, choose Claude, click how to connect, and copy the connector URL.
2. In Claude, click Customize, then Connectors, then Add, then Add custom connector.
3. Name it Higgsfield, paste the URL, and continue.
4. Click Add, then Connect, and approve the Higgsfield authorization.
5. Return to your Claude conversation and ask whether the connector is set up and can generate images and video. In the demo Claude listed the saved Elements and the credit balance.

**Why:** Higgsfield's help center documents this flow with the MCP server URL `https://mcp.higgsfield.ai/mcp`, with no API key, and says an active paid subscription is required.

**Common mistakes:**
- Connecting the wrong account.
- Forgetting that the connector can see your account and spend credits.

### Step 30: Make a whole scene from one chat ([1:04:38](https://youtu.be/vUr95tjMedQ?t=3878))

**What:** Ask Claude to recreate the vault scene, approve its plan, and let it generate.

**How:**
1. Describe the scene, the saved Elements to use and the run time, about 15 seconds.
2. Review Claude's plan: shot list, model (Seedance 2.5 Draft), the 1080p upgrade if you like the draft, aspect ratio and credit cost.
3. Type "go" to approve.
4. Watch the result in the chat. Ask for another take if needed, or ask for full quality at 1080p, then download.
5. Attach voice clips or reference images directly to your Claude message; Claude uploads them to Higgsfield. Claude can also create new Elements and ask you to approve them.

**Why:** One chat replaces switching between apps, and the plan shows the credit cost before spending.

**Common mistakes:**
- Approving without reading the credit estimate.
- Assuming Unlimited or free generations apply. Higgsfield says Unlimited and free generations work only on higgsfield.ai; generations through MCP always deduct credits.

```mermaid
flowchart TD
  A["You describe the scene, Elements and length to Claude"] --> B["Claude reads saved Elements and credits in Higgsfield"]
  B --> C["Claude shows shot list, settings and credit cost"]
  C --> D{"Plan looks right?"}
  D -- No --> A
  D -- Yes --> E["Approve with 'go': Claude generates the draft"]
  E --> F{"Draft approved?"}
  F -- Revise --> A
  F -- Yes --> G["Ask for 1080p, then download"]
```

### Step 31: Finish your video in an editor ([1:09:16](https://youtu.be/vUr95tjMedQ?t=4156))

**What:** Assemble the downloaded generations into a finished film.

**How:**
1. Download every approved generation.
2. Import them into Premiere Pro, CapCut or DaVinci Resolve.
3. Place scenes back to back and splice the best parts of different takes.
4. Add sound effects and music to score the piece.

**Why:** The presenter calls editing his second "secret" to mastering Higgsfield: Higgsfield adds some sound effects, but your own edit and score make the result feel more polished.

**Common mistakes:** Publishing raw generations without trimming weak moments or balancing audio.

### Step 32: Next steps ([1:10:51](https://youtu.be/vUr95tjMedQ?t=4251))

**What:** Keep practicing and keep the skill installed.

**How:** Recap what you made: a cast, a trend clip with your character, a directed scene, and a chat-driven scene. Keep asking the installed skill questions about Higgsfield.

**Why:** Iteration is the core skill; the earlier levels build the habits the automated flow depends on.

**Common mistakes:** Jumping straight to automation before understanding drafts, Elements and credit costs.

## Beyond the video: best-practice additions

### Label realistic AI content before posting

The video ends Level 3 with "post this to TikTok, Instagram Reels, YouTube Shorts" and never mentions AI labels.

- **YouTube:** creators must disclose AI-generated or meaningfully altered content that seems realistic, including a realistic scene that did not actually occur, using the "AI use" setting in YouTube Studio. Upscaling and cloning your own voice for voiceovers are listed as examples that do not need disclosure.
- **TikTok:** creators must label AI-generated content that contains realistic images, audio or video. You can apply the creator label, and TikTok may auto-label content carrying C2PA Content Credentials.
- **Advertising and endorsements:** if an AI character promotes a product, the FTC Endorsement Guides (16 CFR Part 255) still apply to claims and material connections such as paid partnerships.

### Get consent for faces and voices

- Use Soul ID and references only with your own likeness or with permission. Higgsfield's Soul ID page says so directly.
- If you clone or upload a voice, use your own or one you are licensed to use. Several U.S. states have digital-replica and voice laws, so check the rules where you publish.

### Respect copyright and trademarks

- The demo character is a monkey dressed as Darth Vader with a lightsaber, which borrows from a well-known film franchise. Fine for a personal demo, risky in commercial or client work.
- Remixing trending clips can reuse someone else's footage, choreography or music. Cinema Studio can block a generation with "May contain protected content."
- The U.S. Copyright Office's AI report, Part 2 (January 2025), concludes that prompts alone do not give copyright in AI outputs; protection depends on sufficient human creative contribution, such as creative selection, arrangement or modification. Heavy editing, as in Step 31, helps, but do not assume an unedited generation is protected.

### Know the license and privacy terms

- Higgsfield's help center says you own your outputs and can use them commercially, but outputs are not guaranteed exclusive, and other users may generate similar results.
- Higgsfield may use your content to improve its models unless you are on an Enterprise agreement; deleting the content or account stops this going forward.
- Outputs may not be used to train, fine-tune or distill other AI models.
- Paid plans include commercial use; the free plan does not, and free outputs can carry a watermark.

### Manage credits deliberately

- The Generate button shows the cost before you confirm; check it every time you change batch size, duration or resolution.
- Subscription credits reset monthly (every 30 days on annual plans) and do not roll over. Credit Pack and Auto-Refill credits expire 90 days after purchase.
- Credits for most failed generations are returned automatically; confirm in Manage Account, then Usage.
- Generations through MCP always deduct credits, even for models that are Unlimited on the website.

### Handle third-party skills and connectors carefully

- The free skill is a file shared through Google Drive by the channel. Open it and read its contents before uploading, and remove it if you no longer use it.
- A connector gives Claude access to your Higgsfield account. Disconnect it in Claude's connector settings when you are done, and approve generation plans rather than letting a chat run unattended.

### Keep production records

- Save prompts, Element names, model and settings for each approved shot so you can recreate or extend a scene.
- Download finals promptly and back them up outside the platform.

## Standards and sources

| Source | What it supports |
| --- | --- |
| [Higgsfield: Higgsfield Pricing Explained (Oct 24, 2026)](https://higgsfield.ai/blog/higgsfield-pricing-explained) | Plan prices and credits, Seedance 2.5 on Plus and Ultra, no rollover, commercial use on paid plans |
| [Higgsfield Help Center: How do credits work?](https://higgsfield.ai/creator-hub/help-center/credits/how-credits-work) | Credit types and expiry, failed-generation refunds, MCP generations always deduct credits |
| [Higgsfield Help Center: Soul ID character](https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-create-and-use-a-soul-id-character) | 20 to 80 photos, paid plan, consent, Soul ID appears as an Element |
| [Higgsfield Help Center: How to use Seedance](https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-use-seedance) | Seedance 2.5 Draft workflow, prompt structure, Elements for consistency |
| [Higgsfield Help Center: Cinema Studio](https://higgsfield.ai/creator-hub/help-center/tools/how-do-i-use-cinema-studio) | Cinema Studio versions, native audio, protected-content blocks |
| [Higgsfield blog: consistent characters and locations](https://higgsfield.ai/blog/consistent-characters-locations) | Character sheets and Location Elements |
| [Higgsfield Help Center: ownership and commercial use](https://higgsfield.ai/creator-hub/help-center/account/who-owns-my-generations-and-can-i-use-them-commercially) | Ownership, training use, model-training restriction |
| [Higgsfield Help Center: connect Higgsfield to Claude or ChatGPT](https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent) | MCP connector URL and paid subscription requirement |
| [Anthropic Help Center: Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude) | Uploading custom skills, plan availability, code execution requirement |
| [YouTube Help: Disclosing use of GenAI content](https://support.google.com/youtube/answer/14328491?hl=en) | When realistic AI content must be disclosed |
| [TikTok Support: AI-generated content](https://support.tiktok.com/en/using-tiktok/creating-videos/ai-generated-content) | Labeling realistic AI-generated content |
| [Library of Congress: Copyright Office releases Part 2 of AI report](https://loc.gov/item/prn-25-010) | Human authorship requirement for AI outputs |
| [FTC: Endorsement Guides, What People Are Asking](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking) | Disclosure duties in promotional content |
| [Rekreate: Higgsfield Genjutsu explained](https://rekreate.ai/news/higgsfield-genjutsu) | Third-party summary of Genjutsu modes, clip limits and credit costs |

## Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| Seedance 2.5 is missing from the model list | Your plan is Starter or Free | Upgrade to Plus or Ultra, or use the best video model your plan offers, as the presenter suggests |
| Credits drop faster than expected | High batch size, long duration, high resolution, or many reruns | Check the cost on the Generate button, draft at 480p, keep batch size low, and review Usage |
| Unlimited model still charges credits | Generation ran through MCP or another tool | Unlimited applies only on higgsfield.ai; generate on the website to use it |
| Same prompt gives a different character | No Element or Soul ID attached | Save the subject as an Element and reference it with @ |
| An @ tag shows in red | Claude guessed the Element name | Delete the tag, type @, and select the correct Element |
| Soul ID option unavailable | Free plan | Soul ID needs a paid plan |
| Face drifts between shots | Weak Soul ID photo set | Retrain with 20+ recent, well-lit photos with varied angles and one full-height shot |
| Skills menu missing in Claude | Code execution and file creation disabled | Enable it in Settings, then Capabilities |
| Claude does not use Higgsfield tools | Connector not authorized | Reconnect the Higgsfield connector and ask for your credit balance to test |
| Your recorded line is not used | Audio attachment not picked up, per the presenter | Export the voice as a video on a black screen and reference it as @Video 1 |
| Generation blocked as protected content | Filter flagged possible copyrighted or trademarked material | Remove the protected character, logo or footage and regenerate |
| Generation failed | Platform or model error | Most failed generations return credits automatically; confirm in Usage and retry |

## Caveats: where the video departs from best practice, and what is unverified

- **Sale prices presented as the deal.** The pricing frames show an "11.11 special sale" ending Nov 15, with Plus at $35 and Ultra at $65 per month billed yearly (5:08) and monthly Plus at $47 and Ultra at $79 (5:18), renewing at $59 and $129. Higgsfield's October 2026 pricing explainer lists $19, $59 and from $129. The description's affiliate link advertises "65% OFF". Check current prices before subscribing. The video description discloses that some links are affiliate links.
- **"Almost everything" on any plan.** Seedance 2.5, the model used for most of the video, is listed by Higgsfield as available on Plus and Ultra, not Starter. The presenter does warn that it may not be on your plan (15:08).
- **No AI-content labeling.** The video encourages posting trend clips the same day but does not mention YouTube's or TikTok's labeling rules for realistic AI content.
- **Borrowed franchise imagery.** The Darth Vader-style monkey is a fun demo but raises trademark and copyright questions for commercial use.
- **Photos of other people.** At 28:56 the presenter suggests uploading a photo of a friend or family member, without mentioning permission. Higgsfield's own guidance asks for permission.
- **Voice workaround is anecdotal.** The black-screen video method for your own voice is the presenter's experience; he says he cannot explain why, and it is not confirmed in Higgsfield's documentation.
- **Automation credit costs.** Level 5 does not mention that MCP generations always deduct credits, including on models that are Unlimited on the website.
- **Model names.** Some model names in the audio transcription are uncertain (for example the prop model heard as "GPT Image sunburst" or "GPT 2.6 sunburst"). Model line-ups change often, so follow the names Claude recommends and what your plan shows.
- **Third-party skill.** The free skill is not an official Higgsfield or Anthropic product as far as the video shows; its contents were not reviewed for this guide.
- **Unverified claims.** Statements such as Seedance 2.5 being "the best video model on Higgsfield" and Topaz Starlight Precise giving better upscales are the presenter's opinions.

## Final checklist

- [ ] Higgsfield plan chosen with Seedance 2.5 access if you want to follow the video exactly, and current price checked
- [ ] Claude Desktop installed, a model chosen, and the Higgsfield skill uploaded after review
- [ ] First image generated at batch size 1, reviewed and downloaded
- [ ] Video drafted with Seedance 2.5 Draft at 480p, prompt refined, then upgraded to 1080p
- [ ] Voiceover generated and downloaded if needed
- [ ] Prop, character and location Elements created and named clearly
- [ ] Soul ID trained on 20+ permitted photos, and an outfit character sheet saved as an Element
- [ ] All @ Element tags resolve (none shown in red) before generating
- [ ] Trend remix made in Genjutsu and upscaled to 1080p
- [ ] Cinema Studio project created, scenes generated as two takes each, best takes upgraded, drafts removed
- [ ] Higgsfield MCP connector added to Claude, plan and credit cost reviewed before approving
- [ ] All finals downloaded, edited, and scored with sound effects and music
- [ ] Consent confirmed for every real face and voice used
- [ ] Realistic AI content labeled on YouTube, TikTok or other platforms before posting
- [ ] Finals backed up outside Higgsfield
