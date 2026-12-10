# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

A Uniswap v4 hook (Solidity, Foundry) that charges the swap which unwinds a block's own price move, the closing leg of a sandwich, by raising the pool's LP fee for it. No oracle, keeper or address tracking. Unaudited.

- Homepage: https://block-reversal.pages.dev
- Source: https://github.com/nirholas/block-reversal
- Primary language: Solidity
- License: Apache License 2.0 (see the LICENSE file)

## Repository layout

- `src/hooks/BlockReversalHook.sol`: the hook. `src/base/ForgeFeeHook.sol`: override-fee base with metadata. `src/base/PoolConfigurable.sol`: per-pool terms fixed before the pool exists. `src/libraries/FeeMath.sol`: the saturating curve.
- `test/`: `BlockReversalHook.t.sol` (18 tests, including fuzz), `utils/ForgeTest.sol`.
- `script/Deploy.s.sol`: mines the CREATE2 salt and deploys (constructor takes only the `PoolManager`). `script/DeployLocal.s.sol`: local demo deploy.
- `web/`: the site source. `node web/build.mjs` writes `web/dist`.
- `docs/`: deploying and integrating notes. `hook.json`: the manifest `specURI()` points at.
- `lib/`: git submodules. Clone with `--recurse-submodules`.

## Setup

```bash
git clone --recurse-submodules https://github.com/nirholas/block-reversal
cd block-reversal
```

No npm install is needed. Foundry is required for the contracts; Node is only used for `node web/build.mjs`.

## Commands

| Task | Command |
|---|---|
| build contracts | `forge build` |
| test (18 tests) | `forge test` |
| build the site | `node web/build.mjs` |

Run `forge test` before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of skipping it.

## Hook rules

- The callbacks are `afterInitialize` and `beforeSwap`, fixed by the low 14 bits of the hook's address (mask `0x1080`). Changing `getHookPermissions()` changes the salt that must be mined.
- The fee is an override LP fee paid to liquidity providers. The hook holds no funds, so keep it that way and do not describe it as custodial.
- Per-pool terms are fixed before the pool exists. Do not add a way to change them afterwards.
- It is unaudited. Do not call it audited or production-ready.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/block-reversal/issues
- Questions and ideas: https://github.com/nirholas/block-reversal/discussions
- Security issues: report privately at https://github.com/nirholas/block-reversal/security/advisories/new, never in a public issue.
