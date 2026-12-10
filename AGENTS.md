# Repository guide

## Ownership

This package owns client error normalization, deduplication, reporting, and reporting-rate limits. Retrying financial commands, changing operation state, and deciding business outcomes belong to application workflows.

## Source map and contracts

`src/pipeline.ts` is the public entry point and `src/` contains package behavior. `package.json` and its exports define the public contract; `docs/` and `scripts/` contain API and package checks. Preserve transport-independent error semantics and avoid turning reporting into command retry logic.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.33.0` from the package metadata. Existing checks include `pnpm run format:check`, `pnpm run lint`, `pnpm run typecheck`, `pnpm run test:run`, `pnpm run build`, `pnpm run docs:check`, `pnpm run package:lint`, and `pnpm run content:check`. Do not run `format:write` or install dependencies.
