---
layout: post
title: "A quiet AI that lives at home"
date: 2026-11-30 12:00:00 -0500
tags: ["AI", "June", "homelab", "self-hosting", "iOS"]
description: "June started as a virtual secretary I wrote years ago. The new one runs on my own machines, keeps a wiki of my life, and only leaves the house when I say so."
---

The oldest project on my GitHub is called June. It was a virtual secretary, and it was about as smart as that phrase suggests.

The name stuck around. For the last few months June has been the agent behind [BrightHermes](/blog/an-agent-you-glance-at/) on the Light Phone. This week I published the start of the version I actually wanted the first time: [june](https://github.com/gi-os/june), a personal AI that runs on my own machines.

## What it does

- Keeps a wiki of my life.
- Fills in a day page, in the style of a Hobonichi planner.
- Sends a short morning brief.
- Learns habits overnight.
- Hands work to other agents from one desk: local models, Claude Code, Codex.

I talk to it in an iPhone app, by text or by voice.

## Nothing leaves home by default

This is the rule the rest hangs on. Nothing leaves home unless I pick a cloud agent for a task.

A wiki of your life is the most useful thing an assistant can have and the last thing you want on someone else's server. So the models run on a box in the apartment, and sending something out is a choice I make per task. It is not a setting I agreed to once and forgot.

## Four machines, four roles

The docs describe roles, not hostnames.

- **GPU box.** Runs the models. An AMD Ryzen AI Max laptop with 128 GB of memory, 96 GB of it given to the GPU.
- **Home server.** Always on. Runs the API, the wiki and the scheduled jobs.
- **Mac.** Reads the Apple data an iPhone app cannot: Messages, Notes, Mail.
- **iPhone.** The app, plus Calendar, Contacts, Photos, Health and Location, each with permission.

Everything talks over Tailscale. Real hostnames, addresses and keys live in one local config file that is never committed.

## Why a wiki

Chat history is a bad memory. It is long, it is in the order things were said, and nobody can read it, including the model.

A wiki is the opposite. It has pages, the pages have names, and I can open one and see what June thinks is true about my dentist or my lease. If it is wrong, I fix the page. It is the same rule I gave the mail sorter in September: automation you cannot see or undo is not worth shipping.

## Quiet

The word in the tagline that matters most is "quiet". One morning brief. A day page that fills itself in. No streaks, no nudges, no badge counts.

The app's backgrounds are Monet paintings in the public domain: water lilies, a sunrise, the footbridge at Giverny. Something should be nice to look at while the answer is on its way.

## Where it stands

Early. The repo has a plan with phases, an API contract between the app and the server, and design notes. The pieces exist and talk to each other. A lot of the list above is still more plan than habit.

I am writing it down now because of where this blog has been since summer. The Light Phone apps were about a phone that does less. June is the same instinct pointed at AI: it runs at home, it keeps its notes where I can read them, and most of the time it says nothing at all.
