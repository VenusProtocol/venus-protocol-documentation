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

In a hub-funded spoke pool, users supply the collateral assets. The assets they borrow come from the Liquidity Hub, so those markets accept supply only from an allowlist.

The SDK works on BNB Chain mainnet (chain ID 56) and testnet (chain ID 97). Any other chain throws an error.

## Install

```bash
npm install @venusprotocol/sdk viem
```

[viem](https://viem.sh) is the library the SDK uses to talk to the chain. The SDK needs Node.js 20 or later and is an ES module, so load it with `import`.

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
| `getMarkets({ addresses })` | The markets at the given addresses. |
| `getAccountSummary({ accounts })` | For each account: net worth, net APY, and the positions in each product. The Core Pool and each spoke pool have their own health factor. |

The **health factor** shows how close an account with debt is to liquidation. Below 1, it can be liquidated.

Deprecated markets and closed vaults are left out of `getProducts` and `getAccountSummary` by default. A position that still has debt is always shown. Pass `includeDeprecated: true` to `getAccountSummary` to include the rest, which also adds them to the net worth.

Each Core Pool market is a contract called a vToken. This example reads the USDT market, vUSDT:

```ts
const markets = await venus.getMarkets({
  addresses: ["0xfD5840Cd36d94D7229439859C0112a4185BC0255"], // vUSDT
});

for (const market of markets) {
  if ("error" in market) console.error(market.address, market.error);
  else console.log(market.asset.symbol, market.status, market.supplyApy?.total);
}
```

An address that cannot be read returns an `error` in its place, and the other addresses still work.

### Units

| Value | Format |
| --- | --- |
| Token amounts | `bigint` in the token's smallest unit |
| USD values and health factors | `bigint` with 18 decimals |
| APYs | Number in percent: `5.2` means 5.2% |
| APYs in an action's `preview` | `bigint` in percent, with 18 decimals |

### Missing values

Balances, limits and prices are read from the chain. Most APYs come from the [Venus API](/services/api). When a price or an APY cannot be read, its value is `undefined`. Show it as unknown, not as 0. If only some APYs are missing, the account's net APY counts those positions as 0.

## Build a transaction

Call an action on its product, such as `venus.core.supply` or `venus.liquidityHub.withdraw`. An action takes:

* `account`: the user's address.
* `market`: the address of the vToken, Hub or vault. `getProducts()` returns these addresses.
* `amount`: an exact amount, `"max"` or `"safeMax"`. See [max and safeMax](#max-and-safemax).

It returns:

| Field | Meaning |
| --- | --- |
| `issues` | Why the action cannot go through, each with a `code` and a `message`. |
| `transactions` | The transactions to send, in order. Empty when there is an issue. |
| `preview` | The position `before` and `after` the action, such as the balance and health factor. |
| `limits` | The `max` and `safeMax` amounts, and what sets each limit. |
| `meta` | The block the data was read at, and whether the transactions were simulated. |

### Example: supply 100 USDT

```ts
import { parseUnits, type Account, type Chain, type Transport, type WalletClient } from "viem";

async function supplyUsdt(wallet: WalletClient<Transport, Chain, Account>) {
  const account = wallet.account.address;

  const { issues, transactions } = await venus.core.supply({
    account,
    market: "0xfD5840Cd36d94D7229439859C0112a4185BC0255", // vUSDT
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

`wallet` is your app's viem wallet client, on the same chain as the `venus` client. The vUSDT address above is for mainnet. Testnet addresses are in [Deployed markets](/deployed-contracts/markets).

When you send the transactions:

* **Keep the order.** Wait for each one to confirm before you send the next. An approval comes before the action that needs it.
* **Send them soon.** Prices and interest keep moving. If one fails, stop and call the action again.
* **Add a gas margin.** Interest can be added between the estimate and the block, which costs more gas.
* **Read the position again at the end.** Some Core Pool calls can fail without reverting, so the receipt still says `success`.

### Borrow, repay and withdraw

These calls only build the transactions. Check `issues` and send `transactions` as in the supply example. `account` is the user's address. A borrow needs [collateral](#collateral) in the account first.

```ts
const market = "0xfD5840Cd36d94D7229439859C0112a4185BC0255"; // vUSDT

const borrow = await venus.core.borrow({ account, market, amount: parseUnits("50", 18) });
const repay = await venus.core.repay({ account, market, amount: "max" });
const withdraw = await venus.core.withdraw({ account, market, amount: "safeMax" });
```

Use `"max"` to repay a whole debt. An exact amount leaves behind the interest added before the transaction lands. The wallet must hold the debt plus about 10 minutes of interest. If it holds less, `"max"` leaves some debt and returns no issue, so read the debt again afterwards.

### Collateral

Some actions also turn collateral on. Collateral can be liquidated when the account has debt.

| Product | When collateral is turned on |
| --- | --- |
| Core Pool | On a supply with `collateral: true`, on any borrow from that market, or with `enableCollateral`. Turn it off with `setCollateral` and `amount: "off"`. |
| Hub-funded spoke pools | On a supply to a collateral market, or with `enableCollateral`. The SDK cannot turn it off, so withdraw the asset instead. |
| Liquidity Hub | On a supply with `mode: "wrapped"`, for a Hub that has a Core Pool market. It places the Hub shares, called [vhTokens](/technical-reference/reference-liquidity-hub/vhtoken), in the Core Pool as collateral. The default, `"direct"`, keeps them in the wallet. |

## max and safeMax

* **`max`** is the largest amount that passes the SDK's checks now. It looks at the wallet balance, the position, the market's supply and borrow caps, the tokens the market can pay out, and how much the account can still borrow.
* **`safeMax`** is the same amount, lowered when needed to keep the health factor at 1.3 or above. To use another value, pass `targetHealthFactor` with 18 decimals, for example `parseUnits("1.5", 18)`. It cannot be below 1.

Use `safeMax` when a user borrows, or withdraws collateral that backs a debt. `max` can leave the account close to liquidation, and a small price move before the transaction lands can make it revert.

`targetHealthFactor` only changes `safeMax`. An exact amount or `"max"` can take the health factor below it.

To read the limits without building a transaction, use `maxSupply`, `maxWithdraw`, `maxBorrow` or `maxRepay`.

For a BNB supply or repay, `max` leaves 0.001 BNB in the wallet for gas. If the rest does not cover the whole debt, some debt stays.

## Approvals

The SDK adds an approval only when the current one is too low.

:::caution
Token approvals are for an unlimited amount. The approved contract can move that token from the wallet until the approval is revoked. To approve less, send your own `approve` for the same contract before you call the action. To repay a whole debt with `"max"`, that approval must cover the wallet's whole balance of the token, or the SDK still asks for an unlimited one.
:::

A Liquidity Hub withdrawal that uses shares held in the Core Pool can also need a **delegate approval**, returned with `kind: "delegate"`. It lets the [CollateralGateway](/technical-reference/reference-technical-articles/collateral-gateway) contract withdraw and borrow for the account in every Core Pool market, with no amount limit and no end date. The SDK uses it only to withdraw the Hub shares, and does not revoke it afterwards.

To revoke the approval, call [`updateDelegate(gateway, false)`](/technical-reference/reference-core-pool/comptroller/diamond/facets/market-facet) on the Core Pool Comptroller. The Comptroller address is in [Deployed markets](/deployed-contracts/markets), and the gateway address is in [Periphery](/deployed-contracts/periphery).

## Before you go live

* **Simulation:** the SDK tests the transactions with `eth_simulateV1`. Some RPCs do not support it. The transactions are then returned without a test, `meta.simulated` is `false` and `preview.after` is `null`.
* **Liquidity Hub slippage:** two actions revert if the result is more than 0.5% below the expected amount: a `"wrapped"` supply, and a withdrawal that uses shares in the Core Pool. A `"direct"` supply, and a withdrawal that uses only shares in the wallet, have no such check.
* **Country restrictions:** the SDK does not block anyone. In each market's `restrictions`, `restricted` and `gated` say whether any country is listed, and `restrictedCountries` and `gatedCountries` list them. Check the user's country in your app. When a flag is `"unknown"`, the lists are missing. Do not treat it as not restricted.
* **Fixed Term Vault lock:** a deposit is locked until the vault has matured, failed or been liquidated. This can be later than the planned date, because withdrawals stay closed while the institution still owes. Principal and interest are not guaranteed.
* **Fixed Term Vault consent:** show the vault's `details.disclaimer` before a deposit. To record on chain that the user accepted it, import `consentHashOf` from the SDK and pass `consentHash: consentHashOf(text)`, where `text` is what you showed. Some older vaults do not support this and the deposit fails, so leave `consentHash` out for them. The SDK gives no warning when it is missing.

The full reference, with every option and more examples, is in the [package README](https://www.npmjs.com/package/@venusprotocol/sdk).
