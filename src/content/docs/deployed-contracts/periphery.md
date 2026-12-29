---
title: "Periphery"
---

The stable source/deployment baseline for these address families is [`venus-periphery` v1.2.0](https://github.com/VenusProtocol/venus-periphery/tree/v1.2.0). This registry does not certify the current proxy implementation, clone instance, owner, signer, router/DEX configuration, pause level, EBrake control, or oracle consumer. Verify those values on-chain before a trade or emergency action.

:::caution
BNB Trade contracts are money-moving. `PositionAccount` below is the implementation template used by cloned user accounts, not a shared account to fund. The BNB testnet section is **Test-only**.
:::

## BNB Chain Mainnet

- RelativePositionManager: [`0x1525D804DFff218DcC8B9359940F423209356C42`](https://bscscan.com/address/0x1525D804DFff218DcC8B9359940F423209356C42)
- PositionAccount implementation template: [`0xa75C5b438226bc73BDCc83408E7Aa41771b33E2C`](https://bscscan.com/address/0xa75C5b438226bc73BDCc83408E7Aa41771b33E2C)
- SwapHelper: [`0xD79be25aEe798Aa34A9Ba1230003d7499be29A24`](https://bscscan.com/address/0xD79be25aEe798Aa34A9Ba1230003d7499be29A24)
- LeverageStrategiesManager: [`0x03F079E809185a669Ca188676D0ADb09cbAd6dC1`](https://bscscan.com/address/0x03F079E809185a669Ca188676D0ADb09cbAd6dC1)
- SwapRouter: [`0xde7E4f67Af577F29e5F3B995f9e67FD425F73621`](https://bscscan.com/address/0xde7E4f67Af577F29e5F3B995f9e67FD425F73621)
- DeviationSentinel: [`0x6599C15cc8407046CD91E5c0F8B7f765fF914870`](https://bscscan.com/address/0x6599C15cc8407046CD91E5c0F8B7f765fF914870)
- SentinelOracle: [`0x58eae0Cf4215590E19860b66b146C5d539cb6f14`](https://bscscan.com/address/0x58eae0Cf4215590E19860b66b146C5d539cb6f14)
- UniswapOracle: [`0x8FD05458faf220B2324c4BFbb29DBC4B3CF6f23f`](https://bscscan.com/address/0x8FD05458faf220B2324c4BFbb29DBC4B3CF6f23f)
- PancakeSwapOracle: [`0x44B72078240A3509979faF450085Fa818401D32E`](https://bscscan.com/address/0x44B72078240A3509979faF450085Fa818401D32E)
- EBrake: [`0x35eBaBB99c7Fb7ba0C90bCc26e5d55Cdf89C23Ec`](https://bscscan.com/address/0x35eBaBB99c7Fb7ba0C90bCc26e5d55Cdf89C23Ec)
- BStockPauseSentinel (proxy): [`0x0beAb536E620D094E1DddFe7f01D310F38390082`](https://bscscan.com/address/0x0beAb536E620D094E1DddFe7f01D310F38390082) (configured by [VIP-680](https://app.venus.io/#/governance/proposal/680?chainId=56))
- CollateralGateway: [`0xd0F7B94BF06675D13e8bA9a2546835a1c32a80b8`](https://bscscan.com/address/0xd0F7B94BF06675D13e8bA9a2546835a1c32a80b8) (no proxy; source in venus-periphery [v1.3.0](https://github.com/VenusProtocol/venus-periphery/tree/v1.3.0/contracts/CollateralGateway) and on `main`)
- SmartDCA (proxy): [`0x70693408E501ad31D5F6015039404434e293C240`](https://bscscan.com/address/0x70693408E501ad31D5F6015039404434e293C240) (source venus-periphery [v1.6.1](https://github.com/VenusProtocol/venus-periphery/tree/v1.6.1/contracts/SmartDCA); configured by [VIP-687](https://app.venus.io/#/governance/proposal/687?chainId=56))
- SmartDCAAdminLib: [`0x45cdE60617c2bD6950BfF9C5ABbb3ba3D54fF766`](https://bscscan.com/address/0x45cdE60617c2bD6950BfF9C5ABbb3ba3D54fF766) (library linked by SmartDCA, no proxy)
- SmartDCALens: [`0xd713F0148936c7Aeb63F382126e564B8189C2cE5`](https://bscscan.com/address/0xd713F0148936c7Aeb63F382126e564B8189C2cE5) (no proxy)
- PendlePTVaultAdapter (proxy): [`0x60Db419d8ea13C5827072Cf693D13cA1Ec6E0B4a`](https://bscscan.com/address/0x60Db419d8ea13C5827072Cf693D13cA1Ec6E0B4a)

## BNB Chain Testnet (Test-only)

- RelativePositionManager: [`0x25dbA64B28F93cC40e9cAf9691266043fe1000a2`](https://testnet.bscscan.com/address/0x25dbA64B28F93cC40e9cAf9691266043fe1000a2)
- PositionAccount implementation template: [`0xC9A5f1598e434E3E52CE25D7ff290E4CF167ee52`](https://testnet.bscscan.com/address/0xC9A5f1598e434E3E52CE25D7ff290E4CF167ee52)
- SwapHelper: [`0xf7Cfd0eDfAC7AA473813559b372297332EdEbB8B`](https://testnet.bscscan.com/address/0xf7Cfd0eDfAC7AA473813559b372297332EdEbB8B)
- LeverageStrategiesManager: [`0x5187226337C95c4BE683D37Ffc66D41f5b6cE38f`](https://testnet.bscscan.com/address/0x5187226337C95c4BE683D37Ffc66D41f5b6cE38f)
- SwapRouter: [`0xd3F226acA3210990DBA3f410b74E36b08F31FCf2`](https://testnet.bscscan.com/address/0xd3F226acA3210990DBA3f410b74E36b08F31FCf2)
- DeviationSentinel: [`0x9245d72712548707809D66848e63B8E2B169F3c1`](https://testnet.bscscan.com/address/0x9245d72712548707809D66848e63B8E2B169F3c1)
- SentinelOracle: [`0xa4f2B03919BAAdCA80C31406412C7Ee059A579D3`](https://testnet.bscscan.com/address/0xa4f2B03919BAAdCA80C31406412C7Ee059A579D3)
- EBrake: [`0x957c09e3Ac3d9e689244DC74307c94111FBa8B42`](https://testnet.bscscan.com/address/0x957c09e3Ac3d9e689244DC74307c94111FBa8B42)
- CollateralGateway: [`0x1B6D1ff76beb57CF7C9B2e05BE16cb9529DCa2F9`](https://testnet.bscscan.com/address/0x1B6D1ff76beb57CF7C9B2e05BE16cb9529DCa2F9) (no proxy)
- SmartDCA (proxy): [`0x55C571844021044F1E57d0D019e1d0A9541dc1e0`](https://testnet.bscscan.com/address/0x55C571844021044F1E57d0D019e1d0A9541dc1e0)
- SmartDCAAdminLib: [`0x8af6E9510A148FA24946617218EA12B58e92EF16`](https://testnet.bscscan.com/address/0x8af6E9510A148FA24946617218EA12B58e92EF16) (library linked by SmartDCA, no proxy)
- SmartDCALens: [`0xd6EdED2BA1D6825F61C82c411C59a6C3b9DCF2E3`](https://testnet.bscscan.com/address/0xd6EdED2BA1D6825F61C82c411C59a6C3b9DCF2E3) (no proxy)

## Ethereum

- DeviationSentinel: [`0x7D0EFA41eBF1aF242A37174E1E047bD6ea1b1B9c`](https://etherscan.io/address/0x7D0EFA41eBF1aF242A37174E1E047bD6ea1b1B9c)
- SentinelOracle: [`0x444C53E194B40c272fAd683210e2cB1c16Ab132e`](https://etherscan.io/address/0x444C53E194B40c272fAd683210e2cB1c16Ab132e)
- UniswapOracle: [`0x873993F8f5f5Ddbae0952e939ab3005Af363Af00`](https://etherscan.io/address/0x873993F8f5f5Ddbae0952e939ab3005Af363Af00)
- PancakeSwapOracle: [`0xCCB08e5107b406E67Ad8356023dd489CEbc79B40`](https://etherscan.io/address/0xCCB08e5107b406E67Ad8356023dd489CEbc79B40)
- CurveOracle: [`0x9F508F3146cb03276282f9237c6eE64f76E3261D`](https://etherscan.io/address/0x9F508F3146cb03276282f9237c6eE64f76E3261D)
- EBrake: [`0xCD09042c5DFFed762998Df9a058ec5944e39949B`](https://etherscan.io/address/0xCD09042c5DFFed762998Df9a058ec5944e39949B)

## Arbitrum One

- DeviationSentinel: [`0xb4CC54B33d34fD809E8fBD83A066158591ED7Fba`](https://arbiscan.io/address/0xb4CC54B33d34fD809E8fBD83A066158591ED7Fba)
- SentinelOracle: [`0x3563CAbc541a0432C66A64942ffB4070a9726226`](https://arbiscan.io/address/0x3563CAbc541a0432C66A64942ffB4070a9726226)
- UniswapOracle: [`0xB6CFbfe6834EF519f002DBc1a8B81Ea437Ca647D`](https://arbiscan.io/address/0xB6CFbfe6834EF519f002DBc1a8B81Ea437Ca647D)
- PancakeSwapOracle: [`0x3Fd56a3Ad5aC85D1502988323386C68B2ed9366B`](https://arbiscan.io/address/0x3Fd56a3Ad5aC85D1502988323386C68B2ed9366B)
- EBrake: [`0xFc4CE7Ca9BB5119705Cfb84d6e4476e8a4032b26`](https://arbiscan.io/address/0xFc4CE7Ca9BB5119705Cfb84d6e4476e8a4032b26)

## Base Mainnet

- DeviationSentinel: [`0x12D09d5b13A673269cdB624D17A42f45a5233076`](https://basescan.org/address/0x12D09d5b13A673269cdB624D17A42f45a5233076)
- SentinelOracle: [`0xCdD6D79Fd313C21967CED04C1b8bE70BDc27574D`](https://basescan.org/address/0xCdD6D79Fd313C21967CED04C1b8bE70BDc27574D)
- UniswapOracle: [`0xc3b5169a7d5f6341403c74187Db3C4Fe6d447762`](https://basescan.org/address/0xc3b5169a7d5f6341403c74187Db3C4Fe6d447762)
- PancakeSwapOracle: [`0x0512FD9052b601436478c086D36e62E3F0EB29C1`](https://basescan.org/address/0x0512FD9052b601436478c086D36e62E3F0EB29C1)
- AerodromeSlipstreamOracle: [`0x5DE0B322A74088fD64CDD01042BE2fBc47FE82EC`](https://basescan.org/address/0x5DE0B322A74088fD64CDD01042BE2fBc47FE82EC)
- EBrake: [`0x062C68Af7B9Fb059DCB7FA4B6b92E633350fb7c2`](https://basescan.org/address/0x062C68Af7B9Fb059DCB7FA4B6b92E633350fb7c2)
