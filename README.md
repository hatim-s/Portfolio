# Hatim Shakir — Event Recorder

A cinematic, evidence-led portfolio for Hatim Shakir. The interface treats engineering work as recorded signal: a live Canvas event chamber, authenticated GitHub activity, an ownership map for UnifyApps, and public/private projects ordered newest first.

## Run locally

```bash
bun install
bun run dev
```

Production checks:

```bash
bun run build
bun run lint
```

## Design system

- `PRODUCT.md` records the audience, evidence boundary, and product principles.
- `DESIGN.md` records the visual system and reusable component rules.
- `.impeccable/` contains the Impeccable surface brief, concept evidence, and review artifacts.

The focal chamber is code-native Canvas 2D, pauses when off-screen, and preserves a static composition when reduced motion is requested.

## Named localhost

Start the local Portless proxy with `portless proxy start --unprivileged`. Register each alias once.

Run `portless alias preview.portfolio 4610`, then `bun run build && bun run preview`. Open [http://preview.portfolio.localhost](http://preview.portfolio.localhost).

Run `portless alias portfolio 4510`, then `bun run dev`. Open [http://portfolio.localhost](http://portfolio.localhost).
