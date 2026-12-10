# Trip Restaurant Proposal

Build a clean three-block restaurant proposal page for a trip.

## What it does

Ask where, when, where the group stays and who travels first, then build a page with three blocks only:

1. **Restaurant atlas first** — one card per restaurant, full details, real photos, prices, booking method
2. **Date by date second** — each restaurant is only a clean name plus one key line, tapping it jumps to its atlas card
3. **Selection list last** — a heart tap is a selection, synced across all three blocks, and the picks auto-generate copyable text to share to the group chat

Each meal has 2 to 4 parallel options. No first choice or backup labels, since that choice belongs to the travellers.

Style updates (December 2026): ask the user for a colour scheme before building; order the atlas A to Z; use short, large filter pills with a small grey note on the guide status; keep the page from looking AI-made with light motion only; reserve red for selection only (hearts and the copy-list button), so the reader can be told to just press the red button; add verified Instagram, Facebook or video links to atlas cards where they exist.

## Files

- `SKILL.md` — the portable instructions. Give this file to any AI assistant and ask it to follow it.
- `skill.yaml` — metadata for Muse and other Agent Skills compatible tools.
- `LICENSE` — MIT license.

## How to use it

### With Muse

Copy the `trip_restaurant_proposal` folder into your Muse custom skills folder, then ask for a new trip restaurant proposal.

### With another AI

Paste `SKILL.md` into the conversation, or upload it, and say: "Follow this skill to build my trip restaurant proposal page." Then answer its four intake questions:

- Where are you going?
- What are the travel dates?
- Where do you stay each night?
- Who travels, including adults, children with ages, and any dietary limits?

Change the currency pair in `SKILL.md` if your home currency is not TWD. The current version shows prices in the local currency and in TWD.

## What is not in here

No personal trip data, no restaurant list from a specific trip, no names, no bookings and no credentials. It is only the reusable method.
