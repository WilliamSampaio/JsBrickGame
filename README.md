# JS Brick Game

> A retro handheld brick game for the browser. Shoot blocks into the descending wall, complete lines and keep the bricks from reaching the bottom.

[![Play now](https://img.shields.io/badge/play-now-ffb800)](https://williamsampaio.github.io/JsBrickGame/)
[![Deploy to GitHub Pages](https://github.com/WilliamSampaio/JsBrickGame/actions/workflows/deploy.yml/badge.svg)](https://github.com/WilliamSampaio/JsBrickGame/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)

**[Play it on GitHub Pages »](https://williamsampaio.github.io/JsBrickGame/)**

<p align="center">
  <img src="docs/screenshot.png" alt="Game screen with the brick wall at the top, the cannon at the bottom and the on-screen controls" width="320">
</p>

## How to play

A wall of bricks moves down one row every few seconds. Your cannon sits at the bottom of the screen and fires single blocks straight up.

- Each block you fire sticks to the wall where it lands.
- Fill every gap in a row to **clear the line** and earn **1,000 points**.
- If the wall reaches the bottom, you lose a life, the wall is cleared and your score is kept. The spare lives are shown on the right side of the screen.
- When you run out of lives, it's **game over**.

## Controls

| Action | Keyboard | Touch screen |
|---|---|---|
| Move left / right | `←` `→` | Left and right buttons of the D-pad |
| Fire | `Space` | `SPACE` button |
| Pause / resume | `P` | `P` button |
| Restart | `R` | `R` button |

On small screens, the `?` button at the top opens these instructions and pauses the game.

## Features

- Classic LCD handheld look, drawn entirely on an HTML5 `<canvas>`.
- Playable on desktop and mobile, with on-screen controls and vibration feedback on supported devices.
- Responsive 9:16 layout that adapts to any screen size.
- Installable as an app (PWA): open the game on your phone and choose **Add to Home Screen**.

## Running locally

No build step or installation is required. Clone the repository and serve the folder with any static server:

```bash
git clone https://github.com/WilliamSampaio/JsBrickGame.git
cd JsBrickGame
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser. Opening `index.html` directly also works for playing.

## Deployment

Every push to `master` runs the [`deploy.yml`](.github/workflows/deploy.yml) workflow, which publishes the game to GitHub Pages. To enable it on a fork, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.

## Project structure

| File | Description |
|---|---|
| `index.html` | Page layout, instructions and script loading |
| `game01.js` | Game logic: board, wall, cannon, shots, scoring, rendering and input |
| `style.css` | Page background, canvas positioning and instructions |
| `manifest.json` | PWA manifest (name, icons, colors, orientation) |
| `.github/workflows/deploy.yml` | Deploys the game to GitHub Pages |
| `icon-*.png`, `favicon.*` | App and browser icons |
| `social-preview.png` | Image shown when the link is shared |

## Built with

- HTML5 Canvas and vanilla JavaScript for the game itself
- [DS-Digital](https://www.cdnfonts.com/ds-digital.font) font for the score display

## Contributing

Ideas, bug reports and pull requests are welcome. Some ideas for new contributions:

- Increase the wall speed as the score goes up.
- Keep a high score using `localStorage`.
- Add sound effects for shots and cleared lines.
- Add more games to the handheld, like the classic multi-game consoles.

## License

The source code of this project is licensed under the [MIT License](LICENSE).
