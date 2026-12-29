---
title: "SmartDCA"
description: "Pooled monthly dollar-cost averaging from a stable into an asset, with the waiting stable earning yield."
---
## SmartDCA

SmartDCA runs dollar-cost averaging plans from a stable into an asset on BNB Chain. A user deposits once and picks how many monthly buys to make. Until each buy, the deposit earns interest in the pair's stable source; once a month a keeper buys for every plan of a pair at once, and the asset bought is supplied to the pair's asset source, where it keeps earning until the user takes it out. The product overview is in [What's New: Smart DCA](/whats-new/smart-dca).

> **Version scope:** This reference follows the [`venus-periphery` v1.6.1 release](https://github.com/VenusProtocol/venus-periphery/tree/v1.6.1/contracts/SmartDCA) (from [venus-periphery#114](https://github.com/VenusProtocol/venus-periphery/pull/114)), audited by [Sherlock](https://github.com/VenusProtocol/venus-periphery/blob/v1.6.1/audits/SmartDCA_Sherlock_20261224.pdf) and [Certora](https://github.com/VenusProtocol/venus-periphery/blob/v1.6.1/audits/SmartDCA_Certora_20261126.pdf). SmartDCA is live on BNB Chain since [VIP-687](https://app.venus.io/#/governance/proposal/687?chainId=56); its addresses are in [Deployed Contracts](/deployed-contracts/periphery).

### Overview

How one month runs for one pair:

1. **Lock.** On the 15th at 00:00 UTC+8 the pair's round locks. Plans in it cannot top up or cancel until it settles, and new plans join next month's round instead.
2. **`startRound`.** A keeper redeems the round's stable from the yield source and sends the fee to the Reserve. The fee is a share of the interest only, never of principal.
3. **`swapRoundPart`.** The keeper swaps that stable for the asset through [SwapHelper](/technical-reference/reference-periphery/swap-helper), in as many swaps as it likes and of the size it picks, on routes built and signed by the Venus swap API. Each swap must return at least the keeper's quote less `maxSlippageBps`, and that minimum can be at most `maxOracleDeviationBps` below the oracle value.
4. **`settleRound`.** Once all the stable is sold, the asset bought is supplied to its yield source and the round closes.

If the keeper or the Venus swap API is down, `forceBuy` lets an ACM-authorized account fill the round from 24 hours after its lock time.

SmartDCA never borrows and never enables a market as collateral, so nothing it holds can be liquidated.

### Terms

| Term      | Meaning                                                                                                                                                       |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stable    | The token a plan pays with, for example USDT, USDC or U                                                                                                        |
| Asset     | The token a plan buys, for example BTCB, ETH or WBNB                                                                                                           |
| Pair      | One stable and one asset. Each pair has its own rounds and its own yield source for each side                                                                  |
| Round     | One monthly buy of a pair. Round `r` is month `anchorMonth + r` and locks on the 15th of that month at 00:00 UTC+8                                            |
| Schedule  | The buys a plan has left. A top up restarts the schedule over the buys left                                                                                    |
| Reserve   | The address that receives fees and XVS rewards; the Venus Treasury (`VTreasury`) in the deployment script                                                     |

### Accounting

Every amount in SmartDCA is one of four kinds:

| Kind         | Example names                       | Meaning                                                                                                              |
| ------------ | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Token amount | `stableAmount`, `assetAmount`       | Wei of a token                                                                                                       |
| Source share | `sharesHeld`                        | What SmartDCA holds in a yield source: Liquidity Hub shares or Core vTokens                                          |
| Unit         | `stableUnits`, `assetUnits`         | A plan's claim on SmartDCA's shares of one pair side. Interest raises the value of a unit, never the number of units |
| Principal    | `principalPerBuy`, `roundPrincipal` | Stable a plan deposited for one buy. The fee is only taken on what a buy redeems above its principal                 |

Each pair side keeps its own `YieldSource` record, so two pairs with the same stable can use different sources. One unit is backed by `sharesHeld / unitsIssued` shares of that source. `sharesHeld` is counted in storage, so tokens sent to SmartDCA directly do not change any plan's value.

**No round or plan call loops over plans.** Every plan sells the same number of stable units in each of its buys, so a pair only stores the totals of its next round (`roundStableUnits`, `roundPrincipal`). A plan that starts or ends in a later round is added to or removed from those totals when the round before it settles, through that round's `stableUnitsJoining` and `stableUnitsEnding`. `transferPlan` is the one call that walks a list: the owner's plan ids.

**Asset is credited through two indexes.** Settling a round adds to the pair's `assetPerUnitIndex` (asset units per stable unit sold) and `assetPerPrincipalIndex` (asset units per wei of principal), both scaled by `1e36`. With fee rate $$e$$, a plan's share of the round's net stable is

$$
\text{stableUnitsPerBuy} \times \frac{\text{stableRedeemed}}{\text{roundStableUnits}} \times (1 - e) + \text{principalPerBuy} \times e
$$

where $$e$$ is the rate the round charged (`Round.feeRateBps` / 10,000), 0 when the round redeemed no more than its principal; `stableRedeemed` is the stable the round redeemed from its source; and `roundStableUnits` is the stable units the round sold. So when the round charges a fee, each plan's share is reduced by $$e$$ times its own interest, which can be negative for a plan whose stable lost value; a round that redeemed no more than its principal charges no plan. A plan's asset units are its units per buy times the growth of the first index over its settled rounds, plus its principal per buy times the growth of the second. Fees, index steps and bought amounts round down: a fee never takes more than its rate, and plans are never credited more asset than a round bought.

### Round calendar

All pairs share one calendar. `roundStart(r)` is the 15th of month `anchorMonth + r` at 00:00 UTC+8, which is the 14th at 16:00 UTC. `anchorMonth` is set once in `initialize` to the month of the latest 15th already passed, so every round after round 0 is in the future at deployment.

A round's dates never move. Rounds run one after another per pair: if a round is still running past the next 15th (an overrun), the next round can start as soon as it settles, and a plan created meanwhile joins the round after the running one. A round with nothing to buy settles with every amount 0, on the next call that touches the pair (`syncPair`, `startRound`, `createPlan` and others).

### Access

| Caller                      | Functions                                                                                                  |
| --------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Plan owner                  | `topUpPlan`, `withdrawBought`, `cancelPlan`, `claimPlan`, `transferPlan`                                    |
| Anyone                      | `createPlan` (for any `owner`), `syncPair`, `claimRewards`, views                                          |
| Keepers (`isKeeper`)        | `startRound`, `swapRoundPart`, `settleRound`, from the round's lock time                                   |
| Access Control Manager      | `forceBuy`, `addPair` and every setter except the owner-only `setAccessControlManager`, `pause`, `unpause`, `sweepToken` (see [Permissions at launch](#permissions-at-launch)) |
| Owner (Normal Timelock)     | `setAccessControlManager`, `transferOwnership`; the new owner then calls `acceptOwnership`                 |

The keeper list is a plain allowlist set with `setKeeper`, not an ACM role. The deployment script puts SmartDCA behind a transparent proxy owned by `DefaultProxyAdmin`, initializes it with the Access Control Manager, the Reserve (the Venus Treasury) and SwapHelper, and makes the Normal Timelock its pending owner. [VIP-687](https://app.venus.io/#/governance/proposal/687?chainId=56) accepted ownership, granted the ACM permissions, and set the keeper, the allowed router and the pairs.

#### Permissions at launch

[VIP-687](https://app.venus.io/#/governance/proposal/687?chainId=56) granted the ACM-checked functions as follows:

| Account | Functions |
| ------- | --------- |
| Normal Timelock | Every ACM-checked function except `forceBuy` (18): `addPair`, `setYieldSource`, `setPairEnabled`, `setPairPaused`, `setMinAmountPerBuy`, `setBuyBounds`, `setMaxSlippage`, `setMaxOracleDeviation`, `setForceBuyMaxDeviation`, `setFeeRate`, `setKeeper`, `setAllowedRouter`, `sweepToken`, `pause`, `unpause`, `setSwapHelper`, `setMaxFeeRate`, `setReserve` |
| Guardian ([`0x1C2C…AA6B`](https://bscscan.com/address/0x1C2CAc6ec528c20800B2fe734820D87b581eAA6B)) | The same as the Normal Timelock without `setSwapHelper`, `setMaxFeeRate` and `setReserve`, plus `forceBuy` (16) |
| Liquidity Hub Operator ([`0x83f4…6a7A`](https://bscscan.com/address/0x83f426233B358A36953F6951161E76FB7c866a7A)) | `forceBuy`, `setFeeRate`, `setMaxSlippage` |
| 1-signature pauser ([`0xCCa5…2948`](https://bscscan.com/address/0xCCa5a587eBDBe80f23c8610F2e53B03158e62948)) | `pause`, `setPairPaused` (which also resumes a pair, so the pauser can unpause a single pair but not the global `pause`) |

`forceBuy` is not granted to the Normal Timelock: a timelock call is public once queued, so a fill at a known price could be front-run. The keeper is [`0xe962…5B07`](https://bscscan.com/address/0xe9621B9837A0Ff1333db579d5385Fdde88385B07), and the only allowed router is the PancakeSwap aggregator [`0x2f68…cfF7`](https://bscscan.com/address/0x2f68417A18dA681589F4eA64B9Cc9839209acfF7).

### Parameters

| Parameter                 | At launch     | Bound                             | Setter                       |
| ------------------------- | ------------- | --------------------------------- | ---------------------------- |
| `feeRateBps`              | 0             | Up to `maxFeeRateBps`             | `setFeeRate`                 |
| `maxFeeRateBps`           | 2,000 (20%)   | Up to 10,000, not below the fee rate | `setMaxFeeRate`           |
| `maxSlippageBps`          | 10 (0.1%)     | Up to `MAX_SLIPPAGE_BPS` (1%)     | `setMaxSlippage`             |
| `maxOracleDeviationBps`   | 100 (1%)      | Up to 10,000; 10,000 turns the check off | `setMaxOracleDeviation` |
| `forceBuyMaxDeviationBps` | 10 (0.1%)     | Up to `MAX_SLIPPAGE_BPS` (1%)     | `setForceBuyMaxDeviation`    |
| `minBuys`, `maxBuys`      | 2, 60         | `minBuys` above 0 and at most `maxBuys`, `maxBuys` up to `MAX_BUYS` (120) | `setBuyBounds` |
| `minAmountPerBuy[stable]` | 10 tokens for USDT, USDC and U | Above 0; must be set before the stable's first pair | `setMinAmountPerBuy` |
| `reserve`                 | Venus Treasury | Non-zero                         | `setReserve`                 |
| `swapHelper`              | [SwapHelper](/technical-reference/reference-periphery/swap-helper) | Non-zero | `setSwapHelper`              |

The fee rate, slippage, oracle band, `forceBuy` band and buy bounds at launch are the values `initialize` set; [VIP-687](https://app.venus.io/#/governance/proposal/687?chainId=56) set the fee rate and the oracle band again to the same values, and set `minAmountPerBuy`. `FALLBACK_DELAY` is a constant of 24 hours.

#### Pairs at launch

| Pair id | Stable | Stable source | Asset | Asset source |
| ------- | ------ | ------------- | ----- | ------------ |
| 1 | USDT | vhUSDT (Hub) | BTCB | vBTC (Core) |
| 2 | USDT | vhUSDT (Hub) | ETH | vETH (Core) |
| 3 | USDT | vhUSDT (Hub) | WBNB | vWBNB (Core) |
| 4 | USDC | vhUSDC (Hub) | BTCB | vBTC (Core) |
| 5 | USDC | vhUSDC (Hub) | ETH | vETH (Core) |
| 6 | USDC | vhUSDC (Hub) | WBNB | vWBNB (Core) |
| 7 | U | vhU (Hub) | BTCB | vBTC (Core) |
| 8 | U | vhU (Hub) | ETH | vETH (Core) |
| 9 | U | vhU (Hub) | WBNB | vWBNB (Core) |

### Inheritance

- `AccessControlledV8`: privileged functions are checked against the Access Control Manager
- `PausableUpgradeable`: `pause` and `unpause` for every pair at once
- `ReentrancyGuardUpgradeable`: every plan and round call except `transferPlan`, which makes no external call, is `nonReentrant`

SmartDCA links the external library `SmartDCAAdminLib` (source checks, yield-source moves, keeper swaps and `forceBuy` fills) to stay under the EIP-170 size limit. `SmartDCAMath` holds the round dates, the fee and the index math.

### Constants and immutables

| Name               | Value or type                 | Description                                                         |
| ------------------ | ----------------------------- | ------------------------------------------------------------------- |
| `MAX_SLIPPAGE_BPS` | 100                           | Highest `maxSlippageBps` or `forceBuyMaxDeviationBps` (1%)         |
| `MAX_BUYS`         | 120                           | Most buys a plan can have (10 years of monthly buys)                |
| `FALLBACK_DELAY`   | 24 hours                      | Time after a round's lock before `forceBuy` can run it              |
| `COMPTROLLER`      | `IComptroller`                | Core Pool Comptroller; Core yield sources must be listed in it      |
| `HUB_REGISTRY`     | `IHubRegistry`                | Liquidity Hub registry; Hub yield sources must be registered in it |
| `ORACLE`           | `ResilientOracleInterface`    | Prices both tokens of every pair                                    |

## Solidity API

### Plan functions

Every plan function reverts with `Pausable: paused` while SmartDCA is paused. A function that deposits into or redeems from a yield source also reverts with that source's error (`SourceCallFailed`, a Comptroller message or the Hub's error) when the source refuses. `toCore` covers only the asset side: a cancel still reverts if the stable source cannot redeem.

#### createPlan

Deposits `amount` of the pair's stable and starts a plan of `buys` monthly buys, owned by `owner`.

```solidity
function createPlan(uint32 pairId, uint256 amount, uint8 buys, address owner) external returns (uint256 planId)
```

The caller pays and must first `approve` SmartDCA for `amount` of the stable. `owner` can be another address, so a contract can open a plan for a user. The stable received is counted as a balance change and deposited into the pair's stable source; the plan holds units of it, split evenly over its buys (rounded down). Each buy sells the same number of units, so a buy's stable amount grows with the interest earned while waiting.

The plan's first round is the pair's next round when called before that round's lock time, and the round after it from the lock time on.

##### Errors

- `ZeroAddress` if `owner` is the zero address
- `UnknownPair`, `PairDisabled` or `PairPaused` for the pair
- `InvalidBuys` if `buys` is outside `minBuys` to `maxBuys`
- `DepositTooSmall` if the stable received is under `minAmountPerBuy` times `buys`, or too small to sell one unit per buy

##### Events

`RoundSettled` for each empty round it settles first, `RoundLocked` on the first call of a locked round, then `PlanCreated`.

---

#### topUpPlan

Adds `amount` of stable to a plan and spreads everything still waiting over the buys left.

```solidity
function topUpPlan(uint256 planId, uint256 amount) external
```

Only the owner can call, after approving SmartDCA for `amount`. The schedule restarts: what was bought so far is kept aside (`assetUnitsCarried`), and the stable still waiting plus the new deposit is split evenly over the buys left.

##### Errors

- `NotPlanOwner`, `PlanNotActive`
- `PlanInRunningRound` while the plan's buy is in the pair's next unsettled round and that round's lock time has passed
- `PlanMatured` if every buy has settled
- `PairDisabled` or `PairPaused`
- `DepositTooSmall` if the stable received is under `minAmountPerBuy` times the buys left

##### Events

`RoundSettled` for each empty round it settles first, then `PlanToppedUp`.

---

#### withdrawBought

Pays `receiver` `amount` of the asset bought so far, or all of it with `type(uint256).max`.

```solidity
function withdrawBought(uint256 planId, uint256 amount, bool toCore, address receiver) external
```

Allowed while the plan's round is running: a running round's buy only counts once it settles. A partial amount is converted to units rounded up, so `receiver` gets at least `amount` unless Core takes a redeem fee. With `toCore`, the asset is paid as the asset's Core vTokens worth at least `amount`, and no redeem fee applies. Use it when Core cannot redeem the asset, for example with too little cash or redeem paused. It still reverts while Core is paused or the vToken's TRANSFER action is paused.

##### Errors

- `NotPlanOwner`, `PlanNotActive`, `ZeroAddress`
- `ZeroAmount` if the plan has bought nothing or `amount` rounds to 0 units
- `WithdrawExceedsBought` if `amount` is more than the plan has bought
- `NotCoreSource` with `toCore` when the asset side is not in Core

##### Events

`BoughtWithdrawn`.

---

#### cancelPlan

Ends a plan. Pays `receiver` the stable still waiting, less the fee on its interest, and all bought asset.

```solidity
function cancelPlan(uint256 planId, bool toCore, address receiver) external
```

The fee is `feeRateBps` of what the waiting stable redeems above its principal, so a cancel never takes a fee from principal. With `toCore`, the bought asset is paid as the asset's Core vTokens. Without `toCore`, the whole cancel reverts when Core cannot redeem the asset, the stable too.

##### Errors

- `NotPlanOwner`, `PlanNotActive`, `ZeroAddress`
- `PlanInRunningRound` while the plan's buy is in the pair's next unsettled round and that round's lock time has passed
- `PlanMatured` if every buy has settled; claim it instead
- `NotCoreSource` with `toCore` when the asset side is not in Core and the plan has bought asset

##### Events

`RoundSettled` for each empty round it settles first, `CancelFeeCollected` when the fee is not zero, then `PlanCancelled`.

---

#### claimPlan

Pays `receiver` the asset of a plan whose buys have all settled, and closes it.

```solidity
function claimPlan(uint256 planId, bool toCore, address receiver) external
```

With `toCore`, `receiver` gets the asset's Core vTokens and keeps earning; collateral is not enabled for them. Up to `scheduleBuys - 1` stable units (`scheduleBuys` is the number of buys in the plan's current schedule, which a top-up restarts), left by rounding the per-buy amount down, are dropped here; each is worth about one share of the first source the stable side used.

##### Errors

- `NotPlanOwner`, `PlanNotActive`, `ZeroAddress`
- `PlanNotMatured` while the plan still has buys to settle
- `NotCoreSource` with `toCore` when the asset side is not in Core

##### Events

`RoundSettled` for each empty round it settles first, `RoundLocked` on the first call of a locked round, then `PlanClaimed`.

---

#### transferPlan

Gives an active plan to `newOwner`, who can then top it up, withdraw, cancel and claim it.

```solidity
function transferPlan(uint256 planId, address newOwner) external
```

Only the owner changes; no funds or round totals move, so it works during a lock too.

##### Errors

`NotPlanOwner`, `PlanNotActive`, `ZeroAddress`.

##### Events

`PlanTransferred`.

### Round functions

#### startRound

Starts the pair's next round: redeems its stable units from the yield source and sends the fee to the Reserve.

```solidity
function startRound(uint32 pairId) external
```

Keepers can call from the round's lock time. Rounds with nothing to buy are settled first; if the round after them is not locked yet, the call returns with nothing done. The fee rate is fixed for the round here.

##### Errors

- `UnknownPair` if no pair has this id
- `NotRoundCaller` if the caller is not a keeper
- `PairPaused`, or `RoundNotStarted` before the lock time
- `RoundAlreadyStarted` if the round already started
- `ZeroAmount` if the redeem returns nothing
- the Hub's `ERC4626: redeem more than max` when the round's stable is above the Hub's per-call cap (`maxWithdrawalSize`, 10,000,000 tokens on the launch Hubs): the whole round is redeemed in one call

##### Events

`RoundSettled` for each empty round it settles first, `RoundLocked` on the first call of a locked round, `RoundFeeCollected` when the fee is not zero, then `RoundStarted`.

---

#### swapRoundPart

Swaps `stableIn` of the running round's stable for the asset through SwapHelper.

```solidity
function swapRoundPart(uint32 pairId, uint256 stableIn, uint256 quotedOut, bytes calldata swapData) external
```

The keeper picks the size of each swap and how many swaps a round takes.

##### Parameters

| Name      | Type    | Description                                                                                                                                         |
| --------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| pairId    | uint32  | The pair                                                                                                                                            |
| stableIn  | uint256 | Stable amount to sell; above 0 and at most the round's `stableToSwap`                                                                              |
| quotedOut | uint256 | The keeper's quote for `stableIn` in the asset, with pool fees already taken; must not be 0                                                                |
| swapData  | bytes   | `SwapHelper.multicall` calldata built by the Venus swap API for `stableIn` and signed for SmartDCA as the caller. It must sell `stableIn` and send the asset to SmartDCA |

The swap's `minOut` is `quotedOut` less `maxSlippageBps`. Before the swap, `minOut` must be at most `maxOracleDeviationBps` below the oracle value of `stableIn`. The multicall may only contain `genericCall`, `approveMax` and `sweep`: every `genericCall` target and `approveMax` spender must be on `allowedRouters`, and every `sweep` must send the pair's stable or asset to SmartDCA. After the swap, all of `stableIn` must have been sold (no stable may come back to SmartDCA or stay in SwapHelper), and the asset received must be at least `minOut`.

A route that sweeps an intermediate token other than the pair's stable or asset is rejected, so such a route cannot be used for a keeper swap.

##### Errors

- `UnknownPair`, `NotRoundCaller`, `PairPaused`, `RoundNotStarted`, `StartRoundNotCalled`
- `ZeroAmount` or `ExceedsStableLeft` for `stableIn`, `ZeroAmount` for `quotedOut`
- `QuoteBelowOracle` if `minOut` is under the oracle floor
- `SwapCallNotAllowed` or `RouterNotAllowed` for the multicall
- `PartNotFullySwapped` if any of `stableIn` was not sold
- `SlippageExceeded` if less than `minOut` arrived
- SwapHelper's or the router's own error when the swap call reverts with a reason, else `SwapFailed`

##### Events

`RoundPartSwapped`.

---

#### settleRound

Settles the running round once all its stable is swapped: supplies what it bought to the pair's asset source and moves the pair's indexes, which credits every plan in the round.

```solidity
function settleRound(uint32 pairId) external
```

Reverts while the asset's source refuses the deposit, for example on a Core supply cap or a mint pause; the keeper retries until it goes through. Rounds with nothing to buy that are already past their lock time are settled right after.

##### Errors

`UnknownPair`, `NotRoundCaller`, `PairPaused`, `RoundNotStarted`, `StartRoundNotCalled`, and `StableLeft` while stable is left to swap. A refused deposit reverts with the source's own error. A Core supply cap or mint pause reverts with the Comptroller's message (`market supply cap reached`, `action is paused`). `SourceCallFailed` is for a vToken that returns a non-zero error code, and a Hub reverts with its own error.

##### Events

`RoundSettled`.

---

#### forceBuy

Buys part or all of the pair's running round from the caller without the keeper or the backend: the caller pays `assetIn` of the asset and takes `stableOut` of the round's stable. Starts the round if needed, and settles it once no stable is left.

```solidity
function forceBuy(uint32 pairId, uint256 stableOut, uint256 assetIn) external
```

Callable from `FALLBACK_DELAY` (24 hours) after the round's lock time until it settles. SmartDCA swaps nothing itself: how the caller gets the asset is up to it. The caller must first `approve` SmartDCA for `assetIn` of the asset. The asset received, counted as a balance change, must be at least the oracle value of `stableOut` less `forceBuyMaxDeviationBps`, rounded up; then `stableOut` is sent to the caller. A round can be filled over several calls, and the keeper can keep swapping the same round in between. `stableOut = 0` fills nothing: it starts the round if needed and settles it when no stable is left. If the settle fails, for example because the asset source refuses the deposit, the whole call reverts, including the fill.

##### Access Requirements

Controlled by the Access Control Manager.

##### Errors

- `RoundNotStarted` before 24 hours after the lock time, carrying the time it opens
- `UnknownPair`, `PairPaused`, `ExceedsStableLeft`, `SlippageExceeded`
- `ZeroAmount` if starting the round redeems nothing, or the Hub's per-call cap error as in `startRound`, since `forceBuy` starts the round the same way
- `StartRoundNotCalled` if no locked round is left once empty rounds are settled
- on the fill that settles the round, the asset source's deposit error (`SourceCallFailed`, a Comptroller message or the Hub's error)

##### Events

On the first call of a round, the events of `startRound`. Then `RoundPartSwapped`, and `RoundSettled` once no stable is left.

---

#### syncPair

Settles the pair's rounds with nothing to buy, and emits `RoundLocked` once the next round is locked. Callable by anyone, also while the pair is paused (not while SmartDCA is paused).

```solidity
function syncPair(uint32 pairId) external
```

##### Errors

`UnknownPair` if no pair has this id.

---

#### claimRewards

Claims XVS rewards on the given Core markets and sends them to the Reserve. Callable by anyone.

```solidity
function claimRewards(address[] calldata vTokens) external
```

### Admin functions

Every function here is controlled by the Access Control Manager.

| Function                                                                  | Description                                                                                                                                        |
| ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `addPair(stable, asset, stableKind, stableSource, assetKind, assetSource)` | Adds a pair with the yield source of each side. Both tokens need an oracle price and the stable a `minAmountPerBuy`. Its first round is the next to lock |
| `setYieldSource(pairId, side, kind, source)`                              | Moves one pair side to a new Hub or Core vToken in the same call; plans keep their units. A stable side holding shares cannot move from its next lock time until that round settles (`PairLocked`). Works while paused |
| `setPairEnabled(pairId, enabled)`                                         | Allows or stops new plans and top ups; running plans keep buying                                                                                   |
| `setPairPaused(pairId, paused)`                                           | Stops or resumes one pair's keeper calls (`startRound`, `swapRoundPart`, `settleRound`), `forceBuy`, new plans and top ups. Withdraw, cancel, claim, transfer and `syncPair` keep working                      |
| `pause()`, `unpause()`                                                    | Stops or resumes every plan and round call on every pair. Views, admin setters and `claimRewards` keep working                                    |
| `setKeeper(account, allowed)`                                             | Adds or removes a keeper                                                                                                                           |
| `setAllowedRouter(router, allowed)`                                       | Adds or removes a router keeper swaps may call or approve                                                                                          |
| `setSwapHelper(newSwapHelper)`                                            | Sets the SwapHelper keeper swaps go through. Safe mid round; routes are signed for one SwapHelper, so the keeper quotes for the new one from the next swap |
| `setFeeRate(newFeeRateBps)`                                               | Sets the fee on the interest part of each buy and cancel                                                                                           |
| `setMaxFeeRate(newMaxFeeRateBps)`                                         | Sets the fee cap                                                                                                                                   |
| `setMaxSlippage(newMaxSlippageBps)`                                       | Sets how far below the keeper's quote a swap can return                                                                                            |
| `setMaxOracleDeviation(newMaxOracleDeviationBps)`                          | Sets how far below the oracle value a keeper swap's `minOut` can be                                                                               |
| `setForceBuyMaxDeviation(newMaxDeviationBps)`                              | Sets how far below the oracle value a `forceBuy` caller can pay                                                                                   |
| `setMinAmountPerBuy(stable, newAmount)`                                    | Sets the least stable amount per buy for a stable                                                                                                  |
| `setBuyBounds(newMinBuys, newMaxBuys)`                                     | Sets the fewest and most buys a new plan can have; `newMinBuys` must be above 0 and at most `newMaxBuys`                                          |
| `setReserve(newReserve)`                                                  | Sets the address that receives fees and rewards                                                                                                    |
| `sweepToken(token, to)`                                                   | Sends `to` the balance of `token` not owed to plans or running rounds                                                                              |

### View functions

| Function                          | Returns                                                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `roundStart(round)`               | Lock time of a round: the 15th at 00:00 UTC+8 of month `anchorMonth + round`                                              |
| `nextLockTime(pairId)`            | Lock time of the round after the pair's last settled round. With empty rounds not settled yet it can be in the past       |
| `getPlanIds(owner)`               | Plan ids `owner` holds, including cancelled and claimed plans; a transfer changes their order                             |
| `pairs(pairId)`                   | The `Pair` record: tokens, `enabled`, `paused`, `lastSettledRound`, next round totals and indexes                         |
| `rounds(pairId, round)`           | The `Round` record: fee rate, amounts redeemed, swapped and bought, joining and ending totals, indexes after settlement   |
| `plans(planId)`                   | The `Plan` record                                                                                                         |
| `yieldSources(pairId, side)`      | The `YieldSource` record of one pair side: kind, address, `sharesHeld`, `unitsIssued`                                     |
| `pairIdByTokens(stable, asset)`   | The pair id of a stable and asset, 0 if none                                                                              |
| `isKeeper(account)`, `allowedRouters(router)` | Keeper and router allowlists                                                                                   |
| `pairCount()`, `lastPlanId()`     | Number of pairs, and the latest plan id                                                                                   |

For values shown to users, such as a plan's waiting stable, next buy and fee, use [SmartDCALens](/technical-reference/reference-periphery/smart-dca-lens).

### Events

| Event                                   | Emitted when                                                                                          |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `PlanCreated`                           | A plan is created                                                                                     |
| `PlanToppedUp`                          | A plan is topped up and its schedule restarts                                                         |
| `BoughtWithdrawn`                       | Bought asset is withdrawn from an active plan                                                         |
| `PlanCancelled`, `CancelFeeCollected`   | A plan is cancelled, and its fee is sent to the Reserve                                               |
| `PlanClaimed`                           | A matured plan is claimed                                                                             |
| `PlanTransferred`                       | A plan moves to a new owner                                                                           |
| `RoundLocked`                           | Once per round with plans, by the first `createPlan`, `claimPlan`, `startRound`, `forceBuy` or `syncPair` on the pair from the round's lock time |
| `RoundStarted`, `RoundFeeCollected`     | A round redeems its stable, and sends its fee to the Reserve                                          |
| `RoundPartSwapped`                      | Each swap of a round, by the keeper or by `forceBuy`                                                  |
| `RoundSettled`                          | A round settles; an empty round settles with every amount 0                                           |
| `RewardsClaimed`                        | XVS rewards are sent to the Reserve                                                                   |
| `PairAdded`, `PairEnabledUpdated`, `PairPausedUpdated`, `YieldSourceUpdated` | Pair configuration changes                                    |
| `FeeRateUpdated`, `MaxFeeRateUpdated`, `MaxSlippageUpdated`, `MaxOracleDeviationUpdated`, `ForceBuyMaxDeviationUpdated`, `MinAmountPerBuyUpdated`, `BuyBoundsUpdated` | Parameter changes |
| `KeeperUpdated`, `RouterAllowlisted`, `ReserveUpdated`, `SwapHelperUpdated`, `TokenSwept` | Admin changes                                   |
| `Paused`, `Unpaused`                    | SmartDCA is paused or unpaused for every pair                                                         |
| `NewAccessControlManager`, `OwnershipTransferStarted`, `OwnershipTransferred` | Inherited: the ACM or the owner changes                 |

Event fields are in [`ISmartDCA.sol`](https://github.com/VenusProtocol/venus-periphery/blob/v1.6.1/contracts/SmartDCA/ISmartDCA.sol).
