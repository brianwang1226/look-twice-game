# Look Twice — Spot the Difference

A spot-the-difference game for the make.fun bounty
[Make the best spot the difference game](https://make.fun/c/best-spot-the-difference-game-20261215-0400).

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/brianwang1226/look-twice-game/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/brianwang1226/look-twice-game/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

Two pictures side by side. One is the original, one is its twin — and the
twin is lying about a handful of details. A curtain changed colour, a gull
went missing, the clock tells a different time. Tap each change on either
picture before the clock runs out: gold rings mark what you found, the
counter tells you how many are still hiding, and every find tells you what
changed.

## The six picture pairs

1. **Cottage Garden** — 8 differences in the morning sun
2. **Harbor at Dusk** — 9 differences among boats and gulls
3. **Moonlit Campsite** — 9 differences by firelight
4. **Bakery Street Market** — 10 differences between the stalls
5. **The Coral Reef** — 10 differences under the lagoon
6. **Clocktower Festival** — 12 differences in the fireworks

58 differences in all, every scene painted in code — no images, no network.

## Play

Run with `node main.ts` to hand the game in (it writes game/, screenshots/
and dossier.json to `/output`), or play it locally:

```
node serve.ts
# open http://localhost:8080
```

Tap / click a difference on either picture · wrong taps cost 5 seconds ·
**H** — hint (a glowing ring, 3 per picture) · **Z** — magnifying lens ·
**P** — pause · **R** — restart · **M** — mute · arrow keys move a
crosshair, **Tab** switches picture, **Enter** marks. Quick finds build a
streak bonus; finishing fast with few mistakes earns three stars and
unlocks the next pair. Three difficulties: Relaxed, Classic, Sharp Eyes.
Progress, stars and best scores are saved in the browser.

Sounds are synthesised WebAudio; no audio files, no library.

## Structure

- `game/src/config.js` — tuning, layout, palette
- `game/src/scenes.js` — the six picture sets and every difference
- `game/src/world.js` — the rules: taps, hints, clock, streaks, stars
- `game/src/painters.js` — the six hand-drawn scenes, painted twice
- `game/src/render.js` — HUD, counters, markers, menus, lens
- `game/src/input.js` — mouse, touch and keyboard
- `game/src/audio.js` — synthesised sounds
- `game/src/shots.js` — deterministic screenshot scenes
- `game/src/main.js` — boot, loop, saved progress
