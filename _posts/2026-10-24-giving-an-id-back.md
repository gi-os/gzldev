---
layout: post
title: "Giving an id back"
date: 2026-10-24 12:10:00 -0400
tags: ["Light Phone", "open source", "BrightKeyboard", "Android"]
description: "My keyboard fork kept the original author's applicationId, which stopped him from shipping his own keyboard to any phone that had mine. How I handed it back without stranding anyone."
---

In August I wrote [a post about forking politely](/blog/a-good-fork-says-thank-you/). This is the sequel where I find out I broke one of my own rules.

BrightKeyboard is a fork of [adam-weber/light-keyboard](https://github.com/adam-weber/light-keyboard). When I forked it, I kept its applicationId, `app.lightphonekeyboard`. That felt like nothing at the time. It is one line in a Gradle file.

## Why one line matters

On Android the applicationId is the app's identity. Two apps with the same id cannot be installed side by side, and an update only installs if it is signed with the same key as what is already there.

So every phone running my fork had a keyboard with Adam's id and my signature. If he shipped his own keyboard, those phones would refuse it. My fork was blocking the original author from his own users. A credit line in a README does not make up for that.

## The move

BrightKeyboard 4.0 lives at `com.gios.brightkeyboard`. The old id goes back to Adam.

The hard part is the people in between. Changing the id makes a new app, as far as Android is concerned. Their settings, their saved words and the touch model the keyboard had learned from their typing all belong to the old one. And the new app cannot be delivered as an update to the old one, for the same reason Adam's could not.

So the old id got one last build, [BrightKeyboard 3.x](https://github.com/gi-os/BrightKeyboard-3x). Nothing new ships in it. Its whole job is two things:

1. A line above the keys saying the keyboard has moved.
2. A provider that hands your settings, saved words and touch model to the new keyboard the first time you open it.

The two install side by side, which is the only reason the handoff works. Install the new one, open it once, remove the old one.

## The catalog bit me

That last build lives in its own repository, and not because I wanted another repo.

BrightMarket's catalog is keyed on applicationId, and two listings cannot share one repo. The moment 4.0 released, the entry pointing at the main repo rewrote itself to the new id. The old listing disappeared, and it was the only channel that could reach those phones with the message that the keyboard had moved.

A frozen copy at v3.11 in a separate repo brought the listing back. It goes away once the installs have moved.

## The rule I added

When you fork an app, change the applicationId on day one. Before the first release, before anyone installs it. It costs nothing then. Later it costs a migration build, a second repository, and an apology.
