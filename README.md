# BlockReversal

BlockReversal is a Uniswap v4 hook (Solidity, Foundry) that raises the LP fee on a swap when that swap pushes the pool's price back toward where the current block opened, which is the closing leg of a sandwich. It records the pool's tick at the start of each block, measures how far the price has travelled since, and charges the unwinding swap more the more of that move it undoes. It never looks at who is trading. **Unaudited.**

- **Site:** https://block-reversal.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/BlockReversalHook.sol`](src/hooks/BlockReversalHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
|---|---|
| Callbacks | `afterInitialize` and `beforeSwap` (address mask `0x1080`). |
| `afterInitialize` | Reverts with `PoolNotConfigured` if the pool has no configuration, otherwise records the starting tick as the first block's opening. |
| `beforeSwap` | Prices the swap with an override LP fee: `baseFee` plus a surcharge that is zero unless the swap unwinds the block's move past `thresholdTicks`. Emits `Priced` for every swap. |
| Surcharge | `maxSurcharge * beyond / (beyond + halfPointTicks)`, where `beyond` is the block's furthest move from its opening minus `thresholdTicks`. Half the cap at `halfPointTicks`, never above the cap. |
| Who pays | Only a swap in the direction that moves the price back toward the opening. The swap that makes the move, and a swap continuing it, pay `baseFee`. |
| Where the fee goes | It is the pool's LP fee, paid to in-range liquidity. The hook returns no swap delta and holds no funds. |
| Pool requirement | The pool key's fee must be `LPFeeLibrary.DYNAMIC_FEE_FLAG`. |
| Admin | No owner, no pause switch, no upgrade path. Terms are fixed per pool before it exists. |

## How it works

Anti-sandwich designs almost all try to identify the attacker: track an address, require a bond, tax a trader who reverses direction. Every one of them is defeated by a second EOA, which costs a bot nothing. Identity is the wrong thing to look at, because a sandwich is not a property of who is trading.

It is a property of the price path. A sandwich has a shape: within one block, the price moves away from where the block opened and then comes back. The profitable leg is always the one that comes back, because that is where the position is closed.

This hook never asks who is trading. It records where the price stood when the block opened, watches how far it has travelled since, and prices any swap that moves it back toward the opening more expensively the more of that move it is unwinding. The victim is not charged: their swap is the one that moves the price away.

Nor is the attacker's opening leg. Only the close pays, which is the leg that has something to pay with. The same charge lands on an honest trader who happens to trade against the block's direction, and that is not a flaw to apologise for.

Such a trader is buying at a price that an earlier trade in the same block improved for them, at the expense of the liquidity providers who supplied it. Returning part of that improvement to those providers is the correct answer whether the trader meant to sandwich anybody or not. The fee is an LP fee, so that is exactly where it goes.

Nothing here needs an oracle, an auction, a keeper, a bond, a private mempool, or a way to tell one address from another. It reads the pool's own tick against where the block opened, and that is all.

## Prior art

Sandwich-resistant AMM designs reorder or batch within a block. Encrypted mempools (Shutter, SUAVE) hide the order. Auction-based capture (am-AMM, MEV-Share, Diamond) sells or reclaims the backrun. Volatility-indexed dynamic fees raise the fee for everybody when the pool is moving. Pricing an individual swap by how much of the current block's own price move it is unwinding, so the closing leg pays and the victim does not, with no identity and no auction, is the contribution here.

## Where it does not help

An honest trader who trades against the block's direction pays the surcharge too. That is deliberate and it is the real cost: the mechanism cannot distinguish a sandwich close from an ordinary trade in the same direction, because at the level it observes them they are the same event. It also does nothing about a sandwich split across two blocks, which is a different and much riskier attack for the attacker to run. And a pool with a large `thresholdTicks` is protected only against sandwiches big enough to cross it, while a small one charges ordinary two-way flow more often; that trade is the pool's to make.

## Using it

Uniswap v4 removed `hookData` from `initialize`, so per-pool parameters arrive out of band. Fix them for a pool key whose pool does not exist yet, then initialize. Nobody can change them afterwards, including you. Anyone may configure a key that has no pool yet, so configure and initialize in the same transaction or pick a different `tickSpacing` if someone configured it first.

```solidity
// Deployed at a CREATE2 address whose low bits are 0x1080 (script/Deploy.s.sol mines the salt).
BlockReversalHook hook = new BlockReversalHook{salt: salt}(poolManager);

PoolKey memory key = PoolKey(currency0, currency1, LPFeeLibrary.DYNAMIC_FEE_FLAG, 60, IHooks(address(hook)));

hook.configure(
    key,
    BlockReversalHook.Config({
        baseFee: 500,         // 0.05% on every swap
        maxSurcharge: 9_500,  // up to 1.00% in total on an unwinding swap
        thresholdTicks: 20,   // ignore block moves of 20 ticks or less
        halfPointTicks: 60    // half the cap at 60 ticks past the threshold
    })
);

poolManager.initialize(key, startingSqrtPriceX96);

hook.quoteFee(key, true);   // the fee a swap selling currency0 would pay right now
```

The values above are the ones the test suite uses (`test/BlockReversalHook.t.sol`). Pick your own.

### Parameters

| Parameter | Type | Units | Limits |
| --- | --- | --- | --- |
| `baseFee` | `uint24` | hundredths of a bip (`3000` = 0.30%) | `baseFee + maxSurcharge` at most 1,000,000, else `FeeTooLarge` |
| `maxSurcharge` | `uint24` | hundredths of a bip | same sum |
| `thresholdTicks` | `int24` | ticks | above zero, else `InvalidThreshold` |
| `halfPointTicks` | `int24` | ticks | above zero, else `InvalidThreshold` |

`quoteFee(key, zeroForOne)` returns the fee a swap in that direction would be charged at this moment, using the same computation as the swap. A fee written by an override hook is never stored on the pool, so the `Priced(id, zeroForOne, movedTicks, fee)` event is the durable record of what each swap paid. Its `movedTicks` is the block's furthest excursion from the opening so far.

## What it reverts with

| Error | Meaning |
| --- | --- |
| `FeeTooLarge()` | A surcharge cannot push the total past the protocol's own ceiling on an LP fee. |
| `InvalidThreshold()` | A threshold or half point of zero would make the surcharge fire on any move at all. |
| `NotDynamicFee()` | The hook was attempted to be initialized with a non-dynamic fee. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |
| `SafeCastOverflowedIntToUint(int256)` | An int value doesn't fit in a uint of `bits` size. |
| `SafeCastOverflowedUintDowncast(uint8,uint256)` | Value doesn't fit in a uint of `bits` size. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 2 of the fourteen:

- `afterInitialize`
- `beforeSwap`

Mask: `0x1080`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # BlockReversal
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # mev, anti-sandwich, dynamic-fee, oracle-free, no-admin
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/block-reversal
cd block-reversal
forge build
forge test
```

Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage). Tested with Foundry 1.10.1.

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs `PRIVATE_KEY` in the environment and a funded deployer on the target chain. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** Tested against a real `PoolManager` with 18 tests (including fuzz tests that a swap continuing the block's move is never surcharged and that the fee stays between `baseFee` and `baseFee + maxSurcharge`). No third party has reviewed it. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

## FAQ

### What does BlockReversal do?

It prices each swap by how much of the current block's price move that swap is undoing. A swap that pushes the pool's price back toward where the block opened pays `baseFee` plus a surcharge. Every other swap pays `baseFee`.

### How does it recognise a sandwich?

It does not identify anyone. A sandwich moves the price away from the block's opening and then back, and the leg that comes back is the one that closes the attacker's position. The hook records the pool's tick at the first swap of each block and charges the leg that returns toward it. The victim's swap and the attacker's opening leg both move the price away, so they pay `baseFee`.

### How large is the surcharge?

`maxSurcharge * beyond / (beyond + halfPointTicks)`, where `beyond` is the furthest the price has moved from the block's opening this block, minus `thresholdTicks`. It is zero while the move is within the threshold, half of `maxSurcharge` at `halfPointTicks` past it, and never above `maxSurcharge`. `quoteFee(key, zeroForOne)` shows the fee right now.

### Does an honest trader ever pay the surcharge?

Yes. A trader who trades against the block's direction pays it too, because at the level the hook observes, that swap and a sandwich close are the same event. The contract documents this as the real cost. The surcharge is an LP fee, so it goes to liquidity providers.

### What does it not protect against?

A sandwich split across two blocks (the state resets each block, and a test pins this). A pool with a large `thresholdTicks` is protected only against sandwiches big enough to cross it, while a small one charges ordinary two-way flow more often. It is not an audited product: see the status section.

### Who gets the fee, and does the hook hold funds?

The fee is the pool's LP fee, paid to in-range liquidity. The hook returns a zero swap delta and keeps no balance, so there is nothing in it to withdraw and no admin to withdraw it.

### How do I set it up on a pool?

Deploy the hook (the constructor takes only the `PoolManager`), call `configure(key, Config)` for a key whose pool does not exist yet, then `poolManager.initialize`. The key's fee must be `LPFeeLibrary.DYNAMIC_FEE_FLAG`, otherwise the hook rejects the pool with `NotDynamicFee`. Initializing a pool that was never configured is rejected with `PoolNotConfigured`.

### Can the terms be changed after the pool exists?

No. `configure` reverts with `PoolAlreadyInitialized` once the pool exists, and there is no owner.

### Is it audited?

No. Nobody outside this repository has reviewed it. Read the contract and `test/BlockReversalHook.t.sol` before putting money behind it.

<!-- three.ws:growth -->
## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/block-reversal/issues) or [start a discussion](https://github.com/nirholas/block-reversal/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
