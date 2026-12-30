# Draggle

[Draggle](https://anucybernetics.github.io/draggle/) has daily puzzles that you
solve by dragging, such as changing one letter at a time to find a hidden word,
or flipping dominoes until a floor matches the plan. Everyone gets the same
ones.

## Setup

```sh
mise install
mise exec -- pnpm install
mise exec -- pnpm dev          # http://localhost:4321
```

## Development

Draggle is a static [Astro](https://astro.build) site, and each game is a React
component built on
[Dragology](https://github.com/declarative-dragging/dragology).

```sh
CI=1 mise exec -- pnpm check   # types, lint, formatting, tests and build
```

A game is `src/games/<id>/Game.tsx`, with the puzzle's logic and its tests
beside it, and a line in `src/games/registry.ts`. Puzzles get their random
numbers from `rngFor` in `src/lib/daily.ts`, which gives everyone the same ones
on the same day.

A push to `main` deploys the site to GitHub Pages.

## Licence

[MIT](LICENSE). [NOTICE](NOTICE) lists what comes from elsewhere, including word
lists under CC BY-SA 4.0.
