# Tic-Tac-Toe

A two-player tic-tac-toe game built with React + Vite, following the official React
tutorial (<https://react.dev/learn/tutorial-tic-tac-toe>). Two players alternate X and O,
the game declares a winner and stops, and every move is stored in a history list so
players can time-travel back to any previous board.

All of the app code lives in `src/App.jsx`: the `Square`, `Board` and `Game` components
(`Game` is the default export) plus the `calculateWinner` helper. `Game` holds the
`history` and `currentMove` state, and `xIsNext` is derived from `currentMove` rather
than stored. The styles come from the tutorial's `styles.css`, in `src/index.css`.

## How to run

```bash
npm install
npm run dev
```

Then open <http://localhost:5173>.

## Screenshot

![Won game](docs/won-game.png)
