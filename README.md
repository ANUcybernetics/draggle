# Draggle

[Draggle](https://anucybernetics.github.io/draggle/) has four puzzles a day that
you solve by dragging. Everyone gets the same ones.

- **Ladder**: change one letter at a time to find the hidden word in six steps
- **Braid**: slide, twist and cancel crossings until the braid has as few as
  possible
- **Algebra**: drag terms around the equation until x stands alone
- **Tiling**: flip dominoes until the floor matches the plan

## Development

Draggle is a static [Astro](https://astro.build) site, and each game is a React
component built on
[Dragology](https://github.com/declarative-dragging/dragology).

```sh
mise install
mise exec -- pnpm install
mise exec -- pnpm dev          # http://localhost:4321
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
