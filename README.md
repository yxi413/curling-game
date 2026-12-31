# curling-game

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/yxi413/curling-game/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/yxi413/curling-game/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete curling game in a single self-contained HTML file, laid out like a televised match: drag to throw, sweep to carry the stone, real collision physics, 4 ends, AI opponent at three difficulties or pass-and-play two-player. No build step, no dependencies, no network requests.

## Run it

```sh
# open the game in a desktop browser (works offline from file://)
open game/index.html
# or assemble the make.fun entry output:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=ffpnrf3b&utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>

---

A complete, original curling game in a **single self-contained HTML file**,
laid out like a televised match: the sheet fills the frame and everything
else gets out of the way — one small scorebug in the lower-left corner
(score, linescore, stones remaining, hammer, end), a slim control bar, and
a single status line. Flat painted house rings, red hog line, plain granite
stones with red vs yellow handles, exactly as on a real sheet. No crowd,
no boards, no decoration competing with the ice.
No build step, no dependencies, no network requests — open `game/index.html`
in any modern desktop or mobile browser and play, even from `file://` offline.

Built for the make.fun bounty **“Make the best curling game”**
(`best-curling-game-20261228-2125`, $100 pool / 50 places).

![Aiming](screenshots/02-aiming.png)

## How to play

- **Aim & throw:** press on the stone and drag backwards like a slingshot.
  A thin dashed line previews the curling path and the red
  reticle shows where the stone should come to rest. Release to throw.
  Drag farther = more power.
- **Sweep:** while your stone slides, hold the mouse, `Space`, or the
  “按住扫冰” button. Sweeping makes the ice faster and straighter — the stone
  travels farther and curls less. A faint polished streak stays on the ice.
- **Spin:** press `C` (or the 左旋/右旋 button) to switch left/right curl. The stone
  bends toward its spin direction, more strongly as it slows down.
- **Keyboard:** `←`/`→` fine-tune angle, `↑`/`↓` fine-tune power,
  `Space` throws / sweeps.
- **Match:** 4 ends, 6 stones per team per end. The hammer team throws last.
  At the end of an end, the team with the stone closest to the button scores
  one point per stone closer than the opponent's best. Blank ends keep the
  hammer; otherwise the hammer passes to the team that did not score.
- **Rules enforced:** a thrown stone that stops before the far hog line
  without touching another stone is removed; stones past the back line are
  removed. Takeouts, guards, draws and freezes all work through real
  stone-to-stone collision physics.
- **Modes:** play the AI (three difficulties — 业余 / 联赛 / 世锦赛) as the
  red team against yellow, or pass-and-play two-player on one device.

## The AI

The computer opponent does not cheat with scripted throws: for every shot it
searches ~1,000 combinations of angle, power and curl, simulates each one with
the game's own physics (friction, curl, collisions), scores the resulting
position (end score, shot stone, guards, takeouts), and plays the best —
with aim error scaled by difficulty. It also sweeps its own stones.

## Tech

- `game/index.html` (~47 KB): Canvas 2D rendering (sheet, stones and scorebug drawn
  procedurally — deterministic pebble texture so the ice never shimmers), vanilla JavaScript, WebAudio-synthesized sound
  (low release rumble, granite clack with a low thock, deep sweeping noise,
  restrained scoring tones). Zero external assets, fonts or network calls.
- Physics: Coulomb friction, spin-driven lateral curl that grows as the stone
  slows, equal-mass elastic collisions with restitution and spin transfer,
  side-wall bounces, hog/back-line removal.
- Responsive layout with pointer events: mouse and touch both work; the
  canvas scales to the screen while keeping the whole sheet visible.
- `?demo=1..4` URL parameter loads staged scenes (aiming / sweeping /
  end summary / menu) used to capture the screenshots in `screenshots/`,
  which are real renders of this code in headless Chrome.

## Repository layout

```
game/index.html    the whole game (open this to play)
screenshots/       4 real screenshots of the game running
main.ts            Node 22 entry: copies game/ + screenshots/ to out/
vendor/            makefun-game.ts from the official kit (see notes)
README.md          this file
LICENSE            MIT
```

Run `node main.ts` (Node 22.18+) to assemble `out/` for inspection.

## License

MIT — see `LICENSE`. All art, names and sounds are original to this entry.