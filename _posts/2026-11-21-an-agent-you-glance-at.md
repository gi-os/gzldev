---
layout: post
title: "An agent you glance at"
date: 2026-11-21 10:45:00 -0500
tags: ["Light Phone", "AI", "BrightHermes", "homelab", "design"]
description: "BrightHermes puts an AI agent on the Light Phone: a deck of tiles on top, a conversation below, and strict rules about what reaches the screen."
---

An AI agent on a phone built to do less sounds like a contradiction. I think it is the right phone for one, as long as the agent follows the house rules: tool, not toy. Glance, don't glow.

[BrightHermes](https://github.com/gi-os/BrightHermes) is that. The agent is June, a Hermes Agent running on BasilNet. The phone shows two things: an Info Deck on top, and June below.

## The deck

A tile is a label, a value, a sub-line and an action. That is the whole shape. Anything that needs more is a screen, and the tile's action opens it.

```
 63°          7:30p        3·1
 rain 7pm     Dinner       June
```

Weather, the next calendar event, one Home Assistant entity, and a digest. The digest is the tile no other app can draw. A scheduled job on June's side posts to it: "3 done", "1 waiting on you". I look at the phone and know whether anything needs me without opening a conversation.

A wheel click cycles the deck between a strip, a grid and a single line.

## What reaches the phone

An agent that runs tools talks to itself a lot. On a desktop that scrolls past. On a 3.9-inch black and white panel it is noise.

So a turn reaches the phone as three parts and nothing else: what June says before the first tool, the tool markers, and the final answer. Whatever she says to herself between tools is dropped on the wire. The answer arrives in one piece.

While she works, the screen shows what she is doing by name, like `● homeassistant`. Never a spinner. A spinner tells you to keep watching. A tool name tells you what is happening so you can stop.

## One gateway, thin on purpose

The phone talks to exactly one URL. Behind it is [brighthermes-gw](https://github.com/gi-os/brighthermes-gw), a small FastAPI service that owns the deck, relays chat over a WebSocket, and keeps a journal the other Bright apps can write to.

The agent, the memory and the scheduling belong to Hermes. The gateway holds only what Hermes does not have: a glanceable surface and a phone-shaped protocol for it.

## Network only in front

Opening the app opens the socket and refreshes the deck. Leaving closes everything. Nothing polls while the panel is dark.

There is one exception. If a reply is still on its way when you leave, a quiet foreground service keeps the process up for that one turn, posts the answer as a silent notification when it lands, and closes the socket. Ten minutes at most.

## She can draw

Three tiles are blank until June fills them. Whatever HTML she posts to the gateway shows up on the phone, live, with a small `fetch` helper that carries the auth headers. So a widget can read a tile or call June back. It is a little app, not a picture. A blank widget is not drawn, so the three cost nothing until she uses one.

A reply can hold the same thing. A fenced block marked `html` renders as a live card in the conversation.

## One card on the lock screen

June can put one card on the lock screen, with a title, a line of text and a time limit. BrightControl draws it where the music player goes, until it is cleared or the clock runs out.

One slot, on purpose. This is for the very important thing. It is not a notification shade, and the day it becomes one I will take it out.

## A quirk, for anyone building on Hermes

Creating a session without a model stores the literal string `hermes-agent`, and the session chat path then hands that to the provider and gets a 404. So the first turn from a new phone goes through the chat completions endpoint with a session header, which writes the real default model. Every turn after that uses the session stream and gets the structured tool events.

Now it is one comment in one file.
