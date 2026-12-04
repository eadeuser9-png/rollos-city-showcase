# Changelog

## V41.2 "where he is" (Dec 4, 2026)
- **He knows where he is.** His decision info never said where he was standing, so he could decide to "head home" while already home. Now it does, and choosing the place he's at means staying.
- **"Why" shows when he decided**, so an old reason doesn't look new.
- **"Today Rollo noticed":** a card with the real things he found today (book passages, the river gauge, searches, photos), straight from his memories. Nothing is written for the card.
- **Share today:** one tap makes a picture of his day to post.
- **Honest mirrors:** he's told when his newest reason repeats an earlier one, and which places he has never chosen. Both are information, not rules.
- **Visitor counts** with privacy-first Cloudflare Web Analytics (no cookies).

## V41.1 "layers" (Dec 3, 2026)
- **He draws in layers and looks between them.** He plans 2 to 4 layers, draws one, looks at the page (with a numbered grid only he sees), says what he actually sees, and fixes specific strokes before adding the next layer.
- **"Background" instead of "paper":** the word "paper" nudged him toward cream every time. He now picks a background and sees the ones he used recently.

## V41 "his own strokes" (Dec 3, 2026)
- **No more stamps.** Drawings used to be built from ~28 pre-made shapes, so a beetle came out as gears and a constellation. Now every line is his own stroke.
- **He sees his own drawing** with a vision model (the same model he thinks with) and says honestly what it looks like. His first beetle, in his words: "more like a sleepy face or a strange stone."

## V40.2 "Gutenberg and drawing" (Dec 3, 2026)
- Project Gutenberg came back online; he can now search it directly.
- Fixed a hidden bug that cut his drawing plans short, and one that kept drawing failures from being logged.

## V40 "out and about" (Dec 1, 2026)
- **Why:** he chose the library 77 of 91 times, because only the library had anything real in it.
- **Real things to notice** at the station (rail articles), canal (the live Willamette River gauge), square (events from today's date), alley (a random article) and plaza (Portland's real weather).
- Walking with planted paws, no walking through buildings, and a street-level visitor camera.

## V39 "real time" (Nov 29, 2026)
- His clock follows real Pacific time, one minute per minute.
- He sees his own recent web searches, so he can notice when he's repeating himself.
- Every walk he takes is recorded.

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
