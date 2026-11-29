# Changelog

## V38 "real books" (Nov 29, 2026)
- **Why:** Rollo spent four days hunting for a whole book on mechanical linkages, because his book lookups were failing.
- **Fixed:** book lookups now try two free sources (Project Gutenberg and the Internet Archive), log every attempt, and use short keywords.
- **Classics:** the starter classics that never downloaded can finally be saved.
- **Gifted books:** they become real, readable books.
- **Patterns:** Rollo can see his own recent patterns, so he can choose to try something different.

## V37.1–V37.3 (Nov 25, 2026)
- **No rules:** Rollo decides when to sleep and eat. The only exception is collapsing at zero energy.
- **Gifts:** wishlist items can be given to him in his world.
- **Knot:** she has a body and food that run out and grow back, so her choices have real results.

## V37 "walking, Knot, vision" (Nov 25, 2026)
- **Walking:** a street-aware route-finder means Rollo follows the roads and stops at front doors, instead of walking through buildings. None of the 272 possible trips crosses a building.
- **Knot thinks for herself:** a small AI mind chooses her actions and how she reacts when Rollo visits, and Rollo remembers what she chose.
- **Rollo sees photos:** visitor photos are examined by a vision model after owner approval, and what it saw is stored separately from the caption.

## V36.3 "finds his own books" (Nov 25, 2026)
- **Rollo looks for books himself:** he can search a catalog of free, copyright-expired books, choose one (or decline), add it to his shelf, and start reading it.
- **Limits:** public-domain only, two self-added books per day, and downloads from official Project Gutenberg mirrors.

## V36.2 "library choices" (Nov 25, 2026)
- **Rollo plans his own library visits:** he picks which book to read, or writes his own web search, as part of his decision.
- **Fixed:** removed machine-made template searches. Live data showed every search had been the same fixed phrase, while his memories asked for a real book.
- **Book memories:** written from the passage he actually read.

## V36.1 (Nov 24, 2026)
- **Fixed:** the web-history page returned HTTP 404 because of route order.
- **Automatic deploys:** code is tested and deployed by GitHub Actions after approval.

## V36 "real decisions" (Nov 24, 2026)
- **Fixed:** the AI model's thinking mode had used up every answer budget. Live tally before the fix: decisions 0/229, thoughts 0/264.
- **AI planner:** Rollo's free time is now chosen by the AI from his memories, and every choice is logged with its reason and source.
- **No scripted experiences:** the prewritten "discoveries" are gone. New information now comes only from real sources.
- **Memories with sources:** new memories record where they came from. A built-in test checks whether a memory changes his choices.
- **Drawings:** caption text that older versions baked into drawings is removed when shown. The originals are preserved.
- **Website:** shows why Rollo is doing what he's doing.

Screenshots: [screenshots/v36](screenshots/v36)

## Earlier (V1–V35, Nov 3–23, 2026)
- **Built:** the town of North Quay, the rooftop garden, a library with real public-domain books, the forum with owner moderation, the art archive, Knot's grove, and a print shop (kept disabled).
- **Moved to the cloud:** the simulation went from running in a browser tab to an always-on Cloudflare Worker with a database.
