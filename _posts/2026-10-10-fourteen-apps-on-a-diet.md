---
layout: post
title: "Fourteen apps on a diet"
date: 2026-10-10 16:40:00 -0400
tags: ["Light Phone", "LightOS", "Light SDK", "Kotlin"]
description: "Light shipped an official SDK. I rebuilt fourteen of my sideloaded apps as Lite tools that fit inside it, and wrote down every feature that did not survive and why."
---

Everything I have shipped for the Light Phone so far is a sideloaded APK. It lives in the Android layer underneath LightOS, and you need a cable or [BrightMarket](https://brightmarket.gzl.dev) to get it.

Light now has an official SDK and a Tool Library. A tool built only with the SDK can sit in the real toolbox next to Light's own. So this week I rebuilt fourteen apps as **Lite** tools: Chat, Fantasy, Home, Ledger, Library, Mailbox, Noise, Notebook, NYC Subway, Recorder, Remote, Solitaire, Sports and Tip.

Each one is a separate repo with the same warning at the top: this is the Lite version, it does less, here is the full one.

## What the SDK takes away

The SDK limits which Android APIs a tool may use, and the limits are the interesting part. A tool cannot call `getSystemService`. That one rule removes more than you would guess:

- **Notifications.** `NotificationManager` comes from `getSystemService`. So BrightSports Lite has no score alerts, no live ticker, and no spoiler delay.
- **Sensors.** `SensorManager` comes from the same place. Shake to report is gone from every Lite tool.
- **Other apps.** Tools cannot send broadcasts or start intents, so nothing talks to BrightControl, and Recorder Lite cannot hand a clip to BrightChat.
- **Services and widgets.** No foreground service, no home screen widget.

I put a table in every README: what was dropped, and the exact reason. If a feature is missing, you should be able to find out whether I cut it or the platform did.

## The recorder took the worst of it

BrightRecorder runs its own audio loop over uncompressed WAV. That is how it plays tape backwards and pitch-shifts while you wind.

A tool records through `LightAudioRecorder`, which writes AAC, and plays through `LightAudioPlayer`, which can seek but cannot play in reverse. So winding in Recorder Lite is a run of short seeks with a fragment of real audio between them. Each notch of the wheel is 0.3 seconds of tape. It still sounds like winding. It is not the same trick.

Place names went too. The full app turns coordinates into "Trastevere, Rome" with a geocoder. A tool cannot reach Android's, and I did not want to ask for network access just for that. A clip is filed under its coordinates rounded to two decimals, or "Somewhere" with no fix. Rename it to give it a real name.

## What survived intact

The parts I cared about most ported nearly line for line, with their tests. Sports Lite uses the same four keyless score sources and the same parsers as the full app. The full app reads JSON through Android's `org.json`; the Lite one has a small stand-in with the same behavior on kotlinx.serialization, so the parsers run unchanged.

The wheel still works. Its key events reach the focused tool directly, and under LightOS there is no other app to fight over them.

Solitaire lost nothing, because it was built on the SDK from the start. Spades and clubs are drawn filled, hearts and diamonds as outlines, so the alternating-color rule reads on a black and white panel with no legend. When a deal is dead it says so, and it only says "this deal can't be won" when it has actually proved it.

## Was the diet worth it

The Lite tools are smaller and quieter, and a few are plainly worse than their originals. They are also the versions that a person who has never heard of adb can use.

Both will keep shipping. The full apps are where I get to try things. The Lite ones are where I find out which of those things were the point.
