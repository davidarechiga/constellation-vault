---
type: effort
status: simmering
created: 2026-12-17
related:
  - "[[Priorities]]"
  - "[[24-7 Live TV]]"
---

# NFC Talking Cards

A homemade version of the KOKODI Dinosaur Talking Pen (Amazon, about $59, ages 2-8), but built on NFC tags placed around the house. Tap a tag and it says something in Dave's or Camille's voice: "This is the fridge," "River's water bowl," a letter sound, a song.

## Why build instead of buy

- Our own voices, our own words, our own house. The store version only does its fixed phonics cards.
- Tags go on real things (door, fridge, River's bowl, bookshelf), not just flashcards.
- Same family-first spirit as [[24-7 Live TV]]: control what Cyrus hears and sees.

## Two ways to build it

**Path A: phone prototype (an evening, about $10-15).**
Buy NTAG213 or NTAG215 stickers. In the iPhone Shortcuts app, make a personal automation triggered by "NFC" that plays a recorded voice clip. One tag, one shortcut. No soldering. Good for finding out whether the idea is fun before spending more.

**Path B: dedicated dino device (a weekend or two, about $30-50).**
An ESP32 or Raspberry Pi Pico with an NFC reader module (PN532 or RC522), a small speaker amp, and an SD card or flash of MP3s. The device reads a tag's ID and plays the matching file. Put it in a plush or a printed shell so a toddler can tap it on things.

## Safety

Cyrus is 10 months old (as of Dec 2026). Loose tags and coin cells are choking hazards. Keep tags stuck down or out of reach, and keep the device's battery compartment sealed with screws.

## Timing

Cyrus is too young for the 2-8 age range yet, so there's no rush. Simmer until the "Only Talks 2 Ghosts" release is out and the house settles. A Path A test is the only thing worth doing before that.

## Result

**Dec 17, 2026: Path A proof of concept passed.** One NTAG sticker plus an iPhone Shortcuts NFC automation (Speak Text) speaks when tapped. Next, when there's room: record real voice clips and add a few more tags (fridge, River's bowl, front door).

## Open

- Path B (dedicated dino device): only if the phone version stops being enough
- List of 10 starter tags (places, objects, people)
