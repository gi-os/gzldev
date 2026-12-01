---
layout: post
title: "The one I parked"
date: 2026-09-26 11:05:00 -0400
tags: ["Light Phone", "BrightChat", "iMessage", "open source"]
description: "I tried to run iMessage on the Light Phone with no Mac left on at home. The engine builds and loads. It does not sign in. Here is exactly where it stopped."
---

Most posts here end with a release. This one ends with a status line: **parked, 2026-09-24**.

[BrightChat](https://github.com/gi-os/BrightChat) gives the Light Phone III iMessage, by talking to a BlueBubbles server on a Mac that stays on at home. It works. It also means a Mac that stays on at home. [BrightBubbles](https://github.com/gi-os/BrightBubbles) was the attempt to remove the Mac.

## The plan

OpenBubbles has an open iMessage engine called rustpush. The idea was to run it on the phone and have it serve the same BlueBubbles API a Mac does, on `127.0.0.1`. BrightChat would connect to it the way it connects to a Mac today, and would not need to know the difference.

## Why it is a separate app

rustpush is licensed under the SSPL. BrightChat is MIT. If the engine ran inside BrightChat's process, the two would be one program, and BrightChat would have to become SSPL too. Downloading the engine after install does not change that.

So the engine is its own app, in its own process, with its own license, and BrightChat talks to it over a local socket. For the person holding the phone it would still be one tap: **Install iMessage engine**.

## Where it stopped

The first milestone landed. rustpush, patched, compiles for arm64 Android with `cargo-ndk` and loads as a JNI library in a signed APK. CI builds it on every push.

The second milestone is sign-in, and it needs something I do not have.

To register for iMessage, Apple asks for validation data: a short signed proof that the request comes from real Apple hardware. There are two open ways to get it.

- **The Mac route** reads obfuscated IOKit values that only Intel Macs expose. An Apple silicon Mac does not have them. The code OpenBubbles uses for other Macs is closed source.
- **The iPhone route** needs an iPhone on iOS 14.0 to 17.0 with TrollStore, online at all times.

I own neither an Intel Mac nor a spare iPhone on old firmware. The second option also replaces "a Mac that stays on" with "an iPhone that stays on", which is not much of a trade.

## Why write it up

Because the README for a parked project is worth more than a quiet repo. Anyone who picks this up starts at milestone two with a building engine, a patch script that fails loudly if a patch stops applying, and a list of what the remaining five steps are. If an Intel Mac turns up, I start there too.

Credit to OpenBubbles and the pypush project for the protocol work. Until then, the Mac at home stays on.
