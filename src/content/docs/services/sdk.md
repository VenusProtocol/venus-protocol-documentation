---
title: "SDK"
description: "A TypeScript SDK to read Venus markets and positions, and to build transactions on BNB Chain."
---

The **Venus SDK** is a TypeScript library for wallets, apps and bots that integrate Venus on BNB Chain. It does two things:

* **Reads data:** markets, limits, APYs and account positions, for every product.
* **Builds transactions:** it checks an action, simulates it when the RPC allows it, and returns the transactions to sign.

:::note
The SDK never holds a private key and never sends a transaction. Your app signs and sends what the SDK returns.
:::

## Supported products

| Product | Name in the SDK | Actions |
| --- | --- | --- |
| Core Pool | `core` | supply, withdraw, borrow, repay, turn collateral on or off |
| [Hub-funded spoke pools](/whats-new/hub-funded-spoke-pools) | `spoke` | supply, withdraw, borrow, repay, turn collateral on |
| [Liquidity Hub](/whats-new/liquidity-hub) | `liquidityHub` | supply, withdraw |
| [Fixed Term Vaults](/whats-new/fixed-rate-vaults) | `institutionalVault` | supply, withdraw |

In a hub-funded spoke pool, users supply collateral and borrow assets funded by the Liquidity Hub. Only allowlisted accounts can supply the assets that are borrowed. Some collateral markets have an allowlist too: check `details.supplyAllowlistEnabled`.

The SDK works on BNB Chain mainnet (chain ID 56) and testnet (chain ID 97). Any other chain throws an error.

## Install

```bash
npm install @venusprotocol/sdk viem
```

[viem](https://viem.sh) is the library the SDK uses to talk to the chain. Use version 2.39.3 or a later 2.x. The SDK needs Node.js 20 or later and is an ES module, so load it with `import`.

## Create a client

```ts
import { createVenusClient } from "@venusprotocol/sdk";

const venus = createVenusClient({
  chainId: 56,
  rpcUrl: "https://bsc-dataseed.bnbchain.org",
});
```

If your app already has a viem public client, pass it instead: `createVenusClient({ publicClient })`. Its `chain` must be BNB Chain mainnet or testnet.

## Read data

| Function | Returns |
| --- | --- |
| `getProducts()` | Every product with its markets. Can be filtered by `product`, `asset` and `status`. Each spoke pool is its own entry, with `collateralMarkets` and `liquidityMarkets` instead of `markets`. |
| `getMarkets({ addresses })` | The markets at the given addresses. Match them by `address`, not by position: a Comptroller address returns all its markets, and a Hub can also add its Core Pool market. |
| `getAccountSummary({ accounts })` | For each account: net worth, net APY, and the positions in each product. The Core Pool and each spoke pool have their own health factor. Take totals from `overview`. Do not add up the products: Hub shares held in the Core Pool appear under both. |

The **health factor** shows how close an account with debt is to liquidation. Below 1, the account can be liquidated. `health` is missing when there is no debt, or when it cannot be calculated. If `borrowedUsd` is `0n`, there is no debt. Otherwise show the health factor as unknown, not as safe.

Deprecated markets and closed vaults are left out of `getProducts` and `getAccountSummary` by default. A position that still has debt is always shown. Pass `includeDeprecated: true` to `getAccountSummary` to include the rest, which also adds them to the net worth.

This example lists every market with its APYs:

```ts
for (const entry of await venus.getProducts()) {
  const markets =
    entry.product === "spoke" ? [...entry.collateralMarkets, ...entry.liquidityMarkets] : entry.markets;
  for (const m of markets) {
    console.log(entry.product, m.asset.symbol, m.address, m.supplyApy?.total, m.borrowApy?.total);
  }
}
```

This example shows the net worth and health factors of an account:

```ts
import { formatUnits } from "viem";

const [summary] = await venus.getAccountSummary({
  accounts: ["0x62FEDc54F855661642223085437a5B93D0b7887B"],
});

const netWorth = summary?.overview.netWorthUsd;
console.log("Net worth:", netWorth === undefined ? "unknown" : formatUnits(netWorth, 18));

for (const { product, pool, health, borrowedUsd } of summary?.products ?? []) {
  if (health && health.healthFactor !== null) console.log(product, pool, formatUnits(health.healthFactor, 18));
  else console.log(product, pool, borrowedUsd === 0n ? "no debt" : "unknown");
}
```

Each Core Pool market is a contract called a vToken. This example reads the USDT market, vUSDT:

```ts
const markets = await venus.getMarkets({
  addresses: ["0xfD5840Cd36d94D7229439859C0112a4185BC0255"], // vUSDT, BNB Chain mainnet
});

for (const market of markets) {
  if ("error" in market) console.error(market.address, market.error);
  else console.log(market.asset.symbol, market.status, market.supplyApy?.total);
}
```

An address that cannot be read returns an `error` in its place, and the other addresses still work. If the RPC request itself fails, the call throws.

### Units

| Value | Format |
| --- | --- |
| Token amounts | `bigint` in the token's smallest unit |
| USD values and health factors | `bigint` with 18 decimals |
| APYs | Number in percent: `5.2` means 5.2% |
| Collateral factors and liquidation thresholds | `bigint` with 18 decimals: `10^18` means 100% |
| APYs in an action's `preview` | `bigint` in percent, with 18 decimals |

Until a Fixed Term Vault settles, its `supplyApy` is the Target APR after the reserve factor, which is not guaranteed. After that, it is the rate the vault paid, when the Venus API has it. It can be `undefined`, for example for a failed vault.

### Missing values

Balances, limits and prices are read from the chain. Most APYs come from the [Venus API](/services/api). When a price or an APY cannot be read, its value is `undefined`. Show it as unknown, not as 0. If only some APYs are missing, the account's net APY counts those positions as 0.

## Build a transaction

Call an action on its product, such as `venus.core.supply` or `venus.liquidityHub.withdraw`. An action takes:

* `account`: the user's address.
* `market`: the address of the vToken, Hub or vault. `getProducts()` returns these addresses.
* `amount`: an exact amount, `"max"` or `"safeMax"`. An exact amount is in the asset, not in vTokens or shares. See [max and safeMax](#max-and-safemax).

It returns:

| Field | Meaning |
| --- | --- |
| `issues` | Why the action cannot go through, each with a `code` and a `message`. |
| `transactions` | The transactions to send, in order. Empty when there is an issue. |
| `preview` | The position `before` and `after` the action, such as the balance and health factor. In `after`, rewards, Prime and Liquidity Hub APYs are still today's rates. |
| `limits` | The `max` and `safeMax` amounts, and what sets each limit. |
| `meta` | The block the data was read at, and whether the transactions were simulated. |

A call can also throw, for example when the RPC fails, so handle errors as well as `issues`.

### Example: supply 100 USDT

```ts
import { parseUnits, type Account, type Chain, type Transport, type WalletClient } from "viem";

async function supplyUsdt(wallet: WalletClient<Transport, Chain, Account>) {
  const account = wallet.account.address;

  const { issues, transactions } = await venus.core.supply({
    account,
    market: "0xfD5840Cd36d94D7229439859C0112a4185BC0255", // vUSDT, BNB Chain mainnet
    amount: parseUnits("100", 18),
  });

  if (issues.length > 0) {
    throw new Error(issues.map((issue) => issue.message).join(", "));
  }

  for (const { to, data, value } of transactions) {
    const estimate = await venus.publicClient.estimateGas({ account, to, data, value });
    const gas = (estimate * 135n) / 100n; // 35% margin
    const hash = await wallet.sendTransaction({ to, data, value, gas });
    const receipt = await venus.publicClient.waitForTransactionReceipt({ hash });
    if (receipt.status !== "success") throw new Error(`Transaction reverted: ${hash}`);
  }
}
```

`wallet` is your app's viem wallet client, on the same chain as the `venus` client. The address and the 18 decimals above are for mainnet. On testnet, USDT has 6 decimals, so use `parseUnits("100", 6)` with the [testnet vUSDT address](/deployed-contracts/markets#bnb-chain-testnet-test-only).

For BNB, use the vBNB market. It needs no approval, and the amount is in the transaction's `value`.

When you send the transactions:

* **Keep the order.** Wait for each one to confirm before you send the next. An approval comes before the action that needs it.
* **Send them soon.** Prices and interest keep moving. If one fails, stop and call the action again.
* **Add a gas margin.** Interest can be added between the estimate and the block, which costs more gas.
* **Read the position again at the end.** Some Core Pool calls can fail without reverting, so the receipt still says `success`.

### Borrow, repay and withdraw

Each call below is a separate example and only builds the transactions. Check `issues` and send `transactions` as in the supply example, which also imports `parseUnits`. A borrow needs [collateral](#collateral) in the account first.

```ts
const account = "0x62FEDc54F855661642223085437a5B93D0b7887B"; // the user's address
const market = "0xfD5840Cd36d94D7229439859C0112a4185BC0255"; // vUSDT, BNB Chain mainnet

const borrow = await venus.core.borrow({ account, market, amount: parseUnits("50", 18) });
const repay = await venus.core.repay({ account, market, amount: "max" });
const withdraw = await venus.core.withdraw({ account, market, amount: "safeMax" });
```

Use `"max"` to repay a whole debt. An exact amount leaves behind the interest added before the transaction lands. For a token, the wallet must hold the debt plus about 10 minutes of interest. For BNB, it must hold the debt plus 0.01%, and another 0.001 BNB for gas. If it holds less, `"max"` can leave some debt and return no issue, so read the debt again afterwards.

### Collateral

Some actions also turn collateral on. Collateral can be liquidated when the account has debt.

A Liquidity Hub supply has two modes. `"direct"`, the default, keeps the Hub shares, called [vhTokens](/technical-reference/reference-liquidity-hub/vhtoken), in the wallet. `"wrapped"` places them in the Core Pool as collateral.

| Product | When collateral is turned on |
| --- | --- |
| Core Pool | On a supply with `collateral: true`, on any borrow from that market, or with `enableCollateral`. Once on, everything supplied to that market counts as collateral, including later supplies. Turn it off with `setCollateral` and `amount: "off"`. Turning it off is refused while the market has debt, or when the other collateral does not cover the borrows. |
| Hub-funded spoke pools | On a supply to a collateral market, or with `enableCollateral`. The SDK cannot turn it off, so withdraw the asset instead. |
| Liquidity Hub | On a supply with `mode: "wrapped"`, for a Hub that has a Core Pool market. |

## max and safeMax

* **`max`** is the largest amount that passes the SDK's checks now. It looks at the wallet balance, the position, the market's supply and borrow caps, the tokens the market can pay out, and how much the account can still borrow.
* **`safeMax`** is the same amount, lowered when needed to keep the health factor at 1.3 or above. To use another value, pass `targetHealthFactor` with 18 decimals, for example `parseUnits("1.5", 18)`. It cannot be below 1. It changes only `safeMax`: an exact amount or `"max"` can take the health factor below it.

Use `safeMax` when a user borrows, or withdraws collateral that backs a debt. `max` can leave the account close to liquidation, and a small price move before the transaction lands can make it revert. If the health factor is already below the target, `safeMax` is 0 for these actions and the call returns an issue. For a Liquidity Hub withdrawal, it can still include the shares in the wallet.

To read the limits without building a transaction, use `maxSupply`, `maxWithdraw`, `maxBorrow` or `maxRepay`.

For a BNB supply or repay, `max` leaves 0.001 BNB in the wallet for gas.

## Approvals

The SDK adds an approval only when the current one is too low.

:::caution
Token approvals are for an unlimited amount. The approved contract can move that token from the wallet until the approval is revoked. To approve less, send your own `approve` to the contract listed below before you call the action. To repay a whole debt with `"max"`, approve at least the wallet's whole balance of the token. Otherwise the SDK asks for an unlimited approval.
:::

The approved contract is the `spender` in the approval's `data`:

* **The market, Hub or vault:** for most actions.
* **The [CollateralGateway](/technical-reference/reference-technical-articles/collateral-gateway):** for a `"wrapped"` supply, for a Hub withdrawal that uses shares in the Core Pool, and for a supply that turns on collateral in some spoke pools.

To revoke a token approval, call `approve(spender, 0)` on the token.

A Liquidity Hub withdrawal that uses shares held in the Core Pool can also need a **delegate approval**, returned with `kind: "delegate"`. It lets the CollateralGateway withdraw and borrow for the account in almost every Core Pool market, but not in vBNB, with no amount limit and no end date. The SDK uses it only to withdraw the Hub shares, and does not revoke it afterwards.

To revoke the delegate approval, call [`updateDelegate(gateway, false)`](/technical-reference/reference-core-pool/comptroller/diamond/facets/market-facet#updatedelegate) on the Core Pool Comptroller from the user's account. The call reverts if the approval is not active. It does not revoke token approvals. The Comptroller address is in Deployed markets ([mainnet](/deployed-contracts/markets#core-pool), [testnet](/deployed-contracts/markets#bnb-chain-testnet-test-only)), and the gateway address is in Periphery ([mainnet](/deployed-contracts/periphery#bnb-chain-mainnet), [testnet](/deployed-contracts/periphery#bnb-chain-testnet-test-only)).

## Before you go live

* **Simulation:** the SDK tests the transactions with `eth_simulateV1`, which some RPCs do not support. `meta.simulated` is then `false` and `preview.after` is `null`. If there are also no issues, use another RPC or test the transactions yourself before the user signs.
* **Liquidity Hub slippage:** a `"wrapped"` supply, and a withdrawal that uses shares in the Core Pool, revert if the result is more than 0.5% below the expected amount. Other Hub actions have no such check.
* **Country restrictions:** the SDK does not block anyone. In each market's `restrictions`, `restricted` and `gated` say whether any country is listed, and `restrictedCountries` and `gatedCountries` list them. Check the user's country in your app. When a flag is `"unknown"`, the lists are missing. Do not treat it as not restricted. These lists cover the token only. A Fixed Term Vault has its own [eligibility rules](#fixed-term-vaults), so `restricted: false` does not mean that the user can supply to it.
* **Contract wallets and BNB:** the BNB market sends BNB with only 2300 gas. A contract wallet that needs more gas to receive BNB cannot withdraw or borrow BNB, or repay a whole BNB debt with `"max"`. Safe 1.3.0 and 1.4.1 wallets can do all of these.

### Fixed Term Vaults

* **Supply:** a vault accepts funds only while its `status` is `open` and it is not paused.
* **Lock:** supplied funds are locked until the vault has matured, failed or been liquidated. This can be later than the planned date, because withdrawals stay closed while the institution still owes. A complete pause also blocks withdrawals.
* **Risk:** capital is at risk. Principal and interest are not guaranteed. See the [Supplier Guide](/guides/fixed-rate-vaults/supplier-guide).
* **Eligibility:** before the user supplies, show the vault's `details.disclaimer` and link the current [Terms of Use](https://app.venus.io/#/fixed-term-vault-terms-of-use). They list who cannot take part.
* **Consent:** to record on chain that the user accepted the disclaimer, import `consentHashOf` from the SDK and pass `consentHash: consentHashOf(text)`, where `text` is the disclaimer you showed. The SDK gives no warning when `consentHash` is missing. Some older vaults do not support it and the supply fails, so leave it out for them.

The full reference, with every option and more examples, is in the [package README](https://www.npmjs.com/package/@venusprotocol/sdk).
