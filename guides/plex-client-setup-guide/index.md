---
title: "Plex Client Setup Guide: Watch Shared Movies & TV for Free"
source_url: "https://support.plex.tv/articles/203395277-connect-app-to-your-plex-account/"
source_type: other
author: "Generals of Chaos"
channel: "GoC Guide Library"
topics: ["plex", "home-media", "streaming", "self-hosting"]
tags: ["plex", "home-media", "streaming", "media-server", "beginner-friendly", "smart-tv"]
difficulty: beginner
date: 2026-12-01
standards_cited: ["Plex Support: Connect a Player App to Your Plex Account", "Plex Support: Movies & Shows Overview (Online Media Sources)", "Plex Support: Manage Favorite Libraries", "Plex Support: Requirements for Remote Playback of Personal Media"]
duration: "15 min"
pdf: guide.pdf
---

# Plex Client Setup Guide: Watch Shared Movies & TV for Free

**PDF:** [Download this guide (PDF)](guide.pdf)

## Overview

| | |
| --- | --- |
| **Who it's for** | Anyone a friend or family member has shared a Plex server with |
| **What you need** | Your Plex username (or email) and password, a TV, streaming stick, phone, tablet or computer with internet, and about 15 minutes |
| **Goal** | Install the free Plex app, sign in, hide Plex's ads, rentals and live TV, and watch only the servers shared with you |
| **Reading level** | Plain English, short steps, no tech jargon |

In this guide, the servers shared with you are called **Server 1** and **Server 2**. Ask your server host for their real names so you know what to look for.

!!! note "Core idea"

    Plex adds its own ad-supported shows, live TV and paid rentals to every menu. One setting on the Plex website hides all of it on every device, so you only see the libraries your server host shared with you.

## Your 4-step road map

```mermaid
flowchart LR
    A["1. Get the app"] --> B["2. Sign in"] --> C["3. Hide the junk"] --> D["4. Watch!"]
```

## Step 1: Get the Plex app

Put the free Plex app on the screen you want to watch on. Open that device's app store and search **Plex**.

| If you're watching on… | Get Plex from… |
| --- | --- |
| **Smart TV** (Samsung, LG, Vizio, Google TV) | The TV's own app store. Search **Plex**. |
| **Roku, Fire TV, Apple TV** | Roku Store, Fire TV Appstore or App Store. Search **Plex**. |
| **iPhone or iPad** | The **App Store** |
| **Android phone or tablet** | The **Google Play Store** |
| **Computer** | No download. Go to [app.plex.tv](https://app.plex.tv) in your web browser. |

Look for **Plex: Stream Movies & TV** by Plex, Inc. It has a black icon with a yellow arrow.

!!! tip "Good to know"

    The Plex app is **free**. If the store shows a price, you have the wrong app. Skip apps called **Plex Media Server** or **Plexamp**. You don't need those.

## Step 2: Sign in

**On a phone, tablet or computer:** open Plex, tap **Sign In**, and type your username (or email) and password.

### On a TV? Use the code trick

Typing a password with a TV remote is no fun. Use your phone instead:

1. On the TV, open Plex and pick **Sign In**. A **4-letter code** pops up.
2. On your phone, go to [plex.tv/link](https://plex.tv/link) and sign in with your username and password. (Or point your phone camera at the square code on the TV, if you see one.)
3. Type the code from the TV, then tap **Submit**. The TV signs in by itself. If the code expired, pick **Sign In** again for a new one.

!!! danger "Stop! Don't pay for anything"

    If Plex asks you to buy **Plex Pass**, a **Remote Watch Pass**, or to start a **free trial**, tap **Skip**, **No Thanks**, or the **X**. Your server host's Plex Pass covers you, so you shouldn't need to pay. Ask them before you buy anything.

## Step 3: Hide the junk (the most important part)

Plex adds its own free-with-ads shows, live TV and movie rentals to your menus. Hide them so you only see the servers shared with you.

| Before: messy | After: clean |
| --- | --- |
| Home | Home |
| ~~Live TV~~ | **Server 1:** Movies, TV Shows |
| ~~On Demand~~ | **Server 2:** Movies, TV Shows |
| ~~Movies & Shows~~ | |
| ~~Discover~~ | |
| ~~Rentals $~~ | |
| Movies · Server 1 | |
| TV Shows · Server 2 | |

### The 1-minute fix

Do this **once** in a web browser on a computer or phone. It cleans up **all** your devices at the same time.

1. Go to [app.plex.tv](https://app.plex.tv) and sign in.
2. Click the **wrench icon** (Settings) at the top right.
3. On the left side, click **Online Media Sources**.
4. Change **every** item on that page (Movies & Shows, Live TV, Discover Source, and anything else listed) to **Disabled**.

Pick plain **Disabled**. **Not** "Disabled for Managed Users", because that option doesn't hide anything on your own account.

!!! note "Can't find the wrench?"

    Tap your **profile picture** at the top right, then **Account**. **Online Media Sources** is in the list on the left. Or type this address into your browser: `app.plex.tv/desktop/#!/settings/online-media-sources`

!!! tip "Then restart Plex"

    Close the Plex app on your TV or phone and open it again. Still see Live TV or Rentals? Go to the app's **Settings**, then **Advanced**, then **Reset Cache**.

### Put your shared servers up front

Make the shared libraries your **favorites** so they show up first. Your Plex app has one of two layouts.

**New look (tabs at the bottom):**

1. Tap **Libraries** at the bottom. (Tip: press and **hold** it for a shortcut.)
2. Tap the library name at the **top left**, then **All Libraries**.
3. Tap the **heart** next to each library under **Server 1** and **Server 2**.

**Classic look (menu on the left):**

1. Open the menu on the left and go down to **More**.
2. Tap the **heart** (or **pin**) next to each **Server 1** and **Server 2** library. Tap it again to remove anything else.

Favorites copy to all your devices. Set them on your phone and your TV gets them too.

## Step 4: Watch movies & TV

1. **Pick a library:** open **Movies** or **TV Shows** under **Server 1** or **Server 2**.
2. **Pick something** that looks good and press **Play**.
3. **Come back later:** the **Continue Watching** row on the Home screen remembers where you stopped.

### Using Search

Tap the **magnifying glass** and type a name. Before you press Play, check where it comes from:

| Result shows… | What to do |
| --- | --- |
| **Server 1** or **Server 2** (for example, "Library: Movies") | Yes, watch this one |
| **Rent $3.99**, **Buy**, or **Free with Ads** | No, skip this one |

### The player buttons

| Button | What it does |
| --- | --- |
| Back 10 | Jumps back 10 seconds |
| Play / Pause | Starts or stops the video |
| Skip 30 | Jumps ahead 30 seconds |
| CC | Turns subtitles on or off |
| Gear | Settings, including video **Quality** |

!!! tip "Video keeps stopping or looks blurry?"

    Tap **Settings** (the gear) during the show, then **Quality**, and pick a lower number like **720p**. It loads much faster.

## Cheat sheet

| Green light: go! | Red light: stop! |
| --- | --- |
| **Server 1** libraries | Anything with a **$** price |
| **Server 2** libraries | **Rent** or **Buy** |
| Continue Watching | **Free with Ads**, **Live TV** |
| Free, no ads, no catch | **Plex Pass** or **Free Trial** offers |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Video keeps buffering | Lower the **Quality** (gear icon) to 720p, or restart your Wi-Fi router. |
| A shared server is missing | Close and reopen Plex. Make sure you're signed in as **you**. Check your email for a Plex invite and tap **Accept**. The host's computer might also be off, so try later. |
| Forgot your password | Go to [plex.tv](https://plex.tv), tap **Sign In**, then **Forgot password?** Plex emails you a reset link. |

**Stuck? Ask your server host!** No question is too small. Send them a photo of your screen.

## Notes for server hosts

Since 2025–2026, Plex requires a paid plan for streaming from outside the server's home network. If the **server owner has an active Plex Pass**, everyone they share with can stream remotely at no extra cost. Without it, each viewer would need their own Remote Watch Pass.

## Sources

- [Connect a Player App to Your Plex Account](https://support.plex.tv/articles/203395277-connect-app-to-your-plex-account/) (Plex Support)
- [Movies & Shows Overview: Enable/Disable Access (Online Media Sources)](https://support.plex.tv/articles/video-on-demand-overview/) (Plex Support)
- [Manage Favorite Libraries](https://support.plex.tv/articles/manage-favorite-libraries/) (Plex Support)
- [Requirements for Remote Playback of Personal Media](https://support.plex.tv/articles/requirements-for-remote-playback-of-personal-media/) (Plex Support)
