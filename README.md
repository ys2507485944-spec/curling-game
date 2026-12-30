![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/ys2507485944-spec/curling-game/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/ys2507485944-spec/curling-game/reward.svg)

Entered in [Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125) on make.fun.

# Curling — a tiny ice game 🥌

A single-file HTML5 curling game. No dependencies, no build step — open `index.html` in any modern browser (mobile-friendly) and play.

## How to play
- **Aim with the wheel**: press and hold the stone, drag **down** inside the grey wheel — the white arrow shows the throw direction (reverse/slingshot aiming), and the arc around the wheel shows power. Release to throw.
- **Sweep**: while the stone is sliding, tap/rub the ice quickly to sweep and make it travel farther.
- **Spin**: drag sideways while aiming to curl the stone.
- **Collisions**: knock your opponent's stones out of the house.
- **Scoring**: 8 stones total (you = red, opponent = blue, alternating). Outer ring 1 pt, white ring 2 pts, pink ring 3 pts, centre 5 pts.

## Sound
All effects are synthesized with WebAudio (no audio files): launch whoosh scaled by power, stone-on-stone clack, sweeping swish, and a win/lose jingle. Toggle with the 🔊 button.

## Tech
Vanilla JS + Canvas 2D, simple circle physics with friction, spin curve and elastic collisions. Pastel ice UI inspired by mobile curling games.
