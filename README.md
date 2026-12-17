# 2048

The classic sliding-tile puzzle: merge matching numbers until you reach 2048, then keep going if you want.

## How to play

Slide all tiles in one direction. Two tiles with the same number merge into one tile with double the value. Reach the 2048 tile to win; you can continue playing after that. The game ends when the board is full and no merges are left.

- Phone: swipe on the board, or use the on-screen arrow buttons.
- Keyboard: arrow keys or WASD.

## Features

- Score plus best score saved in the browser (localStorage).
- Win message at 2048 with the option to continue; game-over detection.
- Indonesian/English language toggle (default Indonesian), saved in the browser.
- WebAudio sound effects (slide, merge with rising pitch, win, game over) with a mute button 🔊/🔇, saved in the browser. Sound starts after the first interaction, as browsers require.

## Run it

Open `index.html` in any modern browser. No build step, no server needed.

## Tools

Built as a single HTML file with plain HTML, CSS, and JavaScript (DOM grid, no canvas). No build step and no external assets.

JetBrains tooling will be used for the final polish once the All Products Pack license from the hackathon is received. It has not been used yet, so there is no `.idea`/`.junie` evidence in this package at this stage.

## AI disclosure

Built with the help of Youra, an AI agent, under the direction of zfamsz. Game concept, direction, and final decisions are zfamsz's.

## License

MIT License. Copyright (c) 2026 zfamsz.
