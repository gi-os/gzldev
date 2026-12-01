---
layout: post
title: "Double-tap for the eraser"
date: 2026-10-17 09:50:00 -0400
tags: ["Supernote", "Android", "e-ink", "hardware"]
description: "A plugin and an accessibility service that give the Supernote Nomad the gestures I kept reaching for: double-tap to erase, two fingers to undo, scribble to delete."
---

A side trip from the phone. I take notes on a Supernote Nomad, and my hand kept making gestures the tablet did not understand. So I taught it.

[supernote-gestures](https://github.com/gi-os/supernote-gestures) adds five:

| Gesture | Does |
|---|---|
| Finger double-tap on the page | Pen to eraser and back, to the pen you were using |
| Two-finger tap | Undo |
| Two-finger hold | Keeps undoing, faster and faster, until you lift |
| Three-finger tap or hold | Redo |
| Pen scribble over handwriting | Erases it |

## Two halves

The Nomad has a plugin system, and a plugin can listen for touches. A plugin cannot press the toolbar. So there are two pieces.

The plugin detects the gesture. A small Android app with an accessibility service does the pressing: it finds the note app's real pen, eraser and undo buttons and taps them. The plugin tells the service what to do with a broadcast.

The service finds buttons by their content description, not by where they are on screen. Move the toolbar or reorder your pens and it still works.

## Which tool is selected?

The accessibility tree does not say which pen is active. The service takes a screenshot and looks. The selected button has a solid black line along its top edge, so it checks whether the top 12 pixels are at least 90% dark.

Android allows about one screenshot a second. A second toggle inside that window skips the look and trusts the last known state.

## Scribble is the hard one

Any stroke could be a scribble or a word. The rules I ended up with:

- A scribble has at least four back-and-forths, each at least 35% of its width. Cursive loops and signatures do not qualify.
- Scribble on blank paper stays as ink.
- A stroke is erased when it is at least 40% covered and its center lies under the scribble. Small marks that belong to those words, like i-dots and accents, go with them.
- A stroke that surrounds the whole scribble is kept. That is a box being shaded in, not a word being crossed out.

By default the erase goes through the note app's own lasso, so one Undo brings the words back. If the lasso would also grab something else, nothing is erased.

## Quirks I now know by heart

- JavaScript timers do not run while a plugin has no UI on screen. The repeating undo timer had to move into native code.
- Listener ids are `Date.now()`. Two registrations in the same millisecond collide, so the plugin waits between them.
- Pen strokes arrive in digitizer units, not pixels, and have to be converted.
- A two-finger double tap already means full screen. So a two-finger single tap waits about 0.45 seconds to make sure a second tap is not coming.

There is a palm guard too. Three fingers must land within 0.4 seconds, at least 40 pixels apart, with no pen contact in the last 0.6 seconds. A hovering pen does not count.

## And the other direction

While I was in there I started [SupernoteIOS](https://github.com/gi-os/SupernoteIOS), a client for iPhone and iPad that syncs as if it were a Supernote device. It logs in with its own equipment number, so the server sees the Nomad, the iPhone and the iPad as three tablets on one account.

Viewing renders pixel-identical to the reference library. Editing with an Apple Pencil is in beta. The writer only appends: the original bytes of a note stay where they are, the result is parsed again before it touches disk, and the version from before the edit goes to a backup folder. I would not trust a tool that edits my notes any other way.
