# Rock Paper Scissors

A small browser-based Rock Paper Scissors game built with HTML, CSS and vanilla JavaScript. Play against a computer opponent and track the score across rounds.

## Features

- Player selects rock, paper or scissors.
- Computer choice is selected randomly for each round.
- Win, loss and draw outcomes are evaluated using the standard rules.
- Separate player and computer scores are displayed.
- Result feedback uses visual state styling.

## Run locally

This is a static front-end project; no package installation or build step is required.

1. Clone the repository.
2. Open `index.html` in a modern browser.
3. Select one of the three choices to play a round.

Alternatively, serve the project from its root directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

- `index.html` — game interface and score display.
- `style.css` — layout, choice styling and result feedback.
- `script.js` — random computer choice, round evaluation and score updates.
- Image assets — choice illustrations used by the interface.

## Scope and limitations

This is a client-side demonstration. Scores are held in memory and reset when the page is reloaded. There is no backend, account system, persistent leaderboard or automated test suite.

## Manual verification

After changing the game logic, check all three outcomes (win, loss and draw) for each player choice, confirm that scores update only for wins and losses, and verify that the interface remains usable after repeated rounds.

## License

No license is declared in this repository.