---
title: "EBrake"
---
## EBrake

EBrake (Emergency Brake) is a Venus periphery contract that acts as an emergency action router for the protocol. It exposes a curated set of Comptroller emergency functions, and from v1.3.0 three Liquidity Hub pause forwarders, behind Access Control Manager (ACM) permissions, allowing the multisig, automated monitoring contracts, and trusted third-party services to rapidly tighten protocol parameters during an incident — without waiting for a governance VIP.

> **Version scope:** This API reference follows [`venus-periphery` v1.5.0](https://github.com/VenusProtocol/venus-periphery/tree/v1.5.0/contracts/EmergencyBrake), including the Spoke-market routing deployed on BNB Chain by [VIP-680](https://app.venus.io/#/governance/proposal/680?chainId=56). v1.5.0 differs from v1.4.0 only by `resetCFSnapshot(address,uint96)`, deployed on BNB Chain by [VIP-683](https://app.venus.io/#/governance/proposal/683?chainId=56); the BNB Chain testnet proxy does not have it yet (see [Deployment](#deployment)). EBrake is deployed behind upgradeable proxies. Its effective behavior depends on the current implementation, immutable Core Comptroller/chain flag, ACM grants, and the Comptroller version on each network; verify those values from the [deployment registry](/deployed-contracts/periphery) and explorer before incident use.

### Overview

During a security incident, every block of delay can increase potential losses. EBrake provides a fast path for selected protective actions without waiting for a governance proposal: pausing market actions, reducing collateral factors, lowering supply/borrow caps, and pausing a Liquidity Hub, one of its YieldGroups, or a resource. The contract restricts these mutators to tightening configured parameters, but a mistaken or compromised caller can still block user actions, reduce borrowing capacity, or prolong an incident. The contract does not guarantee that downstream economic loss is impossible.

Recovery from any EBrake action always goes through a governance VIP, which also calls the snapshot reset functions to prepare EBrake for future incidents.

#### Callers and Integration Patterns

EBrake is designed to be called from three types of principals:

| Caller                  | Access Method                     | Description                                                                                             |
| ----------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Venus Multisig          | Direct ACM whitelist              | Full access to all EBrake functions. Used during manual incident response.                              |
| On-chain monitors       | Direct ACM whitelist              | Contracts like `DeviationSentinel` that contain their own detection logic and call EBrake on trigger.   |
| Third-party monitors    | Safe Module on multisig           | External services (e.g. Hypernative) get a dedicated Safe Module that scopes which functions they can call. |

This architecture keeps detection logic isolated from execution. EBrake only handles execution — it holds no detection logic of its own.

#### Safety Invariant

EBrake can only tighten restrictions, never loosen them. This means it intentionally **cannot**:

- **Unpause** — recovery is always via governance VIP
- **Pause REPAY or SEIZE** — users must always be able to repay to avoid liquidation, and liquidations must always work to prevent bad debt
- **Pause the protocol** — `setProtocolPaused` blocks repay and liquidation, which violates the safety invariant
- **Lower liquidation threshold** — this would instantly make healthy positions liquidatable
- **Increase caps** — caps can only be decreased to reduce exposure
- **Enable forced liquidation** — this would make any borrower liquidatable regardless of their collateral ratio
- **Target individual users** — prevents griefing specific addresses
- **Change the oracle or liquidation incentive** — would cause mass mispricing or alter liquidation economics for all users

**Actions available to a compromised authorized caller include:**

- Pausing minting, borrowing, redeeming, or transfers, which can delay entry and exit operations
- Zeroing supply/borrow caps, which blocks additional exposure and can affect later account actions
- Decreasing collateral factor, which does not directly change liquidation eligibility while liquidation threshold is preserved, but can restrict later borrows or redemptions
- Pausing flash loans, which can block integrations that depend on that facility
- Pausing a whole Liquidity Hub (`pauseHub`), which blocks every lender deposit and withdrawal on that Hub until it is unpaused
- Pausing one of a Hub's YieldGroups or a single resource, which closes only that route: the Hub's outer queues skip a paused YieldGroup and its inner queues skip a paused resource, so deposits and withdrawals continue through healthy sibling routes while they have the capacity and liquidity. A paused resource is still counted in the Hub's NAV, and shares still trade against that NAV, which is why the NAV sentinel pauses the whole Hub rather than the resource

Recovery requires a governance VIP that restores the affected parameters and clears the corresponding snapshots. Operational and economic consequences depend on the affected markets and recovery time.

#### Pre-Incident Snapshots

Whenever EBrake tightens a parameter for the first time, it snapshots the original value using a **first-write-wins** strategy. These snapshots are stored in `marketStates` and serve as a reference for governance to restore to when issuing a recovery VIP. After restoring values on-chain, governance calls the corresponding reset function (`resetCFSnapshot`, `resetBorrowCapSnapshot`, `resetSupplyCapSnapshot`) to clear the snapshot and prepare EBrake for future incidents.

#### BSC vs Non-BSC Differences

EBrake supports two Comptroller families. The currently published registry lists deployments on only a subset of Venus networks, and behavior differs by the configured Comptroller:

| Feature                              | BSC instance (`IS_REMOTE_CHAIN=false`) | Remote instance (`IS_REMOTE_CHAIN=true`) |
| ------------------------------------ | ---------------------------------------------------- | -------------------------------------------------- |
| `decreaseCF(market, newCF)`          | Core: iterates all listed pools and skips CF at or below `newCF`; Spoke: applies to the market through its own Comptroller | Applies to the single market; reverts if `newCF > currentCF` |
| `decreaseCF(market, poolId, newCF)`  | Supported — targets a single pool (core or e-mode)  | Reverts with `NotSupportedOnRemoteChain` |
| `resetCFSnapshot(market, poolId)`    | Supported — clears one pool's CF/LT snapshot        | Reverts with `NotSupportedOnRemoteChain` |
| `pauseFlashLoan()`                   | Supported — flash loans only exist on Diamond       | Not ACM-granted                                    |
| `disablePoolBorrow(poolId, market)`  | Supported — per-pool granular borrow disable        | Not ACM-granted                                    |
| `revokeFlashLoanAccess(account)`     | Supported — removes account from flash loan whitelist | Not ACM-granted                                  |
| `pauseHub`, `pauseHubYieldGroup`, `pauseHubResource` | Supported, where the deployed implementation has them | Not ACM-granted |
| E-mode pool support                  | Yes — via `poolId > 0`                              | No — no pool concept                               |

Market-level pause and cap functions resolve `market.comptroller()` and act on that Comptroller, including a Spoke Comptroller. `decreaseCF(market, newCF)` and `resetCFSnapshot` use the Diamond path only for markets of `COMPTROLLER` when `IS_REMOTE_CHAIN` is false; all other markets use the IL path with pool ID `0`. `pauseActions`, `setMarketBorrowCaps` and `setMarketSupplyCaps` require every market in a batch to share one Comptroller, reverting `MarketsOnDifferentComptrollers` otherwise. Split calls by pool when targeting multiple Spoke pools. Diamond-only functions still target the immutable `COMPTROLLER`.

### bStock pause monitoring

[BStockPauseSentinel](https://github.com/VenusProtocol/venus-periphery/blob/v1.5.0/contracts/Sentinels/BStockPauseSentinel.sol) is a separate keeper-driven monitor, enabled on BNB Chain by [VIP-680](https://app.venus.io/#/governance/proposal/680?chainId=56). Its `handleBStockPause(market)` checks a monitored bStock's issuer pause manager and compliance module. If the token is paused or the compliance check rejects the market, it calls EBrake's existing `decreaseCF(market, 0)`. This reduces collateral factor without changing the liquidation threshold; it does not call a market-pause function or restore CF automatically. Core markets are handled across their listed e-mode pools; Spoke markets use their own Comptroller.

VIP-680 granted the sentinel `decreaseCF(address,uint256)` on EBrake, and granted the Guardian and the Normal and Fast-track Timelocks `setTrustedKeeper(address,bool)` and `setMarketMonitored(address,bool)` on the sentinel. These configuration functions belong to the sentinel, not EBrake. `handleBStockPause` is restricted to its trusted keepers. Read the current monitored set with `getMonitoredMarkets()`; new listings must be explicitly added.

### Inheritance

- `AccessControlledV8` — privileged state-changing functions are gated through the Venus Access Control Manager; initialization and public views are not ACM actions

### State Variables

#### Immutable

| Variable          | Type                    | Description                                                                                    |
| ----------------- | ----------------------- | ---------------------------------------------------------------------------------------------- |
| `COMPTROLLER`     | `ICorePoolComptroller`  | The Core Comptroller used by Diamond-only functions and for recognizing BSC Core markets. Per-market functions resolve the market's own Comptroller. |
| `IS_REMOTE_CHAIN`| `bool`                  | Set at deployment: `false` on BSC, `true` on remote chains. A BSC Spoke market still takes the IL path because its Comptroller differs from `COMPTROLLER`.     |

#### Mutable

| Variable       | Type                                  | Description                                                                              |
| -------------- | ------------------------------------- | ---------------------------------------------------------------------------------------- |
| `marketStates` | `mapping(address => MarketState)`     | Pre-incident snapshots keyed by vToken market address, captured on the first tightening. |

### Structs

#### MarketState

```solidity
struct MarketState {
    uint256 borrowCap;
    uint256 supplyCap;
    bool borrowCapSnapshotted;
    bool supplyCapSnapshotted;
    mapping(uint96 => uint256) poolCFs;
    mapping(uint96 => uint256) poolLTs;
}
```

Holds the pre-incident state captured by EBrake before any tightening action. Nested mapping fields (`poolCFs`, `poolLTs`) must be read via `getMarketCFSnapshot()`. Cap fields are accessible via the auto-generated `marketStates()` getter.

| Field                  | Description                                                            |
| ---------------------- | ---------------------------------------------------------------------- |
| `borrowCap`            | Borrow cap value before EBrake decreased it.                           |
| `supplyCap`            | Supply cap value before EBrake decreased it.                           |
| `borrowCapSnapshotted` | True if a borrow cap snapshot has been recorded.                       |
| `supplyCapSnapshotted` | True if a supply cap snapshot has been recorded.                       |
| `poolCFs`              | Mapping of `poolId` to the collateral factor before EBrake decreased it. |
| `poolLTs`              | Mapping of `poolId` to the liquidation threshold at snapshot time.     |

## Solidity API

### EBrake

#### initialize

Initializes the proxy with its Access Control Manager. The implementation constructor fixes `COMPTROLLER` and `IS_REMOTE_CHAIN` and disables direct initialization of the implementation.

```solidity
function initialize(address accessControlManager_) external initializer
```

This is a one-time proxy initialization function; it is not an ACM-gated incident action.

---

#### pauseActions

Pause multiple actions on multiple markets in a single call.

```solidity
function pauseActions(address[] calldata markets, IComptroller.Action[] calldata actions) external
```

##### Parameters

| Name    | Type                      | Description                                        |
| ------- | ------------------------- | -------------------------------------------------- |
| markets | `address[]`               | The vToken market addresses to pause actions on.   |
| actions | `IComptroller.Action[]`   | The actions to pause.                              |

##### Behavior

Calls `setActionsPaused(markets, actions, true)` on the markets' shared Comptroller, resolved from the vTokens. Markets from different Comptrollers cannot be combined in one call. Only `MINT`, `REDEEM`, `BORROW`, and `TRANSFER` are allowed. Passing `REPAY`, `SEIZE`, `LIQUIDATE`, `ENTER_MARKET`, or `EXIT_MARKET` reverts.

##### Access Requirements

- ACM permission required: `pauseActions(address[],uint8[])`

##### Errors

- `EmptyArray` if `markets` or `actions` is empty
- `ForbiddenAction` if any action is not one of the four permitted actions
- `MarketsOnDifferentComptrollers` if the markets do not share one Comptroller

##### Events

- `ActionsPaused` emitted on success

---

#### pauseSupply

Pause supply (mint) on a single market. Blocks new deposits; existing suppliers can still redeem.

```solidity
function pauseSupply(address market) external
```

##### Parameters

| Name   | Type      | Description               |
| ------ | --------- | ------------------------- |
| market | `address` | The vToken market address.|

##### Access Requirements

- ACM permission required: `pauseSupply(address)`

##### Events

- `ActionPaused` emitted with `action = MINT`

---

#### pauseRedeem

Pause redeem on a single market. Blocks withdrawals. Use when draining must be stopped immediately.

```solidity
function pauseRedeem(address market) external
```

##### Parameters

| Name   | Type      | Description               |
| ------ | --------- | ------------------------- |
| market | `address` | The vToken market address.|

##### Access Requirements

- ACM permission required: `pauseRedeem(address)`

##### Events

- `ActionPaused` emitted with `action = REDEEM`

---

#### pauseBorrow

Pause borrowing on a single market. Blocks new borrows; existing borrowers can still repay.

```solidity
function pauseBorrow(address market) external
```

##### Parameters

| Name   | Type      | Description               |
| ------ | --------- | ------------------------- |
| market | `address` | The vToken market address.|

##### Access Requirements

- ACM permission required: `pauseBorrow(address)`

##### Events

- `ActionPaused` emitted with `action = BORROW`

---

#### pauseTransfer

Pause vToken transfers on a single market. Blocks vToken movement, preventing an attacker from moving stolen collateral.

```solidity
function pauseTransfer(address market) external
```

##### Parameters

| Name   | Type      | Description               |
| ------ | --------- | ------------------------- |
| market | `address` | The vToken market address.|

##### Access Requirements

- ACM permission required: `pauseTransfer(address)`

##### Events

- `ActionPaused` emitted with `action = TRANSFER`

---

#### pauseFlashLoan

Pause flash loans across the core pool.

```solidity
function pauseFlashLoan() external
```

##### Behavior

Calls `setFlashLoanPaused(true)` on the Diamond comptroller. Idempotent: silently returns without emitting an event when flash loans are already paused, so `FlashLoanPaused` is always a true state-change signal.

##### Access Requirements

- ACM permission required: `pauseFlashLoan()`
- **BSC (Diamond) only** — not ACM-granted on IL chains

##### Events

- `FlashLoanPaused` emitted on state change (not emitted if already paused)

---

#### disablePoolBorrow

Disable borrowing for a market in a specific pool, leaving all other pools unaffected.

```solidity
function disablePoolBorrow(uint96 poolId, address market) external
```

##### Parameters

| Name   | Type      | Description                                            |
| ------ | --------- | ------------------------------------------------------ |
| poolId | `uint96`  | The pool identifier (0 = core pool, >0 = e-mode pools).|
| market | `address` | The vToken market address.                             |

##### Behavior

Calls `setIsBorrowAllowed(poolId, market, false)` on the Diamond comptroller. The `false` argument is hardcoded — EBrake can only disable, never re-enable. This flag is independent of `pauseBorrow(market)`, which flips the global `_actionPaused[market][BORROW]` flag across every pool. Both flags must allow borrowing for borrows to proceed in a given pool/market; recovery therefore requires governance to clear both if both were set.

##### Access Requirements

- ACM permission required: `disablePoolBorrow(uint96,address)`
- **BSC (Diamond) only** — not ACM-granted on IL chains

##### Events

- `PoolBorrowDisabled` emitted on success

---

#### revokeFlashLoanAccess

Remove a single account from the flash loan whitelist.

```solidity
function revokeFlashLoanAccess(address account) external
```

##### Parameters

| Name    | Type      | Description                                        |
| ------- | --------- | -------------------------------------------------- |
| account | `address` | The account whose flash loan access is revoked.    |

##### Behavior

Calls `setWhiteListFlashLoanAccount(account, false)` on the Diamond comptroller. The surgical alternative to `pauseFlashLoan()` — use when a single whitelisted integrator is compromised and a full flash loan pause would harm innocent users. The `false` is hardcoded; re-granting access requires governance.

##### Access Requirements

- ACM permission required: `revokeFlashLoanAccess(address)`
- **BSC (Diamond) only** — not ACM-granted on IL chains

##### Errors

- `ZeroAddress` if `account` is the zero address

##### Events

- `FlashLoanAccessRevoked` emitted on success

---

#### pauseHub

Pause an entire Liquidity Hub.

This function and the two below shipped in v1.3.0. On BNB Chain mainnet they arrived with [VIP-673](https://app.venus.io/#/governance/proposal/673?chainId=56), which upgraded the proxy and granted EBrake the Hub's `pauseHub()`, `pauseYieldGroup(address)` and `pauseResource(address)` for every Hub and YieldGroup. VIP-680 and VIP-683 subsequently upgraded the implementation while retaining all three forwarders. The BNB Chain testnet implementation has them too.

```solidity
function pauseHub(address hub) external
```

##### Parameters

| Name  | Type      | Description            |
| ----- | --------- | ---------------------- |
| hub   | `address` | The Hub to pause.      |

##### Behavior

Calls `pauseHub()` on the [Hub](/technical-reference/reference-liquidity-hub/hub), which blocks deposits, withdrawals and `reallocate` across every Source it owns; `emergencyReallocate` and `sweep` still work. Idempotent: returns without emitting when `hubPaused()` is already true. Reverts `ZeroAddress` on a zero address.

##### Access Requirements

- ACM permission required: `pauseHub(address)`
- EBrake must additionally hold the Hub's own `pauseHub()` role, granted per Hub address

##### Events

- `HubPaused` emitted on state change (not emitted if already paused)

---

#### pauseHubYieldGroup

Pause one Source on the Hub that owns it, leaving the rest of the Hub running.

```solidity
function pauseHubYieldGroup(address yieldGroup) external
```

##### Parameters

| Name       | Type      | Description                  |
| ---------- | --------- | ---------------------------- |
| yieldGroup | `address` | The Source to pause.         |

##### Behavior

Reads the owning Hub from `yieldGroup.hub()`, so the caller does not pass it. Calls `pauseYieldGroup(yieldGroup)` on that Hub. Idempotent: returns without emitting when the Hub's `yieldGroupConfig(yieldGroup).paused` is already true. Reverts `ZeroAddress` on a zero address.

##### Access Requirements

- ACM permission required: `pauseHubYieldGroup(address)`
- EBrake must additionally hold the Hub's own `pauseYieldGroup(address)` role

##### Events

- `HubYieldGroupPaused` emitted on state change (not emitted if already paused)

---

#### pauseHubResource

Pause one resource inside a Source, the narrowest of the three.

```solidity
function pauseHubResource(address yieldGroup, address resource) external
```

##### Parameters

| Name       | Type      | Description                                    |
| ---------- | --------- | ---------------------------------------------- |
| yieldGroup | `address` | The Source holding the resource.               |
| resource   | `address` | The resource to pause.                         |

##### Behavior

Reads the resource's `paused` flag from `yieldGroup.resourceConfig(resource)` and returns without emitting when it is already set. Otherwise calls `pauseResource(resource)` on the [Source](/technical-reference/reference-liquidity-hub/yield-groups). Reverts `ZeroAddress` if either address is zero.

Note the Hub's `totalAssets()` still counts a paused resource, so pausing a resource stops new flow through it without removing its value from the share price.

##### Access Requirements

- ACM permission required: `pauseHubResource(address,address)`
- EBrake must additionally hold the Source's own `pauseResource(address)` role

##### Events

- `HubResourcePaused` emitted on state change (not emitted if already paused)

---

#### decreaseCF (batch)

Decrease collateral factor to `newCF` for a market across all relevant pools. Liquidation threshold is left unchanged.

```solidity
function decreaseCF(address market, uint256 newCF) external
```

##### Parameters

| Name   | Type      | Description                                              |
| ------ | --------- | -------------------------------------------------------- |
| market | `address` | The vToken market address whose CF should be decreased.  |
| newCF  | `uint256` | The new collateral factor value.                         |

##### Behavior

- **Diamond (BSC):** Iterates all pools from `corePoolId` to `lastPoolId`. Applies `newCF` only to pools where `currentCF > newCF`; silently skips pools already at or below `newCF` and unlisted pools. Does not revert due to CF comparison — use the per-pool overload for strict enforcement on a specific pool.
- **IL (including BSC Spoke):** Applies to the single market entry. Reverts with `CFExceedsCurrent` if `newCF > currentCF`. No-ops (returns without event) if `newCF == currentCF`.

Decreasing CF blocks or limits new borrows against the asset. It does **not** make existing positions liquidatable — that would require lowering LT, which EBrake cannot do.

##### Access Requirements

- ACM permission required: `decreaseCF(address,uint256)`

##### Errors

- `MarketNotListed` if the market is not listed in the core pool (Diamond) or the comptroller (IL)
- `CFExceedsCurrent` if `newCF > currentCF` (IL only; Diamond silently skips)
- `SetCollateralFactorFailed` if the comptroller returns a non-zero error code (Diamond only)

##### Events

- `CollateralFactorDecreased` emitted per pool where CF was actually changed

---

#### decreaseCF (per pool)

Decrease collateral factor to `newCF` for a market in a specific pool.

```solidity
function decreaseCF(address market, uint96 poolId, uint256 newCF) external
```

##### Parameters

| Name   | Type      | Description                                                           |
| ------ | --------- | --------------------------------------------------------------------- |
| market | `address` | The vToken market address whose CF should be decreased.               |
| poolId | `uint96`  | The pool ID (0 for core pool, >0 for e-mode pools).                  |
| newCF  | `uint256` | The new collateral factor value. Must be ≤ current CF in the pool.   |

##### Behavior

Targets a single pool. No-ops (returns without event) if `newCF == currentCF`. Unlike the batch overload, this reverts with `CFExceedsCurrent` if `newCF > currentCF`, making it suitable for multisig use where strict enforcement per pool is required.

##### Access Requirements

- ACM permission required: `decreaseCF(address,uint96,uint256)`
- **BSC (Diamond) only** — reverts with `NotSupportedOnRemoteChain` on remote chains

##### Errors

- `NotSupportedOnRemoteChain` if called on a remote-chain deployment; on BSC this overload only targets Core/e-mode pools, not Spoke pools
- `MarketNotListed` if the market is not listed in the given pool
- `CFExceedsCurrent` if `newCF > currentCF`
- `SetCollateralFactorFailed` if the comptroller returns a non-zero error code

##### Events

- `CollateralFactorDecreased` emitted on success

---

#### setMarketBorrowCaps

Decrease borrow caps on one or more markets. Setting a cap to 0 blocks additional borrowing; it does not change debt already recorded, although the account remains subject to normal interest and liquidation rules.

```solidity
function setMarketBorrowCaps(address[] calldata markets, uint256[] calldata newBorrowCaps) external
```

##### Parameters

| Name         | Type        | Description                                                                                    |
| ------------ | ----------- | ---------------------------------------------------------------------------------------------- |
| markets      | `address[]` | The vToken market addresses to adjust borrow caps on.                                          |
| newBorrowCaps| `uint256[]` | The new borrow cap values. Each must be ≤ current cap (equality is a no-op; greater reverts). |

##### Behavior

Requires all markets to share one Comptroller, then reads and updates caps on that Comptroller. Iterates the markets array. Elements equal to the current cap are silently skipped (no snapshot pollution). Elements strictly lower than the current cap trigger a cap decrease and record a first-write-wins snapshot. Only calls the comptroller if at least one element actually decreased.

##### Access Requirements

- ACM permission required: `setMarketBorrowCaps(address[],uint256[])`

##### Errors

- `EmptyArray` if `markets` is empty
- `ArrayLengthMismatch` if `markets` and `newBorrowCaps` have different lengths
- `CapExceedsCurrent` if any new cap is strictly greater than the current cap
- `MarketsOnDifferentComptrollers` if the markets do not share one Comptroller

##### Events

- `BorrowCapsDecreased` emitted when at least one cap was actually decreased

---

#### setMarketSupplyCaps

Decrease supply caps on one or more markets. Setting a cap to 0 blocks additional deposits; it does not change an existing supplied balance, although a separate redeem pause can still block withdrawals.

```solidity
function setMarketSupplyCaps(address[] calldata markets, uint256[] calldata newSupplyCaps) external
```

##### Parameters

| Name         | Type        | Description                                                                                     |
| ------------ | ----------- | ----------------------------------------------------------------------------------------------- |
| markets      | `address[]` | The vToken market addresses to adjust supply caps on.                                           |
| newSupplyCaps| `uint256[]` | The new supply cap values. Each must be ≤ current cap (equality is a no-op; greater reverts).  |

##### Behavior

Identical to `setMarketBorrowCaps` but operates on supply caps.

##### Access Requirements

- ACM permission required: `setMarketSupplyCaps(address[],uint256[])`

##### Errors

- `EmptyArray` if `markets` is empty
- `ArrayLengthMismatch` if `markets` and `newSupplyCaps` have different lengths
- `CapExceedsCurrent` if any new cap is strictly greater than the current cap
- `MarketsOnDifferentComptrollers` if the markets do not share one Comptroller

##### Events

- `SupplyCapsDecreased` emitted when at least one cap was actually decreased

---

#### resetCFSnapshot

Reset the stored CF/LT snapshot for a market. Called by governance as part of a recovery VIP after restoring collateral factors.

```solidity
function resetCFSnapshot(address market) external
```

##### Parameters

| Name   | Type      | Description                                           |
| ------ | --------- | ----------------------------------------------------- |
| market | `address` | The vToken market address whose CF snapshot to clear. |

##### Behavior

Clears `poolCFs` and `poolLTs` for all relevant pools (all pools on Diamond; pool 0 on IL). Does not touch cap snapshots. After this call, the next `decreaseCF` call will capture a fresh pre-incident value.

##### Access Requirements

- ACM permission required: `resetCFSnapshot(address)`

##### Events

- `CFSnapshotReset` emitted on success

---

#### resetCFSnapshot (single pool)

Reset the stored CF/LT snapshot of a market in one pool only. Called by governance after restoring the collateral factor of one pool while other pools of the same market stay tightened, so their snapshots are kept.

```solidity
function resetCFSnapshot(address market, uint96 poolId) external
```

##### Parameters

| Name   | Type      | Description                                           |
| ------ | --------- | ----------------------------------------------------- |
| market | `address` | The vToken market address whose CF snapshot to clear. |
| poolId | `uint96`  | The pool ID (0 for the core pool, >0 for e-mode pools). |

##### Behavior

Clears `poolCFs[poolId]` and `poolLTs[poolId]` for the market and leaves the snapshots of every other pool in place. Does not touch cap snapshots. Reverts with `NotSupportedOnRemoteChain` on remote (IL) instances. Added in [`venus-periphery` v1.5.0](https://github.com/VenusProtocol/venus-periphery/tree/v1.5.0/contracts/EmergencyBrake) and live on BNB Chain since [VIP-683](https://app.venus.io/#/governance/proposal/683?chainId=56), which upgraded EBrake to implementation [`0x0e18f3CA31080fBeF44378372Ec8602fA64cBC63`](https://bscscan.com/address/0x0e18f3CA31080fBeF44378372Ec8602fA64cBC63).

##### Access Requirements

- ACM permission required: `resetCFSnapshot(address,uint96)`

##### Events

- `PoolCFSnapshotReset(market, poolId)` emitted on success

---

#### resetBorrowCapSnapshot

Reset the stored borrow cap snapshot for a market. Called by governance after restoring the borrow cap.

```solidity
function resetBorrowCapSnapshot(address market) external
```

##### Parameters

| Name   | Type      | Description                                                    |
| ------ | --------- | -------------------------------------------------------------- |
| market | `address` | The vToken market address whose borrow cap snapshot to clear.  |

##### Behavior

Clears `borrowCap` and sets `borrowCapSnapshotted = false`. Does not touch supply cap or CF snapshots.

##### Access Requirements

- ACM permission required: `resetBorrowCapSnapshot(address)`

##### Events

- `BorrowCapSnapshotReset` emitted on success

---

#### resetSupplyCapSnapshot

Reset the stored supply cap snapshot for a market. Called by governance after restoring the supply cap.

```solidity
function resetSupplyCapSnapshot(address market) external
```

##### Parameters

| Name   | Type      | Description                                                    |
| ------ | --------- | -------------------------------------------------------------- |
| market | `address` | The vToken market address whose supply cap snapshot to clear.  |

##### Behavior

Clears `supplyCap` and sets `supplyCapSnapshotted = false`. Does not touch borrow cap or CF snapshots.

##### Access Requirements

- ACM permission required: `resetSupplyCapSnapshot(address)`

##### Events

- `SupplyCapSnapshotReset` emitted on success

---

#### getMarketCFSnapshot

Read the stored collateral factor and liquidation threshold snapshot for a market in a specific pool.

```solidity
function getMarketCFSnapshot(address market, uint96 poolId) external view returns (uint256 cf, uint256 lt)
```

##### Parameters

| Name   | Type      | Description                                                        |
| ------ | --------- | ------------------------------------------------------------------ |
| market | `address` | The vToken market address.                                         |
| poolId | `uint96`  | The pool ID (0 for IL chains or the core pool on Diamond).         |

##### Return Values

| Name | Type      | Description                                                                          |
| ---- | --------- | ------------------------------------------------------------------------------------ |
| cf   | `uint256` | The collateral factor stored before EBrake decreased it. 0 if no snapshot exists.   |
| lt   | `uint256` | The liquidation threshold at the time of the snapshot. 0 if no snapshot exists.     |

---

### Events

| Event                  | Parameters                                                    | Description                                                   |
| ---------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `ActionsPaused`        | `caller`, `markets[]`, `actions[]`                            | Emitted when actions are batch-paused on markets.             |
| `ActionPaused`         | `caller`, `market`, `action`                                  | Emitted when a single action is paused on a market.           |
| `FlashLoanPaused`      | `caller`                                                      | Emitted when flash loans are paused (BSC only).               |
| `PoolBorrowDisabled`   | `caller`, `poolId`, `market`                                  | Emitted when pool-level borrow is disabled (BSC only).        |
| `FlashLoanAccessRevoked`| `caller`, `account`                                          | Emitted when an account's flash loan access is revoked (BSC only). |
| `HubPaused`            | `caller`, `hub`                                               | Emitted when a Liquidity Hub is paused.                       |
| `HubYieldGroupPaused`  | `caller`, `hub`, `yieldGroup`                                 | Emitted when one Hub Source is paused.                        |
| `HubResourcePaused`    | `caller`, `yieldGroup`, `resource`                            | Emitted when one resource inside a Source is paused.          |
| `CollateralFactorDecreased` | `caller`, `market`, `poolId`, `newCF`                   | Emitted per pool where CF was actually decreased.             |
| `BorrowCapsDecreased`  | `caller`, `markets[]`, `newBorrowCaps[]`                      | Emitted when at least one borrow cap was decreased.           |
| `SupplyCapsDecreased`  | `caller`, `markets[]`, `newSupplyCaps[]`                      | Emitted when at least one supply cap was decreased.           |
| `CFSnapshotReset`      | `market`                                                      | Emitted when a market's CF/LT snapshot is cleared.            |
| `BorrowCapSnapshotReset`| `market`                                                     | Emitted when a market's borrow cap snapshot is cleared.       |
| `SupplyCapSnapshotReset`| `market`                                                     | Emitted when a market's supply cap snapshot is cleared.       |

### Errors

| Error                       | Parameters                                          | Description                                                                          |
| --------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `ForbiddenAction`           | `action`                                            | A forbidden action (REPAY, SEIZE, etc.) was passed to batch pause.                   |
| `ZeroAddress`               | —                                                   | A zero address was passed where a valid address is required.                         |
| `MarketNotListed`           | `poolId`, `market`                                  | The market is not listed in the given pool.                                          |
| `SetCollateralFactorFailed` | `errorCode`                                         | `setCollateralFactor` returned a non-zero error code (Diamond only).                 |
| `EmptyArray`                | —                                                   | An empty array was passed where at least one element is required.                    |
| `ArrayLengthMismatch`       | `expected`, `actual`                                | Array lengths do not match.                                                          |
| `CapExceedsCurrent`         | `market`, `currentCap`, `requestedCap`              | Attempted to set a cap higher than the current value.                                |
| `NotSupportedOnRemoteChain`| —                                                   | The pool-specific `decreaseCF` overload was called on a remote-chain deployment.                  |
| `MarketsOnDifferentComptrollers` | `expected`, `actual` | A pause or cap batch contains markets belonging to different Comptrollers. |
| `CFExceedsCurrent`          | `market`, `poolId`, `currentCF`, `requestedCF`      | Attempted to set a collateral factor higher than the current value.                  |

### Security Considerations

#### Access Control

Privileged EBrake mutators require an explicit Venus ACM grant for their exact signature. Public view functions such as `getMarketCFSnapshot` are ungated, and `initialize` is protected by one-time initialization rather than ACM. The set of mutator grants differs between BSC and non-BSC chains: Diamond-only functions (`pauseFlashLoan`, `disablePoolBorrow`, `revokeFlashLoanAccess`, `decreaseCF(address,uint96,uint256)`) are not intended for IL chains. The three Hub forwarders need two grants, not one: the caller's grant on EBrake, and EBrake's own grant on the target, which is `pauseHub()` or `pauseYieldGroup(address)` on the Hub and `pauseResource(address)` on the Source. Liquidity Hubs exist only on BNB Chain.

For Spoke markets, VIP-680 granted EBrake four wildcard Comptroller permissions: `setActionsPaused(address[],uint256[],bool)`, `setCollateralFactor(address,uint256,uint256)`, `setMarketBorrowCaps(address[],uint256[])` and `setMarketSupplyCaps(address[],uint256[])`. These cover newly added Spoke pools as well. The redundant Core-specific `setCollateralFactor(address,uint256,uint256)` grant was revoked; EBrake's other Core-specific grants were retained. A caller still needs its own permission on EBrake before EBrake can use those downstream grants.

#### Snapshot Integrity

EBrake uses first-write-wins snapshots to capture the pre-incident state:

- CF/LT snapshots: `_snapshotCF` only writes if `poolCFs[poolId] == 0` and `currentCF > 0`. If the CF was already 0 before EBrake acted, nothing is recorded.
- Cap snapshots: written only on the first actual decrease (equality skipped to avoid polluting the snapshot with a no-op call).
- Each snapshot type (CF, borrow cap, supply cap) is independent and has its own reset function. Resetting one does not affect the others.

#### Collateral Factor vs Liquidation Threshold

EBrake decreases CF but always preserves LT when calling `setCollateralFactor`. This is intentional:

- Decreasing CF does not directly lower LT or make an account liquidatable by itself, but it can reduce available liquidity and restrict later borrow or redeem operations for existing accounts.
- Decreasing LT would instantly make previously healthy positions liquidatable, harming innocent users.

Recovery VIPs may restore both CF and LT to their original values, which is why both are included in the snapshot.

#### Per-Pool vs Global Borrow Disable (BSC)

On BSC there are two independent borrow flags:

1. **Global pause** (`pauseBorrow` → `_actionPaused[market][BORROW]`): applies across every pool for the market.
2. **Per-pool disable** (`disablePoolBorrow` → `isBorrowAllowed[poolId][market]`): applies only to the targeted pool, leaving other pools unaffected.

Both flags must allow borrowing for borrows to actually proceed. A recovery VIP must clear both flags if both were set by EBrake.

### Deployment

EBrake is deployed behind a `TransparentUpgradeableProxy`. The implementation constructor fixes `COMPTROLLER` and `IS_REMOTE_CHAIN`, so every proxy-to-implementation mapping must use an implementation built for that network and Comptroller family. On the documented BSC deployment `IS_REMOTE_CHAIN = false`; remote-chain deployments use `true`. This flag does not prevent the BSC instance from routing market-level actions to Spoke Comptrollers.

#### BNB Chain Mainnet

| Contract            | Address                                                                                                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| EBrake (Proxy)      | [`0x35eBaBB99c7Fb7ba0C90bCc26e5d55Cdf89C23Ec`](https://bscscan.com/address/0x35eBaBB99c7Fb7ba0C90bCc26e5d55Cdf89C23Ec)       |
| EBrake (Implementation) | [`0x0e18f3CA31080fBeF44378372Ec8602fA64cBC63`](https://bscscan.com/address/0x0e18f3CA31080fBeF44378372Ec8602fA64cBC63)   |
| BStockPauseSentinel (Proxy) | [`0x0beAb536E620D094E1DddFe7f01D310F38390082`](https://bscscan.com/address/0x0beAb536E620D094E1DddFe7f01D310F38390082) |

#### BNB Chain Testnet

| Contract            | Address                                                                                                                                          |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| EBrake (Proxy)      | [`0x957c09e3Ac3d9e689244DC74307c94111FBa8B42`](https://testnet.bscscan.com/address/0x957c09e3Ac3d9e689244DC74307c94111FBa8B42)                   |
| EBrake (Implementation) | [`0xAC54A4D148690b7FDA22B1D29c4439aCBF668fb2`](https://testnet.bscscan.com/address/0xAC54A4D148690b7FDA22B1D29c4439aCBF668fb2)           |

The testnet proxy still points at the implementation above, which does not have `resetCFSnapshot(address,uint96)`. The v1.5.0 testnet implementation [`0x73ab4fbfA8d04041ADc25Dd0151F8274191eCd24`](https://testnet.bscscan.com/address/0x73ab4fbfA8d04041ADc25Dd0151F8274191eCd24) is deployed but the proxy has not been upgraded to it.

### Audits

Published EBrake and DeviationSentinel audit reports are indexed in the [`venus-periphery` v1.5.0 release](https://github.com/VenusProtocol/venus-periphery/tree/v1.5.0/audits), which carries the same reports as v1.4.0, including the HashDit reports on the Hub pause forwarders and `HubNavDeviationSentinel`, and on the Spoke EBrake changes and `BStockPauseSentinel`. A report's scope and reviewed commit should be checked against the current proxy implementation.
