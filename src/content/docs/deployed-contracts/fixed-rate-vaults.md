---
title: "Fixed Term Vaults"
---

Core contracts for the Fixed Term Vaults system. Each institution's vault is deployed as an EIP-1167 clone by governance via `createVault(...)` on `InstitutionalVaultController`. The canonical, always-current list of deployed vaults lives on-chain — query the controller's `allVaults` array (or the `VaultCreated` event log). The vaults known at the time of writing are listed below for convenience.

The stable implementation and deployment baseline is [`fixed-rate-vaults` v1.0.0](https://github.com/VenusProtocol/fixed-rate-vaults/tree/v1.0.0). Proxy implementations, vault state, terms, balances, pause levels, owners, permissions, and liquidation whitelists can change. Verify the live controller, vault, and adapter before interacting.

:::caution
The mainnet vault list and states below are a checkpoint at BNB block `141708888` (December 27, 2026), not an offer. `allVaultsLength()` returned nine. At the checkpoint vault `9` is in `Lock` (funds committed, interest accruing), and every other vault is either `Matured` (the original term has ended and settlement is complete) or `Closed` (governance delisted it with `closeVault()`, and all of its operations are blocked). The state changes as time and governance actions advance the state machine; the full list of states is the `VaultState` enum in the source. The testnet section is **Test-only**.
:::

## BNB Chain Mainnet

### Fixed Term Vaults Contracts

* InstitutionalVaultController (proxy): [`0x6D9e91cB766259af42619c14c994E694E57e6E85`](https://bscscan.com/address/0x6D9e91cB766259af42619c14c994E694E57e6E85)
* InstitutionPositionToken: [`0x3Ed56f6937fc8549f9325405d1e8E650739647Fa`](https://bscscan.com/address/0x3Ed56f6937fc8549f9325405d1e8E650739647Fa)
* LiquidationAdapter (proxy): [`0x17A6222fB8b4b6D852cA54f5bc376a6A2c6224Bd`](https://bscscan.com/address/0x17A6222fB8b4b6D852cA54f5bc376a6A2c6224Bd)

#### Deployed vaults

* Matrixdock vault, position token ID `1` (**Matured** at the checkpoint): [`0x7D80A10bEdD13638888e7A946B82878E21fbB820`](https://bscscan.com/address/0x7D80A10bEdD13638888e7A946B82878E21fbB820) — its original terms were USDT supplied against XAUM collateral over 30 days at a 6% fixed borrow rate and 10% reserve factor; this is not a current 5.4% supplier offer.
* Asseto vault, position token ID `2` (**Matured** at the checkpoint): [`0x41179fc6ff878b7795B900888E0B61fd8029bceA`](https://bscscan.com/address/0x41179fc6ff878b7795B900888E0B61fd8029bceA)
* Solv (Ceffu custody) vault, position token ID `3` (**Matured** at the checkpoint): [`0x086fd7972510dF9d9cFdc4efB8677fc72d290103`](https://bscscan.com/address/0x086fd7972510dF9d9cFdc4efB8677fc72d290103)
* Hash Global vault, position token ID `4` (**Matured** at the checkpoint): [`0xfE419E150d63ff288b9802533f6Fe2f886DB6FED`](https://bscscan.com/address/0xfE419E150d63ff288b9802533f6Fe2f886DB6FED) — created by [VIP-667](https://app.venus.io/#/governance/proposal/667?chainId=56); U supplied against hBNB collateral, up to 150,000 U over a 30-day term at a 2.7% fixed borrow rate and 10% reserve factor.
* Octagon vault, position token ID `5` (**Matured** at the checkpoint): [`0x19209BfF412472c203892Edf0C9F0320498d9bD7`](https://bscscan.com/address/0x19209BfF412472c203892Edf0C9F0320498d9bD7) — created by [VIP-674](https://app.venus.io/#/governance/proposal/674?chainId=56); U supplied against SolvBTC collateral, up to 2,000,000 U over a 30-day term at a 4% fixed borrow rate and 10% reserve factor.
* LTP vault, position token ID `6` (**Closed** at the checkpoint): [`0x90D44EcC98343ab3EFE3cBf8a5f0B94A138610FA`](https://bscscan.com/address/0x90D44EcC98343ab3EFE3cBf8a5f0B94A138610FA) — created by [VIP-682](https://app.venus.io/#/governance/proposal/682?chainId=56); USDT supplied against ctBTC collateral, up to 1,000,000 USDT over a 90-day term at a 5.2% fixed borrow rate and 10% reserve factor. The Venus Critical Guardian multisig cancelled and closed it on December 7, 2026 ([transaction](https://bscscan.com/tx/0xe945bdbae89104fe4bb2cb33f58e50ad83149aadf7c0f51000fe642761c3aae3)). Later that day, the Guardian 2 multisig [`0x1C2CAc6ec528c20800B2fe734820D87b581eAA6B`](https://bscscan.com/address/0x1C2CAc6ec528c20800B2fe734820D87b581eAA6B) removed it from `FRVSource_USDT` with `forceRemoveResource` ([transaction](https://bscscan.com/tx/0xce27bf942361829aa1a1a19eccbaa872b5e27a581ec7da9e478c30a48e2a7124)), so it is no longer a Liquidity Hub resource.
* Noon Capital vault, position token ID `7` (**Closed** at the checkpoint): [`0x6859D261da1eF6D7dBdB1AE612B358b881346B12`](https://bscscan.com/address/0x6859D261da1eF6D7dBdB1AE612B358b881346B12) — created by [VIP-683](https://app.venus.io/#/governance/proposal/683?chainId=56); U supplied against sUSN collateral, up to 1,000,000 U over a 30-day term at a 6% fixed borrow rate and 10% reserve factor. [VIP-684](https://app.venus.io/#/governance/proposal/684?chainId=56) cancelled and closed it and removed it from `FRVSource_U`.
* Noon Capital vault, position token ID `8` (**Closed** at the checkpoint): [`0x7967aA085051cFd1412E14a8Be8466bb31ee4d68`](https://bscscan.com/address/0x7967aA085051cFd1412E14a8Be8466bb31ee4d68) — created by [VIP-684](https://app.venus.io/#/governance/proposal/684?chainId=56) to replace vault `7`, and added to `FRVSource_U`; U supplied against sUSN collateral, up to 1,000,000 U over a 30-day term at a 6% fixed borrow rate and 10% reserve factor. Its terms match vault `7` except the margin rate (`marginRate` in `institutionalConfig()`): 0.01% of the ideal collateral amount, against 100% for vault `7`. The Venus Critical Guardian multisig cancelled and closed it on December 7, 2026, in the same [transaction](https://bscscan.com/tx/0xe945bdbae89104fe4bb2cb33f58e50ad83149aadf7c0f51000fe642761c3aae3) as vault `6`. Guardian 2 then removed it from `FRVSource_U` in the same [transaction](https://bscscan.com/tx/0xce27bf942361829aa1a1a19eccbaa872b5e27a581ec7da9e478c30a48e2a7124) that removed vault `6`, so it is no longer a Liquidity Hub resource.
* Noon Capital vault, position token ID `9` (**Lock** at the checkpoint): [`0x920E4A51643F2ff4679025ec0f759858d82a9a30`](https://bscscan.com/address/0x920E4A51643F2ff4679025ec0f759858d82a9a30) — created by [VIP-686](https://app.venus.io/#/governance/proposal/686?chainId=56) and added to `FRVSource_U`; U supplied against sUSN collateral, up to 150,000 U over a 30-day term at a 6% fixed borrow rate and 10% reserve factor, with a 0.01% margin rate.

#### Collateral tokens

The `collateralAsset` each vault's `institutionalConfig()` returns:

* XAUM (Matrixdock vault): [`0x23AE4fd8E7844cdBc97775496eBd0E8248656028`](https://bscscan.com/address/0x23AE4fd8E7844cdBc97775496eBd0E8248656028)
* CASH+ (Asseto vault): [`0x1775504c5873e179Ea2f8ABFcE3861EC74D159bc`](https://bscscan.com/address/0x1775504c5873e179Ea2f8ABFcE3861EC74D159bc)
* vceBTC (Solv (Ceffu custody) vault): [`0xAB7D138c6e6fF1bfD3ac871d0dB08f9442Ce927F`](https://bscscan.com/address/0xAB7D138c6e6fF1bfD3ac871d0dB08f9442Ce927F)
* hBNB (Hash Global vault): [`0xa1EceF1e53410202E9Eea1f8Fe4E7B1C0081f770`](https://bscscan.com/address/0xa1EceF1e53410202E9Eea1f8Fe4E7B1C0081f770)
* SolvBTC (Octagon vault): [`0x4aae823a6a0b376De6A78e74eCC5b079d38cBCf7`](https://bscscan.com/address/0x4aae823a6a0b376De6A78e74eCC5b079d38cBCf7)
* ctBTC (LTP vault): [`0x578B847Fc479Ac4AAfA2F505BEf4f74Bf2e16228`](https://bscscan.com/address/0x578B847Fc479Ac4AAfA2F505BEf4f74Bf2e16228)
* sUSN (Noon Capital vaults `7`, `8` and `9`): [`0xdA67B4284609d2d48e5d10cfAc411572727dc1eD`](https://bscscan.com/address/0xdA67B4284609d2d48e5d10cfAc411572727dc1eD)

#### Liquidation whitelist

Liquidation entry points on each vault are reachable only through the `LiquidationAdapter`, which keeps two independent, governance-managed mappings: one for health-based liquidators and one for overdue settlers (set via `setLiquidatorWhitelist` and `setSettlerWhitelist`). At the checkpoint, these addresses returned `true` in both mappings: the Venus Critical Guardian multisig [`0x7B1AE5Ea599bC56734624b95589e7E8E64C351c9`](https://bscscan.com/address/0x7B1AE5Ea599bC56734624b95589e7E8E64C351c9), the Asseto liquidator [`0xfb4c772fe9D1FB57cf70c1aF3AD768B8e62cb8cd`](https://bscscan.com/address/0xfb4c772fe9D1FB57cf70c1aF3AD768B8e62cb8cd) ([VIP-655](https://app.venus.io/#/governance/proposal/655?chainId=56)), and the liquidator bot [`0x95780F943b6361FB11eEd893cf1237Dd9B3F54AF`](https://bscscan.com/address/0x95780F943b6361FB11eEd893cf1237Dd9B3F54AF) and the Venus Operational Fund multisig [`0xdc6E047f665c3Db94292Bb7fB412B25370db2029`](https://bscscan.com/address/0xdc6E047f665c3Db94292Bb7fB412B25370db2029) ([VIP-683](https://app.venus.io/#/governance/proposal/683?chainId=56)). The mappings are not enumerable, so this does not prove these are the only authorized addresses; reconstruct the update events and re-read the selected caller. The permissionless `repayBadDebt` path on each vault is independent of these mappings.

## BNB Chain Testnet (Test-only)

### Fixed Term Vaults Contracts

* InstitutionalVaultController (proxy): [`0xf77dED2A00F94e33C392126238360D4642c16Ba2`](https://testnet.bscscan.com/address/0xf77dED2A00F94e33C392126238360D4642c16Ba2)
* InstitutionPositionToken: [`0x71dA473257a96e975558C8edD8491AD0880EFCe5`](https://testnet.bscscan.com/address/0x71dA473257a96e975558C8edD8491AD0880EFCe5)
* LiquidationAdapter (proxy): [`0x4b302b56315Ca16A0A4565108e62404496916491`](https://testnet.bscscan.com/address/0x4b302b56315Ca16A0A4565108e62404496916491)
