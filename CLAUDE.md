# SinkShift (Jack's Sinking Ship) — instructions for Claude

A browser game David made for his twin boys, Jack and Tuck (age 9). The game is called **SinkShift**; the repo is named `Jacks-Sinking-Ship` for historical reasons. Use "SinkShift" anywhere a player will read it.

Play: open `index.html`, or the GitHub Pages copy at https://dtheeke1.github.io/Jacks-Sinking-Ship/ (published from `main`).

## Rules
- David is not a programmer. Explain changes in plain language, with the reasoning.
- Kid audience: exciting but never gory or scary. Nobody dies. Passengers who are left behind just wait to be rescued; a player who runs out of air gasps and respawns on deck.
- This repo is public. No keys, no personal info.
- One file, no build step, no libraries, no external assets. All art is drawn in code and all sound is synthesized with WebAudio. Keep it that way so it runs anywhere, offline, on an iPad.
- Pull before working. Test before pushing (see below).

## How the game works
Cutaway side view of the S.S. JACKSON in a storm. Survive until the rescue ship arrives.
- 3 interior decks × 5 rooms (`rooms`), plus the open top deck with 2 lifeboats.
- Leaks spawn on the hull; inflow depends on how deep the leak sits below the sea (`seaDepth`). Leaks get worse if ignored.
- Water flows between rooms through open watertight doors (downhill when the ship lists) and down through ladder hatches.
- Total water makes the ship ride lower (`G.sink`); lopsided water makes her list (`G.tilt`). Lose if the top deck goes under or she stays past ~0.5 rad of list. Win when the timer hits zero.
- Players: patch leaks (hold ACT), crank pumps (tap ACT), shut/open doors (tap ACT), lead passengers to a lifeboat for points.
- Events (icebergs, rogue waves, storm) are scheduled per difficulty in `newGame`.

## Tuning knobs (all in index.html)
- `DIFF` — round length, leak spawn interval (start → end), inflow multiplier, iceberg count.
- Leak inflow: `room(L.d,L.c).vol+=dt*480*...` · pump drain: `dt*1700` · pump run time per crank: `+11` s.
- Buoyancy: `sinkTarget=-70+V*.00115` · list: `moment*.75e-5` · downhill flow: `bias=...*.35`.

Balance as of Dec 2026 (tested with a scripted autopilot that patches leaks and cranks pumps): Deckhand always winnable solo, Captain about a coin flip solo, Close Call meant for 2-player co-op. Doing nothing sinks her in about 45–70 seconds.

## Testing
`window.__sink` exposes `G`, `newGame(n)`, `update(dt)` and `draw()`; `window.__bot = (player, G, {LADDERS, floorOf}) => ({l,r,u,d,a})` overrides input. Use them from Playwright to fast-forward a round and check balance, then screenshot title, play, 2-player, game-over and an iPad-sized touch viewport. Check the console for errors.

## Controls
1 player: WASD or arrows, ACT = Space/E. 2 players: Jack = WASD + F, Tuck = arrows + Enter/L. P pause, M mute. Touch devices get on-screen buttons (1 player).

## Ideas not built yet
Fire in the engine room, a second ship layout, co-op on touch, online high scores.
