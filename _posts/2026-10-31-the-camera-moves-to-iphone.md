---
layout: post
title: "The camera moves to iPhone"
date: 2026-10-31 10:00:00 -0400
tags: ["iOS", "XA", "Roll", "photography", "design"]
description: "XA is Roll on an iPhone: five cameras in one app, a film mode that scans the negative at 48 MP, and a tape recorder that came along for the ride."
---

Roll was designed around what the Light Phone's camera cannot do. One sensor, a black and white screen, a wheel. The filters and the purikura mode were ways to have fun inside those walls.

[XA](https://github.com/gi-os/XA) is the same idea on an iPhone, where the walls are a lot further out. It is free, with every feature. No subscription, no ads, no account, nothing collected.

## Five cameras

- **DIGI** is a 2003 point-and-shoot. Pick 1 to 12 megapixels and get cheap processing on purpose: clipped highlights, a sharpening halo, color noise, a JPEG squeezed hard.
- **FILM** loads a roll. Eleven stocks, eight color and three black and white, seen through a rangefinder-style finder. 110, half frame, 35mm or 120.
- **PRO** is the iPhone at its best. The biggest photo the sensor makes, saved as the camera made it, with a histogram and manual controls.
- **VIDEO** has twelve tapes, including Super 8, VHS, CCTV, Slit-scan and Datamosh.
- **BOOTH** is the photo-sticker booth: four shots with a countdown, big eyes, backdrops and a sticker sheet.

In August I wrote that my datamoshing experiments on the Light Phone mostly produce mud. With more phone to work with, Datamosh is now a tape.

## The drum scan

The part of FILM I like most is what happens after the shutter. The color stocks are baked with [spektrafilm](https://github.com/andreavolpato/spektrafilm), and the default develop is a drum scan: the negative is scanned at about 5600 dpi, up to 48 MP. On a 48 MP iPhone that is the whole sensor.

The point of the resolution is the grain. Zoom in and it resolves into dye clouds, not a noise layer pasted on top.

## Date backs, taken seriously

Roll had date backs. XA has eight. Quartz is seven mitred segments. Dots is a 5×7 grid of round lamps. Camcorder is a condensed face with a keyline. They sit in the corner or follow the shape of the frame, and the instant film sims write the date by hand on the print.

Nobody needs eight. I drew them anyway.

## The button

XA ships a Lock Screen camera and a Control Center control, and on an iPhone with Camera Control it can be the camera that button opens. Slide the button and DIGI moves through its looks, FILM through stocks, VIDEO through tapes. It is the closest thing an iPhone has to the Light Phone's wheel, so it got the same job.

## The recorder came too

BrightRecorder has an iPhone port as well: [m-cas](https://github.com/gi-os/m-cas). Same tape recorder, drawn in a dithered 16-color palette. Tap the cassette to play, hold it to record, drag it to wind and hear it as you go.

The storage rule from the original carried over unchanged. A tape is a folder, a clip is a WAV named for when and where:

`tapes/2026-08-17 143205 Trip to Rome/2026-08-17 143912 Trastevere, Rome.wav`

The app is still optional. That is still the point.

## Shipping on iOS

Every iOS app I have goes out the same way. A branch builds and tests unsigned. A push to `main` signs and uploads to TestFlight. Signing certificates sit encrypted in one private repo that all the apps share.

XA is licensed GPLv3 with an extra permission for the App Store, because the App Store's terms and the GPL do not get along without one.
