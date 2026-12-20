# Aurora Post — Night Mail over the Fjord

An original flight game for desktop Chrome. You are the Bjornvik night-mail
pilot. Eight aurora rings are strung over a moonlit fjord — thread them all,
in order, then bring the little red mail plane *Postkasse* home to the
lamp-lit strip before the four-minute mail clock runs out.

## Play

Open `game/index.html` in desktop Chrome (no server, no network needed), or
serve the folder with any static server.

- **Mouse** or **← → ↑ ↓** — bank and pitch
- **W / S** — throttle up / down
- **SPACE** (or hold mouse) — boost
- **C** — chase view / cockpit view with lit instruments
- **P** — pause · **R** — restart · **M** — mute

## The route

- A procedurally built fjord at night: snow ranges, pine shores, black
  water with moon glitter, a village of lit windows, a sweeping lighthouse,
  and three breathing aurora curtains overhead.
- HUD with compass tape, altitude / airspeed / heading, ring count, mail
  clock, score, hull and throttle bars, a fjord minimap and an objective
  marker. The cockpit view adds six back-lit gauges and an artificial
  horizon.
- Ring 1,000 points each; landing pays a time bonus and a hull bonus.
  Scraping a mountainside or clipping the water costs hull; run the clock
  out or lose the hull and the mail gets wet. The landing only counts slow,
  flat and straight, after all eight rings.
- All art is drawn in code on a 2D canvas with a hand-rolled perspective
  projector and painter-sorted terrain; all sound is synthesized with
  WebAudio. No libraries, no assets, no network requests.

## Layout

- `game/index.html` — the whole game
- `main.ts` — Node 22 entry point that assembles the submission dossier
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `screenshots/` — real renders of the game (`?shot=chase|cockpit|title|win`)

MIT licensed.

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/acespade-ai/aurora-post/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/acespade-ai/aurora-post/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

