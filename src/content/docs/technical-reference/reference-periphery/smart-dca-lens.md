---
title: "SmartDCALens"
description: "Read-only views of SmartDCA plans, pairs and parameters."
---
## SmartDCALens

SmartDCALens returns [SmartDCA](/technical-reference/reference-periphery/smart-dca) plans, pairs and parameters in the form the Venus app and the keeper use. It is stateless and not upgradeable, and every view takes the SmartDCA to read as its first argument.

> **Version scope:** This reference follows the [`venus-periphery` v1.6.1 release](https://github.com/VenusProtocol/venus-periphery/tree/v1.6.1/contracts/SmartDCA). SmartDCALens is deployed on BNB Chain; its address is in [Deployed Contracts](/deployed-contracts/periphery).

Token values use each yield source's view: a Hub's `previewRedeem`, which is net of the Hub's exit fee, or a Core vToken's `exchangeRateStored`, which can trail the live value by the interest not accrued yet.

## Solidity API

#### getPlan

A plan and the values the app shows for it. Stable values are in the stable's decimals.

```solidity
function getPlan(SmartDCA dca, uint256 planId) external view returns (PlanView memory v)
```

Returns all zero for an unknown id. For a cancelled or claimed plan, only `owner`, `pairId`, `state`, `firstBuyRound`, `lastRound`, `totalBuys`, `buysSettled` and `principalPerBuy` are filled.

| Field              | Description                                                                                                                                                                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `owner`            | Plan owner                                                                                                                                                                                                                                                    |
| `pairId`           | Pair the plan buys on                                                                                                                                                                                                                                         |
| `state`            | `0 None`, `1 Active`, `2 Matured` (active with every buy settled), `3 Cancelled`, `4 Claimed`. These numbers differ from `SmartDCA.plans(planId).status`, which has no `Matured`                                                                              |
| `firstBuyRound`    | The plan's first buy round, as created. A top up does not change it                                                                                                                                                                                           |
| `lastRound`        | Last round of the plan's schedule; for a cancelled plan, the round it would have ended in                                                                                                                                                                     |
| `inRunningRound`   | True while the plan's buy is in the pair's next unsettled round and that round's lock time has passed                                                                                                                                                                                           |
| `totalBuys`        | Buys in total, including those before a top up                                                                                                                                                                                                                |
| `buysSettled`      | Buys that have settled                                                                                                                                                                                                                                        |
| `buysLeft`         | Buys still to come, not counting the buy of a round that has started. A buy in a locked round that has not started yet is still counted                                                                                                                       |
| `stablePending`    | Stable this plan has in the running round, after its fee; 0 until `startRound` has run for that round                                                                                                                                                         |
| `stableWaiting`    | Value of the plan's stable still waiting in the yield source                                                                                                                                                                                                  |
| `nextBuyStable`    | Stable the next buy will sell. On the last buy it is all of `stableWaiting`                                                                                                                                                                                   |
| `principalPerBuy`  | Principal in each buy                                                                                                                                                                                                                                         |
| `nextBuyFee`       | Fee on the next buy: `max(0, nextBuyStable - principalPerBuy) × e`                                                                                                                                                                                            |
| `nextBuyNet`       | The plan's share of the next round's net stable: `nextBuyStable × (1 - e) + principalPerBuy × e`. Not always `nextBuyStable - nextBuyFee`: the fee is pooled per round, so a plan whose own buy earned no interest can get slightly more than `nextBuyStable` |
| `netWaiting`       | `nextBuyNet × buysLeft`                                                                                                                                                                                                                                       |
| `displayedWaiting` | `netWaiting + stablePending`: the stable still waiting plus the plan's whole share of the running round. Until that round settles its share counts in full, including the part already swapped, so this is not only stable still to be swapped                                                                                                                                                                                               |
| `assetUnits`       | Asset units bought and not yet paid out                                                                                                                                                                                                                       |
| `assetValue`       | `assetUnits` as an asset amount. A payout to Core pays vTokens instead, so convert at the vToken's exchange rate to show that amount                                                                                                                          |

`e` is the fee rate as a fraction (`feeRateBps / 10,000`) when the next buy's round redeems more than its principal, and 0 otherwise. For the pair's next round it is estimated from the pair's totals now; for a later round, from the plan's own values. The rate in force when the round starts is the one charged.

---

#### getPair

A pair and its next round.

```solidity
function getPair(SmartDCA dca, uint32 pairId) external view returns (PairView memory v)
```

Returns all zero for an unknown id.

| Field              | Description                                                                                                       |
| ------------------ | ----------------------------------------------------------------------------------------------------------------- |
| `stable`           | Token sold                                                                                                        |
| `asset`            | Token bought                                                                                                      |
| `enabled`          | Whether new plans and top ups are allowed                                                                         |
| `paused`           | Whether the pair is paused on its own (`setPairPaused`)                                                           |
| `state`            | Phase of the next round: `Open` until its lock time, `Locked` until `startRound`, `Executing` until `settleRound` |
| `round`            | Next round, after skipping the empty rounds the next call would settle                                            |
| `lockTime`         | Lock time of `round`                                                                                              |
| `stableToSwap`     | Stable the round has left to swap; 0 before `startRound`                                                          |
| `roundStableUnits` | Stable units the round sells                                                                                      |
| `roundStableValue` | Value of `roundStableUnits` in the stable; once the round has started, the amount it redeemed                     |

---

#### getConfig

SmartDCA's global parameters.

```solidity
function getConfig(SmartDCA dca) external view returns (Config memory c)
```

| Field            | Description                                   |
| ---------------- | --------------------------------------------- |
| `feeRateBps`     | Fee rate on interest, in basis points         |
| `maxSlippageBps` | Most a keeper swap can return below its quote |
| `minBuys`        | Fewest buys a new plan can have               |
| `maxBuys`        | Most buys a new plan can have                 |
| `pairCount`      | Number of pairs                               |
| `reserve`        | Address that receives fees and rewards        |
| `paused`         | Whether SmartDCA is paused for every pair     |
