# Depths

A pixel art roguelike that runs in your browser. Explore a dungeon that is different every time, fight monsters, drink potions, and see how deep you can go.

![Depths poster](assets/poster.png)

**Play it:** https://YOUR-USERNAME.github.io/depths/

## Features

- Randomly generated dungeons (rooms joined by corridors), new on every depth
- Fog of war with line-of-sight vision and a flickering torch light
- Turn-based combat against rats, goblins and ogres that get tougher as you descend
- Click or tap anywhere on the map to walk there, or use arrow keys and WASD
- Name your knight, with a score and a saved high score
- Pixel art sprites drawn in code, plus chiptune music and sound effects made with the Web Audio API
- Works on desktop and mobile, with a touch d-pad on phones

## Controls

| Input | Action |
| --- | --- |
| Arrow keys / WASD | Move or attack |
| Click or tap the map | Walk to that spot |
| Space | Wait a turn |
| R or Enter | Restart after game over |

## Scoring

Score = 100 points per depth reached + 10 points per monster slain. Your high score and name are saved in your browser.

## Run it locally

No install or build step. Open `index.html` in a browser.

## Deploy with GitHub Pages

1. Push this repo to GitHub.
2. Go to Settings, then Pages.
3. Choose the `main` branch and the root folder, then save.

## How it works

- **Dungeon generation:** random non-overlapping rooms are carved into a grid and joined with L-shaped corridors.
- **Vision:** a Bresenham line check decides which tiles you can see. Tiles you have seen stay dimly visible.
- **Click to walk:** a breadth-first search finds a path through explored tiles, and the knight walks it step by step, stopping if a monster appears or he takes damage.
- **Rendering:** a single canvas with sprites pre-rendered from small character maps, smooth movement, hit flashes, floating damage numbers, and a flickering light.
- **Audio:** oscillators and noise generate the music loop and effects, so there are no audio files.

## Built with

HTML, CSS and vanilla JavaScript. Canvas and Web Audio API. No libraries.

## Ideas for later

- Shared online leaderboard
- More monsters, weapons and a boss
- Inventory and items

## Copyright

© 2026 Haiqal Azman (@haiqallazman). All rights reserved.
