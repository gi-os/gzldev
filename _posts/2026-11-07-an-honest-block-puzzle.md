---
layout: post
title: "An honest block puzzle"
date: 2026-11-07 10:30:00 -0500
tags: ["iOS", "games", "design", "BlockBliss"]
description: "The same 8×8 block game everyone plays, with one change: the piece generator is not allowed to know anything about you."
---

There is a kind of 8×8 block puzzle that half the subway is playing. Three pieces at a time, fill a row or a column to clear it, game over when nothing fits. It is a good game.

It also comes wrapped in things that are not the game. Ads between rounds. "Watch an ad to continue." Messages about how close you were to your best. And a suspicion you cannot shake: is the game dealing me bad pieces on purpose?

[Block Bliss](https://github.com/gi-os/BlockBliss) is my answer to that last question. It plays by the same rules, with the same scoring and the same rising difficulty. The difference is what the generator is allowed to see.

## The generator is blind

The piece generator's inputs are the board, this game's score and round, the last two sets, and the game's seed. That is the whole list.

It never sees your best score, your past games, your play time, or anything else about you. It cannot deal you a rough hand because you are about to beat your record. It does not know you have one.

The seed is shown at game over, so any run can be played again exactly.

## Every deal can be placed

When three pieces are dealt, there is always at least one order and set of positions that fits all three, counting the line clears between them. The engine proves that with a solver before it deals.

You can still lose by placing badly. That is the game. You cannot lose because the deal was impossible.

I did not want to take that on faith, including my own. The repo has a simulator that plays thousands of games with a bot and checks that every single deal was solvable. It runs in CI on every branch. A build that deals one impossible set does not ship.

## What is missing on purpose

- No ads, purchases, accounts, tracking or analytics. The app never goes online.
- No revives, boosters, currencies, lives, timers, daily streaks or notifications.
- No pressure copy. The game-over screen is neutral and never starts another game for you.

Difficulty does rise. Bigger, more awkward pieces show up and the early help fades. But it rises only with this game's progress, which is how a game should get harder.

## Scoring

For the people who care, it is the formula the community measured from the original:

- 1 point per cell placed.
- Clearing lines in one move: 10, 20, 60, 120, 200 or 300 for one to six lines, times your combo plus one.
- 300 more for clearing the whole board.

The combo grows with each clearing move and survives two placements that clear nothing. The third one breaks it.

## Why bother

Because the rules were never the problem. A puzzle is a deal between you and the game: it gives you a fair problem and you try to solve it. Once the game starts adjusting the problem based on who you are, that deal is off, and you can feel it even when you cannot prove it.

This one you can prove. The generator's inputs are in the source, and there are only five of them.
