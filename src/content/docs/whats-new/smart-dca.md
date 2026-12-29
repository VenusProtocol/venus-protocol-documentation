---
title: "Smart DCA"
description: "Buy an asset with a stable in monthly instalments while the stable still waiting earns yield."
---

### Overview

**Smart DCA** buys an asset with a **stable** (a stablecoin such as USDT) in monthly instalments: dollar-cost averaging. A user deposits once and picks how many monthly buys to make. SmartDCA then runs the plan on its own:

- Until each buy, the stable still waiting earns interest in its yield source: a [Liquidity Hub](/whats-new/liquidity-hub) or a Core Pool market.
- Once a month a **keeper** (a bot run by Venus) buys for every plan on the pair together, in one pooled round.
- The asset bought is supplied to its yield source, where it keeps earning until the user takes it out.

Each stable and asset combination is a **pair**, added by the Normal Timelock or the Guardian with its own two yield sources: where the stable waits and where the bought asset is held. Each side of a pair can use a Liquidity Hub or a Core Pool market.

### Pairs at launch

Smart DCA went live on BNB Chain with [VIP-687](https://app.venus.io/#/governance/proposal/687?chainId=56), which listed nine pairs: USDT, USDC and U, each buying BTCB, ETH or WBNB. Every stable waits in its Liquidity Hub, and every asset bought is held in its Core Pool market.

| Stable | Waits in | Assets bought | Held in |
| ------ | -------- | ------------- | ------- |
| USDT   | vhUSDT   | BTCB, ETH, WBNB | vBTC, vETH, vWBNB |
| USDC   | vhUSDC   | BTCB, ETH, WBNB | vBTC, vETH, vWBNB |
| U      | vhU      | BTCB, ETH, WBNB | vBTC, vETH, vWBNB |

The minimum deposit is 10 tokens of the stable per buy, so the smallest plan is 20 tokens over two buys. A Liquidity Hub exit fee can make the amount actually swapped in a buy a little lower. The fee rate is 0. Contract addresses are in [Deployed Contracts](/deployed-contracts/periphery).

### Why Smart DCA

Buying in fixed monthly instalments spreads the entry price over time instead of committing at one price. Doing that by hand means a transaction every month, idle stable between buys, and a swap per buyer.

Smart DCA removes all three:

- **One deposit to set up.** The user deposits once, and the buys run without them.
- **No idle stable.** The stable still waiting earns yield until its buy.
- **Pooled orders.** Every plan on a pair buys in the same round, so a pair makes one set of swaps a month however many plans it has.

### How a plan works

1. **Deposit.** The user deposits the stable and picks the number of monthly buys (`createPlan`). The deposit is split into equal buys, 2 to 60 (`minBuys`, `maxBuys`, at most 120). The deposit must be at least the stable's `minAmountPerBuy` per buy: 10 tokens for USDT, USDC and U, set by the Normal Timelock or the Guardian.
2. **Waiting.** The deposit goes into the pair's stable source and keeps earning interest there. Every buy takes an equal share of it, so later buys are slightly bigger than the first.
3. **First buy.** A plan created before the pair's next lock time (the 15th of each month, see [Rounds](#rounds)) joins that round; from the lock time on it joins the round after.
4. **Each round.** The plan's share of the round's stable is sold for the asset, and the asset bought is credited to the plan once the round settles.
5. **Taking the asset out.** The owner can withdraw some or all of the asset bought so far at any time, unless SmartDCA is paused (`withdrawBought`). Once every buy has settled, `claimPlan` pays the rest and closes the plan.

**Example.** On 3 March a user deposits 1,200 USDT for 12 buys, so each buy is 100 USDT of principal.

- The first buy is in the round that locks on 15 March. If that 100 USDT has earned 0.15 USDT by the time the round starts, 100.15 USDT is swapped, less the fee on the 0.15 if the fee rate is above 0.
- The other 1,100 USDT keeps earning until its own buy. The last buy is in the round that locks on 15 February next year.
- The asset bought stays in its yield source, earning interest, until the user withdraws or claims it.

The owner can also change a plan while it runs:

- **Top up** (`topUpPlan`): adds stable and spreads everything still waiting evenly over the buys left. The amount added must be at least `minAmountPerBuy` times the buys left.
- **Cancel** (`cancelPlan`): ends the plan, paying back the stable still waiting, less the fee on its interest, and all the asset bought.
- **Transfer** (`transferPlan`): gives the plan to another address, which then owns it.

Once every buy has settled, top up and cancel revert. Withdraw and claim still work.

A plan cannot be topped up or cancelled while its buy is in the pair's next unsettled round and that round's lock time has passed. Withdrawing bought asset and transferring the plan still work then.

A contract can open a plan for a user: the caller pays, and `owner` can be any address. Withdraw, cancel and claim each pay a `receiver` the owner chooses.

#### Paying out as Core vTokens

When the pair's asset side is a Core market, as for every pair at launch, withdraw, cancel and claim can pay the asset as its Core vToken instead of the asset itself (`toCore`). The vTokens keep earning interest in Core. This also works when Core cannot redeem the asset, for example when the market has too little cash or redeem is paused. It does not work while Core is paused or the market's transfers are paused. SmartDCA does not enable the vTokens as collateral for the receiver.

### Rounds

Every pair runs one round a month, and all pairs share the same calendar. A round locks on the **15th at 00:00 UTC+8** (the 14th at 16:00 UTC).

| Phase     | From                       | What happens                                                                                                  |
| --------- | -------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Open      | The previous round's lock  | New plans join this round. Plans with a buy in the previous round can top up and cancel once it settles       |
| Locked    | The 15th, 00:00 UTC+8      | Plans in the round can no longer top up or cancel while it is the pair's next unsettled round. New plans join the next round |
| Executing | `startRound`               | A keeper redeems the round's stable from its source, sends the fee to the Treasury, and swaps the rest for the asset |
| Settled   | `settleRound`              | The asset bought is supplied to its source, and every plan in the round is credited                          |

Round dates never move. If a round is still running when the next 15th arrives, the next round can start as soon as it settles. A month in which no plan buys on a pair settles with nothing swapped.

The keeper picks the size of each swap, so a large round can be bought over several swaps. Its stable is redeemed from the Liquidity Hub in one call, though, and each launch Hub caps a single redeem at 10,000,000 tokens, so a larger round cannot start (see [Risks](#risks)). Each swap goes through [SwapHelper](/technical-reference/reference-periphery/swap-helper) on a route built and signed by the Venus swap API.

### Protection on every swap

Each keeper swap has to pass three checks on-chain:

- **Slippage.** The swap must return at least the keeper's quote less `maxSlippageBps`: 0.1%, at most 1% (the Normal Timelock, the Guardian or the Liquidity Hub Operator can change it). The quote is the keeper's own number, so the oracle band below is what bounds it.
- **Oracle band.** That minimum may be at most `maxOracleDeviationBps` below the [Resilient Oracle](/risk/resilient-price-oracle) value of the stable sold: 1%. The Normal Timelock or the Guardian can raise it up to 100%, which turns this check off. Lock times and round sizes are public, so this bounds a pool moved just before the quote, and a compromised keeper key passing a near-zero quote.
- **Route.** The swap may only call and approve routers on an allowlist (at launch, only the PancakeSwap aggregator), every sweep must send the pair's stable or asset back to SmartDCA, and all of the stable in the swap must be sold.

### Fees

The fee is a share of the **interest the waiting stable earns** only, never of the principal. There is no fee on the asset's interest in Core, on withdrawals or on claims. When a round redeems its stable, it takes `feeRateBps` of what it redeemed above the principal of its plans and sends it to the Venus Treasury (SmartDCA's `reserve` address, which only the Normal Timelock can change). The fee is set on the round as a whole: a round that redeemed no more than the principal of its plans pays no fee, even if some of its plans gained. Otherwise each plan's share is reduced by the fee rate times its own interest, which can be negative, so with a fee rate above 0 a plan whose stable lost value while others gained gets slightly more than its share.

A cancel takes the same rate on the interest of the stable still waiting.

The fee rate is 0 at launch. The Normal Timelock, the Guardian or the Liquidity Hub Operator can set it up to `maxFeeRateBps` (20%); only the Normal Timelock can raise that cap, up to 100%.

These are SmartDCA's fees only. A yield source can charge its own: a Liquidity Hub can take an exit fee of up to 5% on each redeem, principal included, and its [management and performance fees](/whats-new/liquidity-hub#fees) lower the value of the stable waiting in it. Core can take a redeem fee when the asset itself is paid out (not with `toCore`). All of these are set outside SmartDCA, by governance.

XVS rewards earned on SmartDCA's Core positions are claimed to the Treasury (`claimRewards`); they are not passed on to plans.

### If the keeper stops

From **24 hours** after a round's lock time, `forceBuy` lets an account authorized through the Access Control Manager run the round without the keeper or the swap API: the Guardian or the Liquidity Hub Operator multisig. The Normal Timelock does not hold it, because a timelock call is public once queued and a fill at a known price could be front-run. The caller takes stable from the round and pays at least the oracle value of that stable in the asset, less `forceBuyMaxDeviationBps` (0.1%, at most 1%). No pool swap is made. A round can be filled over several calls, and it settles once no stable is left.

### Pausing

| Action                | Stops                                                                        | Keeps working                           |
| --------------------- | ---------------------------------------------------------------------------- | --------------------------------------- |
| `pause`               | Everything on every pair, including withdraw, cancel, claim and transfer     | Views, admin setters and `claimRewards` |
| `setPairPaused(pair)` | That pair's rounds (start, swaps, settle), `forceBuy`, new plans and top ups | Withdraw, cancel, claim, transfer and `syncPair` |
| `setPairEnabled(pair, false)` | New plans and top ups on that pair                    | Running plans keep buying                     |

`pause` and `setPairPaused` can be called by the Normal Timelock, the Guardian and a one-signature Venus pauser multisig, so a pause does not wait for more signers. `setPairPaused` also resumes a pair, so the pauser can unpause a single pair; the global `unpause` is held only by the Normal Timelock and the Guardian.

While a pair is paused, a plan whose buy is in the pair's next unsettled round, past its lock time, still cannot cancel until that round settles. Rounds whose lock time passes during a pause run one after another once the pair is unpaused.

### Risks

- **Price.** Spreading buys over time does not protect against a falling asset price. Each buy is made at the market price of its round, within the bounds above.
- **Yield sources.** The waiting stable and the bought asset carry the risks of their sources: a Liquidity Hub carries the risks of the [yield families](/whats-new/liquidity-hub#the-yield-families-sources) it routes to, and a Core market the risks of that market.
- **Withdrawals.** Paying the asset itself needs Core to redeem it. When it cannot, the asset can be paid as Core vTokens instead, on pairs whose asset side is Core (every pair at launch). Cancelling, and each round, also need the stable's source to pay out the waiting stable. There is no such fallback for the stable, so if the source cannot pay, a cancel waits until it can.
- **Keeper.** Rounds depend on the keeper and the swap API. If either is down, a round waits until the keeper resumes or `forceBuy` runs it.
- **Stalled rounds.** A round settles only once the asset's source accepts the asset bought. If it refuses, for example when a Core market reaches its supply cap or minting is paused, the round waits, and plans in it cannot top up or cancel until it settles. The asset side can be moved to another source during a round (`setYieldSource`) to let it settle.
- **Round size.** `startRound` redeems the whole round's stable from its Liquidity Hub in one call, and each launch Hub caps a single redeem at 10,000,000 tokens (`maxWithdrawalSize`). A round above that reverts at `startRound`, and `forceBuy`, which starts a round the same way, cannot get around it. Such a round waits until the Hub's cap is raised.

SmartDCA never borrows and never enables a market as collateral, so nothing it holds can be liquidated.

### Technical reference

- [SmartDCA](/technical-reference/reference-periphery/smart-dca): plans, rounds, fees and governance parameters
- [SmartDCALens](/technical-reference/reference-periphery/smart-dca-lens): read-only views of plans, pairs and parameters
