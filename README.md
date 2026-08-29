# Star Wars Tic Tac Toe — Battle of the Death Star

A classic game of Tic Tac Toe with a Star Wars twist. The Rebel Alliance and the Galactic Empire battle it out sector by sector for control of the galaxy — three sectors in a row wins the war.

Built with plain HTML, CSS, and JavaScript. No frameworks, no build step — just open it and play.

## How to Play

1. Open [`StarWars_Tic_tac_toe/index.html`](StarWars_Tic_tac_toe/index.html) in any modern browser (or double-click the file).
2. A player (Empire or Rebels) is chosen at random to launch the first attack.
3. Take turns clicking an empty sector to claim it — the Rebels deploy X-wings, the Empire deploys TIE fighters.
4. Claim **three sectors in a row** (horizontally, vertically, or diagonally) to win.
5. If all nine sectors are taken with no winner, the war ends in a draw.
6. Hit **Reset** (or wait 3 seconds after a win) to play again — the starting side is re-rolled each round.

## Features

- 🚀 Two-player local gameplay: **Empire vs. Rebels**
- 🎵 Star Wars sound effects & music (TIE fighter warp, X-wing warp, laser fire, astromech droid, Imperial March)
- 🖼️ Battle-ready visuals — X-wing & TIE fighter pieces, warp-jump animations, Death Star backdrop
- ✒️ Custom Star Wars–style font
- ♻️ Auto-reset after a win or draw, plus a manual reset button

## Project Structure

```
starwars_tic_tac_toe/
├── StarWars_Tic_tac_toe/      # The game itself
│   ├── index.html             # Game entry point
│   ├── css/style.css          # Styling & theme
│   ├── js/app.js              # Game logic (moves, win check, reset)
│   ├── imgs/                  # Sprites, animations & backgrounds
│   ├── sounds/                # Sound effects & music
│   ├── fonts/                 # Custom font
│   └── 2d Array win check/    # Dev/test scratchpad for the win-check logic
├── LICENSE                    # MIT License
└── README.md
```

## Tech

- **HTML5** — page structure & game board
- **CSS3** — theming, layout & custom fonts
- **Vanilla JavaScript (ES5)** — game state, win detection, sound, and reset logic

## License

This project is licensed under the [MIT License](LICENSE).