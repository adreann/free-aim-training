# Free Aim Training

A browser aim trainer for a quick warm-up before you queue. Pick a drill, set the length and difficulty, and play. No install, no account.

**Play it:** https://adreann.github.io/free-aim-training/

![Free Aim Training lobby](screenshot.png)

## Drills

| Drill | Trains | How it plays |
| --- | --- | --- |
| Gridshot | Speed | Three targets on a grid. Hit one and another appears. |
| Sixshot | Clearing | Six targets at once. Clear them all to bring the next wave. |
| Microshot | Precision | Small targets, close together. Accuracy scores extra. |
| Tracking | Smoothness | One moving target. Keep your crosshair on it. |
| Flick Shot | Flicks | One target at a time, anywhere on screen. Snap to it. |
| Reaction Time | Reflexes | Wait for the arena to turn orange, then click. Measured in ms. |

Sessions run 30, 60, 90 or 120 seconds on four difficulty levels.

## Features

- **Live drill preview** on the lobby, so you can see how a drill plays before you start it.
- **Results and grades** after every round (S to D), with accuracy, hits, misses, average reaction time and best combo.
- **Stats:** score and accuracy charts for your last 20 sessions, personal bests per drill, and full session history.
- **Rank** from Silver to Grandmaster, shown in the header and based on your best score.
- **Settings:** player name, difficulty, target size, sensitivity, target color, sound effects, background music, and a crosshair editor (style, color, size, gap) with a live preview.
- **Keyboard shortcuts in game:** Esc to pause, R to restart.
- Everything is saved in your browser with `localStorage`. Nothing is sent anywhere.

## Design

The interface is styled after the play menus of tactical shooters, set at golden hour: warm graphite panels over a drawn desert backdrop, condensed type, chamfered corners, and one amber accent reserved for your selected drill and the Play button. It is inspired by the genre only and is not affiliated with Valve or Counter-Strike.

The full design system (colors, type, components and rules) is documented in [DESIGN.md](DESIGN.md), and the product goals are in [PRODUCT.md](PRODUCT.md).

## Tech

- One file: `index.html` with HTML, CSS and vanilla JavaScript. No framework, no build step.
- Game rendering on HTML5 Canvas, sound effects generated with the Web Audio API.
- Fonts: [Saira and Saira Condensed](https://fonts.google.com/specimen/Saira) from Google Fonts.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

The drills need a landscape screen; on a phone, turn it sideways.
