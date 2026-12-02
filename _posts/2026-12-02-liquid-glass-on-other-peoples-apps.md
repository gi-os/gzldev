---
layout: post
title: "Liquid Glass on other people's apps"
date: 2026-12-02 11:30:00 -0500
tags: ["iOS", "iPhone Duo", "Liquid Glass", "tweaks", "design"]
description: "Three personal tweaks, for Twitter, TikTok and YouTube on a folding iPhone. One got more glass, one got none, and all three taught me to measure before I move anything."
---

I have an iPhone Duo now, and most of the apps I open on it were laid out for a phone that does not fold. The status bar runs down a strip at the side, and the inner display is far wider than any phone layout expects. Big apps handle this somewhere between "fine" and "letterboxed".

So I started editing them. Three so far, all personal sideload tweaks, all named the same way: [LiquidBird](https://github.com/gi-os/LiquidBird) for Twitter, [LiquidTok](https://github.com/gi-os/LiquidTok) for TikTok, and as of this week [LiquidTube](https://github.com/gi-os/LiquidTube) for YouTube.

Each is a small library injected into the real app. LiquidBird sits on top of NeoFreeBird, which already does a lot of the cleanup; the other two start from the App Store build. Nothing is rebuilt from scratch, so the feed, sign-in and everything else stay as they are. The tweak only moves things and takes things out.

## LiquidBird: turn on what was already there

The first surprise was that I did not have to build the glass. X ships its own Liquid Glass redesign, a floating glass pill for the tab bar and glass on the nav bars, behind feature switches. The tweak's first real commit just turns that on by default. I only hook glass in myself where the redesign leaves gaps.

The Duo layout is the part I did build. The strip the status bar runs down becomes a glass sidebar: the logo, then a rail of the tabs, then compose. It borrows the idea from Twitter for iPad, by way of [my fork](https://github.com/gi-os/twitter) of Sam Henri Gold's native Twitter client, which I had been fitting to the Duo a few days before. The rail does not replace X's tab bar. It mirrors it and presses the real buttons, so X still thinks its own bar did the work.

The sidebar is glass over the feed. It only turns solid black while a column panel is open.

And Grok is gone. The tab, the button on every post, the menu items.

## The bug that took a week of commits

Fold the phone, split the screen, or switch apps, and the timeline jumped. I called them the teleports.

The cause was simple once I could see it. When a list changes width, UIKit keeps you the same *fraction* of the way down. But posts reflow at a new width, so the same fraction is a different post. The fix keeps the post you were on.

Getting there took a tool. The tweak has a "layout copy": a gesture that puts the whole view hierarchy, with real frames, on the pasteboard. Over that week it grew to log every jump the timeline made and who asked for it. Guessing from screenshots got me nowhere. Reading the frames got me the answer.

Laptop mode had a similar lesson. With the Duo half open on its side, a full-screen video moves to the top half, above the fold. My first version set a transform on the player. X also sets the player's frame on every resize, through that same transform, so the two compounded until the bounds were not a number and the app crashed on fold. Moving the video with the layer's sublayer transform leaves X's own math alone.

## LiquidTok: take the glass out

Same plan for TikTok: a glass rail in the strip. It lasted two days.

TikTok owns the right edge for its column of buttons. The rail moved to the left, then to the status strip, then out. One commit from October 31 is titled, in part, "remove the glass sidebar". Another is a revert of the commit before it. That day has more than twenty commits and most of them are me being wrong.

What worked was the boring answer. TikTok already has a tablet layout, with a side panel beside the feed. Raising the SDK version the app says it was linked against lets it fill the inner display edge to edge, and unfolded on its side it now uses that tablet layout. Its own plain tab bar stays in every pose. No glass, no custom rail.

So the app named Liquid has none.

The rest of LiquidTok is removal: ads, sponsored posts, product posts, anything TikTok itself labels AI-generated, the Shop tab, and third-party trackers.

One thing worth passing on. My first filter rejected unwanted posts while the page was being parsed. TikTok parses a whole page at once, and one rejected post fails the page. The feed just stopped refreshing. Filtering the list after the parse fixed it.

## LiquidTube: start from frames

YouTube is two days old and I am doing it in the order the other two taught me. Shorts came out first: the tab, the shelves in feeds, and starting up in the Shorts player. Then the layout, working from measured frames instead of what looks right.

The layout list comes from two videos by Zach ([@ZachColem](https://x.com/ZachColem)) on fixing YouTube for the Duo. So far the strip has a glass rail with Home, Subscriptions and You, a search button under it, and a toolbar. The watch page is a first pass. Today's commit is a launch crash fix and a safe mode, which tells you where it stands.

## What I check before I inject anything

Two of these start from a decrypted copy of the App Store app, downloaded from a stranger's release page. That deserves suspicion.

So before anything is injected, a script checks the copy is still Apple's: every binary carries its App Store signature chained to Apple's root, every sealed resource is unchanged, and nothing was added. It cannot check the decrypted code itself, because Apple hashed it while it was encrypted. I would rather know the limit of a check than pretend it has none.

## Why edit instead of rebuild

A client built from scratch starts with nothing and has to earn every feature. Editing the real app is the opposite trade. Everything works on day one, and every update from the company can break me. The helpers in these tweaks check that a method still exists before calling it, so a renamed method turns a feature off instead of crashing the app.

These are for my phone. The repos are public because the notes in them are the useful part: how each app lays itself out on a folding screen, and every wrong turn I took finding out.
