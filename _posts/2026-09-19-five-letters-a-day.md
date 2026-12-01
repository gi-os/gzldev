---
layout: post
title: "Five letters a day"
date: 2026-09-19 09:30:00 -0400
tags: ["Light Phone", "BrightMailbox", "design", "AI"]
description: "An email client that sorts mail into two piles, rations the good one, and uses a 200 KB model where everyone expected an LLM."
---

[BrightMailbox](https://github.com/gi-os/BrightMailbox) is an email client for the Light Phone III that sorts your mail into two piles and then gets out of the way.

**Letters** are messages a human wrote to a human. They get the whole screen, one at a time, set like a page of a book. **Notices** are everything a machine sent: receipts, shipping updates, 2FA codes, newsletters, password resets. They collapse to one line each and never make a sound.

Then you set a ration. Five Letters a day, or unlimited. At five, when you have read them, the app says so and there is nothing left to scroll.

## Headers decide the pile

The sorting has two tiers, and the first one has no model in it at all.

A machine that sends mail in bulk is required by convention to say so, and it does: `List-Unsubscribe`, `Precedence: bulk`, `Auto-Submitted`, a `no-reply@` sender. Reading those takes microseconds and works offline.

Above all of them sits one rule: have you ever replied to this address. Someone you have written back to is a person, whatever headers their mail carries. The app reads that once from your Sent folder at setup.

The rules are narrow on purpose in one direction. `hello@`, `team@` and `info@` are not treated as robots, because at a small company that is exactly where a real person writes from. A false Notice costs you a missed client reply. A false Letter costs one line on a screen.

## A small model ranks the rest

Tier two is logistic regression over hashed n-grams. About 200 KB of weights, trained on the phone from your own mailbox in roughly a second, updated the moment you correct it. Its job is to pick which five Letters are worth today's ration.

It may move a message between piles only when the headers had nothing to say and it is very confident. Never against an explicit marker. A `List-Unsubscribe` header is a fact. A model output is an opinion, and an opinion does not get to bury your mail.

I did consider an LLM, and measured it. A Gemma-class model needs two to five seconds of prefill per message on this phone's Snapdragon 4 Gen 2. A first sync of 200 messages would spend ten minutes pegging the CPU against an 1800 mAh battery, add about 200 MB to the install, and still be worse at this particular question than three headers are.

There is a middle size I have not ruled out. A small transformer encoder could answer what neither tier can reach: is this phishing, is there a deadline, is this the fourth reminder about something already handled. That only works if one forward pass is cheap enough to run on every message during a background sync. So I wrote [so1-bench](https://github.com/gi-os/so1-bench), an app with one button that times three encoders on the phone itself. Measure first, then decide.

## You can ask it why

Every message can tell you why it landed where it did, in plain words: "has an unsubscribe link", "you've replied to this address 34 times". Never a percentage. Moving a sender between piles is one action, it is reversible, and every override is listed in Settings.

## The sign-in surprise

Gmail takes a sixteen-character app password, scanned in as a QR code. Outlook takes one tap.

That is backwards from what I expected. Every Google scope that can read mail is restricted: capped at 100 users until the app passes a security audit that costs four figures a year. Version 1 dodged the cap by making each user register their own Cloud project. Eleven steps, ten minutes, and the step people missed produced a sign-in that worked and then returned 403 on every request.

An app password has no cap, no console and no audit. The older mechanism is the one that scales.

Moving to IMAP also made the app faster. Gmail's REST API has no batch metadata read, so version 1 made four hundred round trips on a first sync. One IMAP FETCH pulls four hundred headers in a couple.

Letters notify. Notices never do. That one rule is most of the reason to install it.
