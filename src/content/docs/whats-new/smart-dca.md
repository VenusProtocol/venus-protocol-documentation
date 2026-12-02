---
title: "Smart DCA"
description: "Buy an asset with a stable in monthly instalments while the stable still waiting earns yield."
---

:::note
Smart DCA is not live yet. This page follows the contracts in [venus-periphery#114](https://github.com/VenusProtocol/venus-periphery/pull/114), which is still in review. The launch proposal sets the pairs, the fee rate and the other parameters; this page and [Deployed Contracts](/deployed-contracts/periphery) will be updated with them.
:::

### Overview

**Smart DCA** buys an asset with a stable in monthly instalments: dollar-cost averaging. A user deposits once and picks how many monthly buys to make. SmartDCA then runs the plan on its own:

- Until each buy, the stable still waiting earns interest in a [Liquidity Hub](/whats-new/liquidity-hub).
- Once a month a keeper buys for every plan on the pair together, in one order.
- The asset bought is supplied to its Core Pool market, where it keeps earning until the user takes it out.

Each stable and asset combination is a **pair**, listed by governance with its own two yield sources: where the stable waits and where the bought asset is held. The contracts are written for USDT, USDC and U as stables and BTCB, ETH and WBNB as assets, with the stable in a Liquidity Hub and the asset in Core at launch.

### Why Smart DCA

Buying in fixed monthly instalments spreads the entry price over time instead of committing at one price. Doing that by hand means a transaction every month, idle stable between buys, and a swap per buyer.

Smart DCA removes all three:

- **One transaction to set up.** The user deposits once, and the buys run without them.
- **No idle stable.** The stable still waiting earns yield until its buy.
- **Pooled orders.** Every plan on a pair buys in the same round, so a pair makes one set of swaps a month however many plans it has.

### How a plan works

1. **Deposit.** The user deposits the stable and picks the number of monthly buys (`createPlan`). The deposit is split into equal buys, 2 to 60 at deployment (`minBuys`, `maxBuys`, at most 120). Each buy must be at least the stable's `minAmountPerBuy`, set by governance.
2. **Waiting.** The deposit goes into the pair's stable source, and the plan holds units of it. Every buy sells the same number of units, so each buy's stable amount grows with the interest earned while it waits.
3. **First buy.** A plan created before the pair's next lock time joins that round; from the lock time on it joins the round after.
4. **Each round.** The plan's share of the round's stable is sold for the asset, and the asset bought is credited to the plan once the round settles.
5. **Taking the asset out.** The owner can withdraw some or all of the asset bought so far at any time (`withdrawBought`). Once every buy has settled, `claimPlan` pays the rest and closes the plan.

The owner can also change a plan while it runs:

- **Top up** (`topUpPlan`): adds stable and spreads everything still waiting evenly over the buys left.
- **Cancel** (`cancelPlan`): ends the plan, paying back the stable still waiting, less the fee on its interest, and all the asset bought.
- **Transfer** (`transferPlan`): gives the plan to another address, which then owns it.

A plan cannot be topped up or cancelled while its buy is in a round past its lock time that has not settled yet. Withdrawing bought asset and transferring the plan still work then.

A contract can open a plan for a user: the caller pays, and `owner` can be any address. Withdraw, cancel and claim each pay a `receiver` the owner chooses.

#### Paying out as Core vTokens

Withdraw, cancel and claim can pay the asset as its Core vToken instead of the asset itself (`toCore`). The vTokens keep earning interest in Core. This also works when Core cannot redeem the asset, for example when the market has too little cash or redeem is paused. SmartDCA does not enable the vTokens as collateral for the receiver.

### Rounds

Every pair runs one round a month, and all pairs share the same calendar. A round locks on the **15th at 00:00 UTC+8** (the 14th at 16:00 UTC).

| Phase     | From                       | What happens                                                                                                  |
| --------- | -------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Open      | The previous round's lock  | Plans can join the round, top up and cancel                                                                   |
| Locked    | The 15th, 00:00 UTC+8      | Plans in the round can no longer top up or cancel. New plans join next month's round                         |
| Executing | `startRound`               | A keeper redeems the round's stable from its source, sends the fee to the Treasury, and swaps the rest for the asset |
| Settled   | `settleRound`              | The asset bought is supplied to its source, and every plan in the round is credited                          |

Round dates never move. If a round is still running when the next 15th arrives, the next round can start as soon as it settles. A month in which no plan buys on a pair settles with nothing swapped.

The keeper picks the size of each swap, so a large round can be bought over several swaps. Each swap goes through [SwapHelper](/technical-reference/reference-periphery/swap-helper) on a route built and signed by the Venus swap API.

### Protection on every swap

Each keeper swap has to pass three checks on-chain:

- **Slippage.** The swap must return at least the keeper's fresh quote less `maxSlippageBps`: 0.1% at deployment, at most 1%.
- **Oracle band.** That minimum may be at most `maxOracleDeviationBps` below the [Resilient Oracle](/risk/resilient-price-oracle) value of the stable sold: 1% at deployment. Lock times and round sizes are public, so this bounds a pool moved just before the quote, and a compromised keeper key passing a near-zero quote.
- **Route.** The swap may only call and approve routers on an allowlist, every sweep must send the pair's stable or asset back to SmartDCA, and all of the stable in the swap must be sold.

### Fees

The fee is a share of the **interest** only, never of the principal. When a round redeems its stable, it takes `feeRateBps` of what it redeemed above the principal of its plans and sends it to the Venus Treasury. A round that redeemed no more than its principal pays no fee. Each plan pays the fee on its own interest.

A cancel takes the same rate on the interest of the stable still waiting.

Governance sets the fee rate, up to `maxFeeRateBps`: 20% at deployment, and governance can raise the cap to 100%.

XVS rewards earned on SmartDCA's Core positions are claimed to the Treasury (`claimRewards`); they are not passed on to plans.

### If the keeper stops

From **24 hours** after a round's lock time, `forceBuy` lets an account authorized through the Access Control Manager run the round without the keeper or the swap API; on BNB Chain the launch proposal is to grant it to the Guardian only. The caller takes stable from the round and pays at least the oracle value of that stable in the asset, less `forceBuyMaxDeviationBps` (0.1% at deployment, at most 1%). No pool swap is made. A round can be filled over several calls, and it settles once no stable is left.

### Pausing

| Action                    | Stops                                                     | Keeps working                                 |
| ------------------------- | --------------------------------------------------------- | --------------------------------------------- |
| `pause`                   | Every plan and round call on every pair                   | Views, admin setters and `claimRewards`       |
| `setPairPaused(pair)`     | That pair's round calls, `forceBuy`, new plans and top ups | Withdraw, cancel, claim and transfer         |
| `setPairEnabled(pair, false)` | New plans and top ups on that pair                    | Running plans keep buying                     |

While a pair is paused, a plan whose buy is in a locked round still cannot cancel until that round settles. Rounds whose lock time passes during a pause run one after another once the pair is unpaused.

### Risks

- **Price.** Spreading buys over time does not protect against a falling asset price. Each buy is made at the market price of its round, within the bounds above.
- **Yield sources.** The waiting stable is held in a Liquidity Hub and carries the risks of the [yield families](/whats-new/liquidity-hub#the-yield-families-sources) the Hub routes to. The bought asset is held in Core.
- **Withdrawals.** Paying the asset itself needs Core to redeem it. When it cannot, the asset can be paid as Core vTokens instead.
- **Keeper.** Rounds depend on the keeper and the swap API. If either is down, a round waits until the keeper resumes or `forceBuy` runs it.

SmartDCA never borrows and never enables a market as collateral, so nothing it holds can be liquidated.

### Technical reference

- [SmartDCA](/technical-reference/reference-periphery/smart-dca): plans, rounds, fees and governance parameters
- [SmartDCALens](/technical-reference/reference-periphery/smart-dca-lens): read-only views of plans, pairs and parameters
