---
layout: post
title: "Can I buy this"
date: 2026-10-03 10:20:00 -0400
tags: ["Light Phone", "BrightLedger", "self-hosting", "security"]
description: "Bank balances on the Light Phone with no backend at all, and the small server I wrote when my own bank was not on the list."
---

Open [BrightLedger](https://github.com/gi-os/BrightLedger) and the first thing on screen is what you spent today. Then this month, then what is in the accounts, then everything that has happened. That order is the design. "Can I buy this" is a more common question than "what did I buy", and on this panel the answer to the common one should not need scrolling.

Under the number is a line that says how old it is. That line is never hidden. A finance app that shows a confident number without its age has told a small lie, and this phone is offline a lot.

## There is no server

Before you connect a bank to anything, this is the part to understand. BrightLedger has no backend. No account to create, no API key in the APK, no service in the middle holding a token for you.

That works because of [SimpleFIN](https://www.simplefin.org/protocol.html), a protocol built around one credential that the user gets and hands to an app:

1. On a computer, connect your bank at the SimpleFIN Bridge. You get a setup token.
2. Turn it into a QR code and scan it with the phone.
3. The app trades the token once for a permanent Access URL, encrypts it, and throws the token away.

From then on every sync is one authenticated `GET /accounts` from the phone to that server. It is read-only.

Disconnecting in Settings erases the credential from the phone. It cannot revoke a grant that lives on someone else's server, and the confirm dialog says so. A user who believes otherwise leaves a live credential behind.

## A trap worth naming

The Access URL carries HTTP Basic auth inside the URL itself. OkHttp parses that userinfo and then does not send it. Build a request from the raw URL and it authenticates with nothing and comes back 403.

So the app tears the credentials out of the string on arrival and keeps them only as an `Authorization` header. I did that for safety, so the secret never shows up in a log line. It turned out to also be the only thing that works.

At rest the URL is encrypted under a vault key, which is wrapped by a non-exportable AndroidKeyStore key. An optional PIN wraps it a second time. Both layers matter: four digits alone are 10,000 guesses, and the KeyStore layer is what stops those guesses from being made off the device.

## My bank was not on the list

The hosted Bridge covers US and Canadian institutions. Search it for Revolut and it returns nothing.

SimpleFIN is a protocol, not a company, so the fix was another server. [simplefin-plaid](https://github.com/gi-os/simplefin-plaid) speaks SimpleFIN v2 on the front and Plaid on the back, in Docker on BasilNet. Anything Plaid can reach becomes an ordinary SimpleFIN account. The phone needed no new networking code. It already speaks the protocol and does not care who answers.

Plaid Link is a browser flow, and this phone has no browser. So enrollment is a CLI command that prints a URL. You open it on a laptop, finish there, and the server picks up the result.

## The bug that would not have crashed

One thing in the app did have to change. SimpleFIN only promises an account id is unique within one server. With two servers, two accounts can both be numbered `1`, and they become one row.

The symptom is not a crash. It is a balance that flickers between two banks on every sync. Accounts now key on the connection and the remote id together.

Servers also sync one at a time and each keeps its own history window. If they shared one "last success" time, a healthy server would advance it and a sick one would skip everything that happened while it was down.
