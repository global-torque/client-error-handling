# Repository guide

## Ownership

This package owns client error normalization, deduplication, reporting, and reporting-rate limits. Retrying financial commands, changing operation state, and deciding business outcomes belong to application workflows.

## Applicable skills

Before planning, implementation, testing, or review of relevant work, load and apply `open-source-quality-steward` in your own session for reusable package or public API work.

## Source map and contracts

`src/index.ts` is the package-root entry and maps to `dist/index.js`; `src/pipeline.ts` is the feature module exposed through the `./pipeline` subpath. `src/` contains package behavior, and `package.json` defines the public contract. `docs/` and `scripts/` contain API and package checks. Preserve transport-independent error semantics and avoid turning reporting into command retry logic.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.33.0` from the package metadata. Existing checks include `pnpm run format:check`, `pnpm run lint`, `pnpm run typecheck`, `pnpm run test:run`, `pnpm run build`, `pnpm run docs:check`, `pnpm run package:lint`, and `pnpm run content:check`. Do not run `format:write` or install dependencies.

## Agent responsibilities

Resolve agents and skills by ID through OpenCode discovery. Read references relative to the loaded skill's base directory.

| Step or responsibility                                | Agent source                        |
| ----------------------------------------------------- | ----------------------------------- |
| Primary-owned steps and decisions                     | `primary`: [AGENTS.md](./AGENTS.md) |
| Research report required before complexity assessment | `scout`                             |
| Approved review remediation                           | `fixer`                             |
| Specialist review (optional)                          | `review`                            |
| Independent report synthesis                          | `review-consensus`                  |
| Repository verifications                              | `ts_vue_check`                      |
| Execute required checks                               | `ts_vue_check`                      |
| Review-fix verification only                          | `verify`                            |
| Test-value review                                     | `test-value-review`                 |
