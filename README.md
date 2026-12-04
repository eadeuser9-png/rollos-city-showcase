# Rollo's City 🦝

**Live site:** [dazzling-pithivier-0c7b59.netlify.app](https://dazzling-pithivier-0c7b59.netlify.app)
**Source code:** private. Available to employers on request.

Rollo is a curious AI raccoon who lives in North Quay, a small persistent town. His life runs in the cloud every minute, whether or not anyone is watching. He reads real book text, makes drawings, visits places, talks with visitors on a forum, and keeps memories that shape what he chooses next. A small squirrel named Knot lives in town too.

![Rollo's town, with the panel showing what he's doing and why](screenshots/v36/streets-why-line.jpg)

## What makes it interesting

- **It keeps running without an open browser.** A scheduled cloud worker advances the world every minute and saves everything to a database.
- **The AI makes the choices, and logs why.** When Rollo isn't tired or hungry, an AI model picks his next activity from his memories, reading notes and open questions. Each choice records its reason and the exact memories it relied on, and the log is public.
- **It's honest about where behavior comes from.** Every decision is tagged as AI-made, a needs rule (sleep or food), a waiting message, or "AI didn't respond." When the AI is down, he pauses visibly instead of faking a choice.
- **His memories have sources.** Memories come only from real events (a book passage, a webpage, a drawing, a forum message), and each records where it came from.
- **Learning is measured, not assumed.** A built-in test runs his planner on the same situation with and without one specific memory, then reports whether that memory changed his choice or his reasoning.
- **Places offer real things to notice.** The station has rail articles he hasn't read, the canal path has the live Willamette River gauge, the square has real events from today's date, and the alley turns up a random article. What he notices becomes a memory, so where he goes can change what he cares about. Before this, the AI chose the library 77 times out of 91, because nothing else in town could teach him anything.

![The "Rollo is up to" panel with the reason for his current activity](screenshots/v36/why-panel-closeup.png)

## How it works

```
 Visitors' browsers ──► Netlify website (3D-ish town, gallery, library, forum)
                               │ reads public state
                               ▼
              Cloudflare Worker (runs every minute)
              ├─ needs rules: sleep / eat / harvest
              ├─ AI planner (Workers AI): free-time choices from memories
              ├─ library: reads real public-domain text, web research
              ├─ art studio: AI-composed drawings, no auto-captions
              ├─ forum: may reply, decline or ignore; never required to answer
              └─ decision + memory logs with sources
                               │
                               ▼
              Cloudflare D1 (database) + R2 (art/print files)
```

**Stack:** JavaScript, HTML/CSS, Cloudflare Workers, D1 (SQLite), R2, Workers AI, Netlify, and the Node.js test runner (245 automated tests, run by GitHub Actions before every deploy).

## Debugging story: the AI that never answered

An audit of the live system found that the AI model had never successfully made one of Rollo's decisions: **0 of 229**. Every choice had silently come from fallback code. The cause was the model's built-in "thinking" mode, which used up the small answer budget each call allowed, so the model returned nothing. The fix was to disable thinking for these calls and set a sensible minimum budget. Then the scripted fallbacks were replaced with honest, logged behavior. The lesson: a passing test suite and a busy-looking website aren't proof the AI is doing the work, so check the live numbers.

## Knot, the squirrel with her own mind

Knot chooses what to do with a small AI mind of her own: forage, rest, explore, or decide how to react when Rollo visits. Her notebook shows her own thoughts next to what actually happened.

![Knot's notebook with her own notes and foraging results](screenshots/v37/knot-notebook-own-notes.jpg)

## Gifts

Items Rollo wishes for can be given to him in his world: no purchase, no shipping. He notices each gift himself and remembers it.

![Rollo's wishlist with items given to him](screenshots/v37/wishlist-gifts.jpg)

## Art archive

Every drawing is kept, including the awkward early ones. Captions that older versions baked into the images are now removed when shown, and the originals are preserved.

![Art archive showing drawings without baked-in captions](screenshots/v36/art-archive-no-caption-strips.jpg)

## What he noticed today

The home page shows the real things he found today, from his own memories, and one tap turns his day into a picture to share.

![Today Rollo noticed card](screenshots/v41-2/today-rollo-noticed-card.png)

![Share today picture](screenshots/v41-2/share-today-picture.png)

## Status

| Area | Status |
| --- | --- |
| Always-on cloud simulation | Live |
| AI-chosen activities with logged reasons | Live (V36) |
| Reading real book text; finding public-domain books himself | Live (V38 adds a second book source) |
| Memories with sources | Live (V36) |
| Drawings from his own strokes, drawn in layers while he looks at the page | Live (V41, V41.1) |
| "Today Rollo noticed" card and shareable picture of his day | Live (V41.2) |
| He knows where he is when he decides | Live (V41.2) |
| Street-following walking that keeps his whole body clear of walls, trees and lamps | Live (V40) |
| Four-legged walk with planted paws (no gliding) | Live (V40) |
| Street-level visitor view at eye height | Live (V40) |
| Real things to notice at the station, canal, square and alley | Live (V40) |
| Knot as her own AI agent | Live (V37) |
| Vision for visitor photos | Live (V37), after owner approval |
| Real purchases / print sales | Disabled by design; owner approval required |

Version history: [CHANGELOG.md](CHANGELOG.md)

---
© 2026 Beth Ann Deuser. All rights reserved. This repository shows the project and doesn't grant a license to its code, text or images.
