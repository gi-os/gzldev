---
layout: post
title: "Five minutes of feed"
date: 2026-09-12 10:15:00 -0400
tags: ["homelab", "self-hosting", "DNS", "feed-guard"]
description: "A time budget for X, Instagram, TikTok and Reddit, enforced by the DNS server in my closet. Five minutes on, five minutes of 0.0.0.0, per device and per site."
---

The Light Phone solves the feed problem on the phone by not having a feed. It does nothing for the laptop, the iPad, or the other phone in the drawer. So I moved the fix down a layer, to the one machine every device at home already asks for directions: the DNS server.

[feed-guard](https://github.com/gi-os/feed-guard) is a small container that sits next to AdGuard Home on BasilNet. Each device gets five active minutes of X, Instagram, TikTok or Reddit. Then that site resolves to `0.0.0.0` on that device for five minutes. Every device and every site has its own budget.

## How it counts

There is no agent on the devices. The guard polls AdGuard's query log every 15 seconds. A DNS query for one of a site's domains marks that device and site active for the current wall-clock minute. Five active minutes and the guard writes `||domain^$client=<device>` rules into AdGuard's user rules, then removes them when the cooldown ends.

A device is its DoH ClientID when it has one, otherwise its LAN IP. The guard only owns the rules between its own two marker comments. Whatever else is in that box stays as it was.

## Earning it back

The first version had a hard reset: stay away long enough and the budget refilled all at once. Version 1.4 regenerates instead. One minute of budget comes back for every two minutes off the site. Walk away for ten minutes and you have the full five again; check back after two and you have one.

## The open tab problem

A DNS block cannot end a connection that is already open. A feed left scrolling in a tab keeps its HTTP/2 sockets and never asks DNS again, so the block is never felt.

The fix is a second piece. The guard serves `GET /status` on port 8060 and answers for the caller's own IP: what is blocked, seconds left, minutes used. A small Manifest V3 extension polls it. While a site is resting, every tab on that site freezes under a full-screen countdown. No scrolling, no keys, videos paused. When the timer ends the overlay lifts and the feed is exactly where it was.

The first companion closed the tab. The second redirected to a block page. Freezing in place is the one that stuck, because it takes nothing away. You lose five minutes, not your place.

## Where it stops

- Without the companion, the block only bites on the next lookup.
- Only devices that use this DNS are covered. iCloud Private Relay, browser DoH or a VPN walk around it, unless the device points at AdGuard's own DoH endpoint.
- AdGuard's query log needs `anonymize_client_ip` off, or every device looks like the same device.
- Set AdGuard's minimum cache TTL to 0 and the maximum to 60, or clients sit on stale answers past the block.

None of this stops a determined me. It was never meant to. It adds one honest pause at minute five, and most of the time the pause is enough.
