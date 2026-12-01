---
layout: post
title: "Scores that wait for your stream"
date: 2026-11-14 11:20:00 -0500
tags: ["iOS", "BrightSports", "homelab", "sports"]
description: "Streaming TV runs 30 to 45 seconds behind the stadium. Your phone does not. An iPhone score app that holds every alert until you have seen the play."
---

You are watching the game on a streaming service. The phone on the couch buzzes: touchdown. On the TV they are still lining up for the snap.

Streams run behind. YouTube TV is about 30 seconds late, Peacock about 45. Every score app on the phone is on time, which means every score app is a spoiler.

Delay of Game ([gi-os/TapeDelay](https://github.com/gi-os/TapeDelay)) is the iPhone side of [BrightSports](https://github.com/gi-os/BrightSports), built around that one problem. You follow teams and say how far behind live you are watching. Every alert, every Live Activity update and every score on screen arrives that much later. They land when you see the play, not before.

## Where the waiting happens

BrightSports on the Light Phone already had a spoiler delay. That app can poll in the background and hold an alert itself.

An iPhone app cannot. iOS will not let it sit in the background holding things for 45 seconds. So the holding moved to the server.

BasilNet already runs a relay for BrightSports that listens to ESPN's live feed for every game and pushes to the Light Phones. Delay of Game adds one more branch to it:

```
ESPN FastCast ──> relay (BasilNet) ──┬─> ntfy topics ──> Light Phones (unchanged)
                                     └─> diff → hold per device → APNs
                                           alerts · Live Activity start/update/end
```

The relay works out what changed, holds it for each device's own delay, then sends it through Apple's push service. Two people watching the same game on different services get the same alert at different times.

## The rule I care about most

Open the app during a live game and it shows the relay's copy from your delay ago, marked HELD.

If the relay has no copy, the score is hidden. Not shown live with a warning. Hidden. An app whose whole promise is "no spoilers" does not get to break it because a server was slow.

## Alerts

Game start, every score, the end of each period, the final, and delays and restarts. Basketball only gets period ends and the final, unless you turn on "Every basket". The rules are the same ones BrightSports uses, so both phones agree on what counts as news.

Live Activities start by push when a followed game begins, and their updates are held by the same delay.

## A build that never expires

One piece of plumbing I am pleased with. TestFlight builds expire after 90 days. A finished app that needs no changes would quietly die every three months.

So on the 1st of every month, CI rebuilds `main` as it is and uploads it. And because GitHub turns off scheduled workflows in repos that go 60 days without a commit, the workflow turns its own schedule back on each time it runs.

It is a small loop that keeps an app alive with nobody touching it. For an app about waiting, that seemed right.
