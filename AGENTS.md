# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

`robinhood-chain-erc8056` is the source of the npm package `erc8056`: a Solidity reference implementation plus an exact-bigint TypeScript library for ERC-8056 (`uiMultiplier()`, a Draft ERC titled "Scaled UI Amount Extension for ERC-20 Tokens"), the corporate-actions standard used by Stock Tokens on Robinhood Chain (mainnet chain ID 4663). The package reads; it never writes transactions.

- npm: `erc8056` (the repository name differs from the package name). `viem` is a peer dependency; `hoodchain` is a dev-only dependency used by the examples and `scripts/verify-onchain.mjs`.
- Docs site: https://nirholas.github.io/robinhood-chain-erc8056/ (GitHub Pages from `main:/docs`)
- Source: https://github.com/nirholas/robinhood-chain-erc8056
- License: proprietary, all rights reserved (see `LICENSE`)

## Repository layout

- `src/index.ts`: public exports. `src/math/` is the fixed-point core (`mulDiv`, `rescale`, share and token conversions, price types). `src/read.ts` is the on-chain readers (`readUiMultiplier`, `readMultiplierState`, `readScheduledAction`, `readShareEquivalent`). `src/abi/` holds the ABI fragments and selectors. `src/format.ts` is display-only and lossy, kept apart from the math. `src/types.ts` and `src/errors.ts` hold the branded types and errors.
- `contracts/`: `IERC8056.sol`, abstract `ERC8056.sol`, deployable example `ERC8056StockToken.sol`.
- `tests/`: vitest suites (`math`, `format`, `abi`, `read`). `test/ERC8056.t.sol`: Foundry unit and fuzz suite.
- `scripts/build-contracts.mjs`: compiles `contracts/` with the `solc` npm package into `artifacts/` (gitignored). `scripts/verify-onchain.mjs`: live mainnet invariant check, imports the built `dist/`.
- `examples/`: `portfolio.ts` and `pricing.ts`, run with `tsx` against live mainnet.
- `docs/`: the static Pages site. `INTEGRATION.md`: checklist for wiring the package into a product.
- `plugins/erc8056/` and `.claude-plugin/`: Claude Code plugin packaging.
- `lib/forge-std`: git submodule, needed only for the Foundry suite.

## Setup and commands

```bash
npm ci
```

| Task | Command |
|---|---|
| build (esm, cjs, dts) | `npm run build` |
| typecheck | `npm run typecheck` |
| compile contracts with solc 0.8.30 | `npm run build:contracts` |
| test (compiles contracts, then vitest) | `npm test` |
| Foundry suite (needs `forge` and `git submodule update --init`) | `npm run test:sol` |
| live check of all canonical Stock Tokens (builds first) | `npm run verify:onchain` |
| examples | `npm run example:portfolio`, `npm run example:pricing` |

There is no lint script. Run `npm run typecheck` and `npm test` before you consider a change finished; run `npm run test:sol` too when you touch `contracts/`. `tests/abi.test.ts` compares `src/abi/` against the real compiler output, so a Solidity interface change must be mirrored in the TypeScript ABI.

## Rules specific to this package

- A Chainlink answer is already multiplier-adjusted: divide it by the multiplier for a share price, never multiply. `positionValue` takes a raw balance and a `TokenPrice` only.
- Share-equivalent quantity is `balance * uiMultiplier / 1e18`, truncating. All money and quantity math is `bigint`. Floats appear only in `src/format.ts`, and never feed back into the math.
- `readUiMultiplier` resolves a contract without `uiMultiplier()` to `1e18`, but must propagate transport failures. Do not widen the "missing function" check.
- Do not add transaction-writing helpers; applying a corporate action belongs to the token issuer.
- Do not add a runtime dependency; the package ships with `viem` as its only peer.

## Conventions

- TypeScript runs in strict mode; do not loosen `tsconfig.json` to make an error go away.
- `.env` files are gitignored; never commit credentials.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit. Live numbers quoted in the README and docs (token counts, multipliers) come from `npm run verify:onchain` and carry a date.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/robinhood-chain-erc8056/issues
- Questions and ideas: https://github.com/nirholas/robinhood-chain-erc8056/discussions
- Security issues: report privately at https://github.com/nirholas/robinhood-chain-erc8056/security/advisories/new, never in a public issue.
