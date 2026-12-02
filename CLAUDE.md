# The Loose Wires: On Tour (untitled-band-game): working rules

Asvajit (DJ/producer, not a programmer) owns this prototype. It is a co-op game in the browser: a robot band of up to 6 players
tours from town to town in a vehicle they drive themselves, and plays a one-button rhythm game at each gig
(inspired by RV There Yet for the journey and Sea of Thieves for a crew running a vehicle by hand).
Talk to him in plain words: what changed, what to check, what you could not test. No code in replies unless he asks.

## Standing rules (always)

- **Always push to `main`. Don't ask.**
- **Hosting:** he hosts on Cloudflare, not GitHub Pages. `wrangler.jsonc` serves `dist/`; once the repo is connected to Cloudflare, every
  push to `main` deploys. Until then the test server is the `gh-pages` branch: update it with `sh deploy.sh` after pushing.
  (As of 2 December 2026 the Cloudflare connection was still to be done: check with him before relying on it.)
- **Another session may be pushing too.** Before every commit run `git fetch` and check `git log HEAD..origin/main`; rebase onto anything new.
- **The repo is public.** Keep his email private and never put secrets in it.
- **Credits:** the vehicle models are third-party (CC BY 4.0 and the Sketchfab Standard licence, listed in `README.md`). Keep those credits,
  and credit anything new. Don't copy third-party logos or characters; his art is fine.
- **Revert point:** when he says to mark the current build as good, make or move a branch named `good-<date>` to it
  (`git push origin origin/main:refs/heads/good-2026-12-02`, fetch first). Cloud sessions cannot push tags.

## The design so far (his decisions)

- Up to 6 players; instruments: drums, bass, guitar, trumpet, synth A, synth B (turntablist planned).
- First-person view; walk into the vehicle and drive it by hand, RV There Yet style; automatic gears for now.
- Music: one button pressed on time. When your instrument isn't playing, a "groove" prompt has your robot put its hands up and dance.
- First song: "Offbeat Dub", dub at 80 BPM, one 8-bar part per instrument reused across sections; the same song at every gig for now.
- Campaign on one continuous road: Part 1 countryside in a small VW-style van (day into night, a waterfall, a small bar gig);
  Part 2 desert in an RV (Neon Falls gig); Part 3 city in a tour bus with rear cameras (stadium gig). A vehicle upgrade after each part.
- Look: low-poly, cel-shaded, dithered. The robots are styled like Stray's for now; he will supply the real artwork.

## Build and test

- `npm install`, then `node build.mjs` builds `dist/index.html` (the game inlined; audio in `dist/audio/`, models in `dist/models/`).
  `dist/index.html` is committed, so build before every commit.
- Play locally: `cd dist && python3 -m http.server 8765`, then open `http://localhost:8765`.
- `tests/` holds Playwright scenarios that drive the game through `window.__dbg` and `window.__G`; run the ones that touch what you changed.
- Debug panel in the game: ` or F2 (jump to any part, swap instrument, weather, time of day, cheats).
- Layout: `src/main.js` (loop, state, player, HUD), `src/world.js` (road and places), `src/van.js` (vehicles), `src/level.js` (layout data),
  `src/editor.js` (level editor), `src/rhythm.js`, `src/song.js`, `src/robot.js`, `src/audio.js`, `src/render.js` (toon and dither look).
- New vehicle models: `tools/glbstrip.py` prepares one; `MODELS` in `src/main.js` sets its scale, wheels and doors.
- There is no graphics card in a cloud session: you can check that things load and work, not real frame rates. Say so when it matters.
