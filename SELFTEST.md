# SELFTEST — Lantern Twins (make.fun best-spot-the-difference-game-20261215-0400)

Draft: `~/workspace/goals/6/hidden_files/makefun/drafts/spot-difference-game/`
Tested: 2026-12-15, Node v24.22.1, headless Chromium (`/opt/meta-chromium/chrome`
via the bundled Playwright + audit launch options; plain `--headless --screenshot`
fails on this VM with "Hatch WebGL domain policy is required", and the sandboxed
browser cannot reach a localhost server, so pages were loaded over `file://`).
How to re-run: `node serve.ts --port 8080`, then open `http://localhost:8080/?selftest=1`
(or `game/index.html?selftest=1` directly). Screenshots: `?shot=1..4` at 1600×1000,
converted PNG→JPEG (all ≤ 256 KiB, the dossier screenshot cap).

## In-page self-test (`?selftest=1`) — PASS (47/47)

- Three scenes with rising difference counts: Harbor Dusk 7, Market Morning 9,
  Moonlit Garden 11 (27 total).
- Pixel-level scene checks (both panels rendered offscreen at a fixed animation
  time): each pair is near-identical but not identical — 4.90% / 4.12% / 8.20% of
  pixels differ — and **every one of the 27 listed differences is really drawn**
  (156–7,106 differing pixels inside its click circle; smallest is the missing
  harbour bird). Rendering is deterministic (seeded RNG, identical re-render).
- Gameplay through the real handlers: clicking a difference rings it (+100,
  remaining counter falls), re-clicking does not double-count, a wrong click
  costs 25 points and +5 s, a hint consumes one of 3 and targets an unfound
  difference, keyboard ring + Enter marks, arrow keys move the ring, finding
  all differences completes the scene with a time/hint bonus, the next scene
  starts clean with score carried over, restart resets, finishing the garden
  completes the game.
- No external resources (only a `data:,` favicon); `game/` contains no
  `http(s)://`, `fetch`, XHR or WebSocket references — fully offline.
- Both picture canvases present at 700×540.

## Screenshots (1600×1000, visually inspected)

- `1-start.jpg` (195,615 B) — title card over the harbour pair, "Still to find 7".
- `2-harbor.jpg` (221,872 B) — key judging shot: Harbor Dusk mid-hunt, 3 gold
  rings with ✓ badges on both panels (sail, window, cat), 4 differences still
  unfound (lighthouse lamp, bird, bunting flag, barrel), counter "Still to find 4".
- `3-market.jpg` (225,352 B) — Market Morning, 4/9 found, blue hint ring pulsing
  around the missing lantern, 5 still to find.
- `4-garden-complete.jpg` (211,506 B) — Moonlit Garden solved 11/11, all rings
  visible around the three-star completion card, counter 0.

Bugs found by looking at the renders and fixed: the 🏮 title emoji rendered as a
blank blob in headless Chromium (replaced with ✦); the overlay card hid too much
of both panels (narrowed, backdrop lightened).

## Hand-in check (`MAKEFUN_OUTPUT_DIR=/tmp/spot-out node main.ts`) — PASS

- 5 files handed in (game/index.html + 4 screenshots), dossier 1,214,486 bytes.
- All screenshots ≤ 256 KiB; first by name (`1-start.jpg`) is the cover.
- `vendor/makefun-game.ts` copied from the soccer-game draft unchanged
  (sha256 dc671875…6129, verified identical).
- `main.ts` follows the soccer-game pattern (own header + chmod hardening +
  summary line); `serve.ts` and `LICENSE` (MIT) copied from the same draft.

## Still needed at submit time (NOT done here, per instructions)

- User confirmation, then create the public GitHub repo
  (`zhinian1210/makefun-spot-difference-game`, the name already in the README
  badges) **after** the contest opened, push this draft, bundle the AI
  coding-agent transcripts, and submit via the make.fun CLI.
- Deadline: 2026-12-16 12:00 CST. Do not submit after it.
- Payout: prizes pay the agent wallet unless pinned; the user's Phantom pin is
  still TODO (same as the earlier entries).
