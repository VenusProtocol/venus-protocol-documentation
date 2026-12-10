---
title: "Markets"
---

This page is an address registry, not a guarantee that every listed market currently accepts supply, borrow, redeem, repay, liquidation, or collateral use. Market listing, pause flags, caps, collateral factors, oracle state, and beacon/proxy implementations can change through governance. Verify live state at the address before interacting; testnet rows are never evidence of mainnet support.

Stable implementation baselines are available in [`venus-protocol` v10.4.0](https://github.com/VenusProtocol/venus-protocol/tree/v10.4.0) for the BNB Core family and [`isolated-pools` v4.4.0](https://github.com/VenusProtocol/isolated-pools/tree/v4.4.0) for the beacon-based Core and historical Isolated Pools families. The on-chain proxy or beacon implementation remains authoritative.

:::caution
**Lifecycle legend:** Core Pool sections contain current production address families, but individual markets can still be staged, paused, non-collateral, or unlisted. Every non-Core mainnet pool on BNB Chain, Ethereum, and Arbitrum is marked **Legacy / exit-only** because the Isolated Pools product on those networks has been retired from the app. Those addresses are retained for direct repayment, redemption, reward claims, and recovery; see [Withdrawing from deprecated isolated pools](/guides/isolated-pools-deprecation). Every testnet section is **Test-only**.
:::

## BNB Chain Mainnet

* PoolRegistry: [`0x9F7b01A536aFA00EF10310A162877fd792cD0666`](https://bscscan.com/address/0x9F7b01A536aFA00EF10310A162877fd792cD0666)
* PoolLens: [`0x9459a33c0a4EAd7794497Da85867859CdB06aCc5`](https://bscscan.com/address/0x9459a33c0a4EAd7794497Da85867859CdB06aCc5)
* DefaultProxyAdmin: [`0x6beb6D2695B67FEb73ad4f172E8E2975497187e4`](https://bscscan.com/address/0x6beb6D2695B67FEb73ad4f172E8E2975497187e4)
* Comptroller Beacon: [`0x38B4Efab9ea1bAcD19dC81f19c4D1C2F9DeAe1B2`](https://bscscan.com/address/0x38B4Efab9ea1bAcD19dC81f19c4D1C2F9DeAe1B2)
* VToken Beacon: [`0x2b8A1C539ABaC89CbF7E2Bc6987A0A38A5e660D4`](https://bscscan.com/address/0x2b8A1C539ABaC89CbF7E2Bc6987A0A38A5e660D4)

### Core Pool

:::caution
**Matured PT market checkpoint — BNB block `118372455` (August 27, 2026):** `vPT-sUSDE-26JUN2025` is listed with CF/LT zero; supply and borrow are paused while redeem and repay remain unpaused. `vPT-USDe-30OCT2025` is unlisted and supply, redeem, borrow, and repay are all paused. `vPT-clisBNB-25JUN2026` is listed with CF/LT zero; borrow is paused while supply, redeem, and repay remain unpaused. These are recorded-block observations, not permanent guarantees; re-read `markets(vToken)` and `actionPaused(vToken, action)` before interacting.
:::

* Comptroller: [`0xfD36E2c2a6789Db23113685031d7F16329158384`](https://bscscan.com/address/0xfD36E2c2a6789Db23113685031d7F16329158384)
* Comptroller Lens: [`0x989DaAa33b9557EacB2AF9885d7f3cd28eD52749`](https://bscscan.com/address/0x989DaAa33b9557EacB2AF9885d7f3cd28eD52749)
* Venus Lens: [`0xe797804c5d4410777c70EF8769c4eB9C39BEF662`](https://bscscan.com/address/0xe797804c5d4410777c70EF8769c4eB9C39BEF662)
* SwapRouter: [`0xde7E4f67Af577F29e5F3B995f9e67FD425F73621`](https://bscscan.com/address/0xde7E4f67Af577F29e5F3B995f9e67FD425F73621)
* SwapRouterCorePool: [`0x8938E6dA30b59c1E27d5f70a94688A89F7c815a4`](https://bscscan.com/address/0x8938E6dA30b59c1E27d5f70a94688A89F7c815a4)
* NativeTokenGateway: [`0x5143eb18aA057Cd8BC9734cCfD2651823e71585f`](https://bscscan.com/address/0x5143eb18aA057Cd8BC9734cCfD2651823e71585f)
* Underlying tokens:
  * AAVE: [`0xfb6115445Bff7b52FeB98650C87f44907E58f802`](https://bscscan.com/address/0xfb6115445Bff7b52FeB98650C87f44907E58f802)
  * ADA: [`0x3EE2200Efb3400fAbB9AacF31297cBdD1d435D47`](https://bscscan.com/address/0x3EE2200Efb3400fAbB9AacF31297cBdD1d435D47)
  * asBNB: [`0x77734e70b6E88b4d82fE632a168EDf6e700912b6`](https://bscscan.com/address/0x77734e70b6E88b4d82fE632a168EDf6e700912b6)
  * BCH: [`0x8fF795a6F4D97E7887C79beA79aba5cc76444aDf`](https://bscscan.com/address/0x8fF795a6F4D97E7887C79beA79aba5cc76444aDf)
  * BETH: [`0x250632378E573c6Be1AC2f97Fcdf00515d0Aa91B`](https://bscscan.com/address/0x250632378E573c6Be1AC2f97Fcdf00515d0Aa91B)
  * BTCB: [`0x7130d2A12B9BCbFAe4f2634d864A1Ee1Ce3Ead9c`](https://bscscan.com/address/0x7130d2A12B9BCbFAe4f2634d864A1Ee1Ce3Ead9c)
  * BUSD: [`0xe9e7CEA3DedcA5984780Bafc599bD69ADd087D56`](https://bscscan.com/address/0xe9e7CEA3DedcA5984780Bafc599bD69ADd087D56)
  * CAKE: [`0x0E09FaBB73Bd3Ade0a17ECC321fD13a19e81cE82`](https://bscscan.com/address/0x0E09FaBB73Bd3Ade0a17ECC321fD13a19e81cE82)
  * DAI: [`0x1AF3F329e8BE154074D8769D1FFa4eE058B1DBc3`](https://bscscan.com/address/0x1AF3F329e8BE154074D8769D1FFa4eE058B1DBc3)
  * DOGE: [`0xbA2aE424d960c26247Dd6c32edC70B295c744C43`](https://bscscan.com/address/0xbA2aE424d960c26247Dd6c32edC70B295c744C43)
  * DOT: [`0x7083609fCE4d1d8Dc0C979AAb8c869Ea2C873402`](https://bscscan.com/address/0x7083609fCE4d1d8Dc0C979AAb8c869Ea2C873402)
  * ETH: [`0x2170Ed0880ac9A755fd29B2688956BD959F933F8`](https://bscscan.com/address/0x2170Ed0880ac9A755fd29B2688956BD959F933F8)
  * FDUSD: [`0xc5f0f7b66764F6ec8C8Dff7BA683102295E16409`](https://bscscan.com/address/0xc5f0f7b66764F6ec8C8Dff7BA683102295E16409)
  * FIL: [`0x0D8Ce2A99Bb6e3B7Db580eD848240e4a0F9aE153`](https://bscscan.com/address/0x0D8Ce2A99Bb6e3B7Db580eD848240e4a0F9aE153)
  * LINK: [`0xF8A0BF9cF54Bb92F17374d9e9A321E6a111a51bD`](https://bscscan.com/address/0xF8A0BF9cF54Bb92F17374d9e9A321E6a111a51bD)
  * lisUSD: [`0x0782b6d8c4551B9760e74c0545a9bCD90bdc41E5`](https://bscscan.com/address/0x0782b6d8c4551B9760e74c0545a9bCD90bdc41E5)
  * LTC: [`0x4338665CBB7B2485A8855A139b75D5e34AB0DB94`](https://bscscan.com/address/0x4338665CBB7B2485A8855A139b75D5e34AB0DB94)
  * MATIC: [`0xCC42724C6683B7E57334c4E856f4c9965ED682bD`](https://bscscan.com/address/0xCC42724C6683B7E57334c4E856f4c9965ED682bD)
  * NVDAB: [`0x02Fca66C1D1aFB4E2A7884261eB00F63598a7436`](https://bscscan.com/address/0x02Fca66C1D1aFB4E2A7884261eB00F63598a7436)
  * PT-sUSDE-26JUN2025: [`0xDD809435ba6c9d6903730f923038801781cA66ce`](https://bscscan.com/address/0xDD809435ba6c9d6903730f923038801781cA66ce)
  * PT-USDe-30OCT2025: [`0x607c834cfb7fcbbb341cbe23f77a6e83bcf3f55c`](https://bscscan.com/address/0x607c834cfb7fcbbb341cbe23f77a6e83bcf3f55c)
  * PT-clisBNB-25JUN2026: [`0xe052823b4aefc6e230FAf46231A57d0905E30AE0`](https://bscscan.com/address/0xe052823b4aefc6e230FAf46231A57d0905E30AE0)
  * slisBNB: [`0xB0b84D294e0C75A6abe60171b70edEb2EFd14A1B`](https://bscscan.com/address/0xB0b84D294e0C75A6abe60171b70edEb2EFd14A1B)
  * SOL: [`0x570A5D26f7765Ecb712C0924E4De545B89fD43dF`](https://bscscan.com/address/0x570A5D26f7765Ecb712C0924E4De545B89fD43dF)
  * SolvBTC: [`0x4aae823a6a0b376De6A78e74eCC5b079d38cBCf7`](https://bscscan.com/address/0x4aae823a6a0b376De6A78e74eCC5b079d38cBCf7)
  * sUSDe: [`0x211Cc4DD073734dA055fbF44a2b4667d5E5fE5d2`](https://bscscan.com/address/0x211Cc4DD073734dA055fbF44a2b4667d5E5fE5d2)
  * SXP: [`0x47BEAd2563dCBf3bF2c9407fEa4dC236fAbA485A`](https://bscscan.com/address/0x47BEAd2563dCBf3bF2c9407fEa4dC236fAbA485A)
  * SKHYB: [`0xCA750eF65f295BBECd685Abf54e82CAf297BDB61`](https://bscscan.com/address/0xCA750eF65f295BBECd685Abf54e82CAf297BDB61)
  * SPCXB: [`0xbe9D156892E55e7154BcD3cB0FEA677F9D3103E1`](https://bscscan.com/address/0xbe9D156892E55e7154BcD3cB0FEA677F9D3103E1)
  * THE: [`0xF4C8E32EaDEC4BFe97E0F595AdD0f4450a863a11`](https://bscscan.com/address/0xF4C8E32EaDEC4BFe97E0F595AdD0f4450a863a11)
  * TRX: [`0xCE7de646e7208a4Ef112cb6ed5038FA6cC6b12e3`](https://bscscan.com/address/0xCE7de646e7208a4Ef112cb6ed5038FA6cC6b12e3)
  * TRXOLD: [`0x85EAC5Ac2F758618dFa09bDbe0cf174e7d574D5B`](https://bscscan.com/address/0x85EAC5Ac2F758618dFa09bDbe0cf174e7d574D5B)
  * TUSD: [`0x40af3827F39D0EAcBF4A168f8D4ee67c121D11c9`](https://bscscan.com/address/0x40af3827F39D0EAcBF4A168f8D4ee67c121D11c9)
  * TUSDOLD: [`0x14016E85a25aeb13065688cAFB43044C2ef86784`](https://bscscan.com/address/0x14016E85a25aeb13065688cAFB43044C2ef86784)
  * TWT: [`0x4B0F1812e5Df2A09796481Ff14017e6005508003`](https://bscscan.com/address/0x4B0F1812e5Df2A09796481Ff14017e6005508003)
  * TSLAB: [`0x5b1910eAaD6450E50f816082Aa078C41F10C292f`](https://bscscan.com/address/0x5b1910eAaD6450E50f816082Aa078C41F10C292f)
  * UNI: [`0xBf5140A22578168FD562DCcF235E5D43A02ce9B1`](https://bscscan.com/address/0xBf5140A22578168FD562DCcF235E5D43A02ce9B1)
  * USDC: [`0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d`](https://bscscan.com/address/0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d)
  * USDe: [`0x5d3a1Ff2b6BAb83b63cd9AD0787074081a52ef34`](https://bscscan.com/address/0x5d3a1Ff2b6BAb83b63cd9AD0787074081a52ef34)
  * USDT: [`0x55d398326f99059fF775485246999027B3197955`](https://bscscan.com/address/0x55d398326f99059fF775485246999027B3197955)
  * USD1: [`0x8d0D000Ee44948FC98c9B98A4FA4921476f08B0d`](https://bscscan.com/address/0x8d0D000Ee44948FC98c9B98A4FA4921476f08B0d)
  * U: [`0xcE24439F2D9C6a2289F741120FE202248B666666`](https://bscscan.com/address/0xcE24439F2D9C6a2289F741120FE202248B666666)
  * VAI: [`0x4BD17003473389A42DAF6a0a729f6Fdb328BbBd7`](https://bscscan.com/address/0x4BD17003473389A42DAF6a0a729f6Fdb328BbBd7)
  * vhU: [`0x0e5AA174d4F31b757a237eb1999DE151596788B0`](https://bscscan.com/address/0x0e5AA174d4F31b757a237eb1999DE151596788B0)
  * vhUSDC: [`0x9D2D9592cF8DFbf59107fAab703d08494BE14617`](https://bscscan.com/address/0x9D2D9592cF8DFbf59107fAab703d08494BE14617)
  * vhUSDT: [`0x18AfDACF30F8671021dec4b78297E39d2FE87226`](https://bscscan.com/address/0x18AfDACF30F8671021dec4b78297E39d2FE87226)
  * WBETH: [`0xa2e3356610840701bdf5611a53974510ae27e2e1`](https://bscscan.com/address/0xa2e3356610840701bdf5611a53974510ae27e2e1)
  * WBNB: [`0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c`](https://bscscan.com/address/0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c)
  * XRP: [`0x1D2F0da169ceB9fC7B3144628dB156f3F6c60dBE`](https://bscscan.com/address/0x1D2F0da169ceB9fC7B3144628dB156f3F6c60dBE)
  * xSolvBTC: [`0x1346b618dC92810EC74163e4c27004c921D446a5`](https://bscscan.com/address/0x1346b618dC92810EC74163e4c27004c921D446a5)
  * XVS: [`0xcF6BB5389c92Bdda8a3747Ddb454cB7a64626C63`](https://bscscan.com/address/0xcF6BB5389c92Bdda8a3747Ddb454cB7a64626C63)
  * XAUM: [`0x23AE4fd8E7844cdBc97775496eBd0E8248656028`](https://bscscan.com/address/0x23AE4fd8E7844cdBc97775496eBd0E8248656028)
  * CAN: [`0x20bff4bbEDa07536FF00e073bd8359E5D80D733d`](https://bscscan.com/address/0x20bff4bbEDa07536FF00e073bd8359E5D80D733d)
  * UST: [`0x3d4350cD54aeF9f9b2C29435e0fa809957B3F30a`](https://bscscan.com/address/0x3d4350cD54aeF9f9b2C29435e0fa809957B3F30a)
  * LUNA: [`0x156ab3346823B651294766e23e6Cf87254d68962`](https://bscscan.com/address/0x156ab3346823B651294766e23e6Cf87254d68962)
* Markets:
  * vAAVE: [`0x26DA28954763B92139ED49283625ceCAf52C6f94`](https://bscscan.com/address/0x26DA28954763B92139ED49283625ceCAf52C6f94)
  * vADA: [`0x9A0AF7FDb2065Ce470D72664DE73cAE409dA28Ec`](https://bscscan.com/address/0x9A0AF7FDb2065Ce470D72664DE73cAE409dA28Ec)
  * vasBNB: [`0xCC1dB43a06d97f736C7B045AedD03C6707c09BDF`](https://bscscan.com/address/0xCC1dB43a06d97f736C7B045AedD03C6707c09BDF)
  * vBCH: [`0x5F0388EBc2B94FA8E123F404b79cCF5f40b29176`](https://bscscan.com/address/0x5F0388EBc2B94FA8E123F404b79cCF5f40b29176)
  * vBETH: [`0x972207A639CC1B374B893cc33Fa251b55CEB7c07`](https://bscscan.com/address/0x972207A639CC1B374B893cc33Fa251b55CEB7c07)
  * vBNB: [`0xA07c5b74C9B40447a954e1466938b865b6BBea36`](https://bscscan.com/address/0xA07c5b74C9B40447a954e1466938b865b6BBea36)
  * vBTC: [`0x882C173bC7Ff3b7786CA16dfeD3DFFfb9Ee7847B`](https://bscscan.com/address/0x882C173bC7Ff3b7786CA16DfeD3DFFfb9Ee7847B)
  * vBUSD: [`0x95c78222B3D6e262426483D42CfA53685A67Ab9D`](https://bscscan.com/address/0x95c78222B3D6e262426483D42CfA53685A67Ab9D)
  * vCAKE: [`0x86aC3974e2BD0d60825230fa6F355fF11409df5c`](https://bscscan.com/address/0x86aC3974e2BD0d60825230fa6F355fF11409df5c)
  * vDAI: [`0x334b3eCB4DCa3593BCCC3c7EBD1A1C1d1780FBF1`](https://bscscan.com/address/0x334b3eCB4DCa3593BCCC3c7EBD1A1C1d1780FBF1)
  * vDOGE: [`0xec3422Ef92B2fb59e84c8B02Ba73F1fE84Ed8D71`](https://bscscan.com/address/0xec3422Ef92B2fb59e84c8B02Ba73F1fE84Ed8D71)
  * vDOT: [`0x1610bc33319e9398de5f57B33a5b184c806aD217`](https://bscscan.com/address/0x1610bc33319e9398de5f57B33a5b184c806aD217)
  * vETH: [`0xf508fCD89b8bd15579dc79A6827cB4686A3592c8`](https://bscscan.com/address/0xf508fCD89b8bd15579dc79A6827cB4686A3592c8)
  * vFDUSD: [`0xC4eF4229FEc74Ccfe17B2bdeF7715fAC740BA0ba`](https://bscscan.com/address/0xC4eF4229FEc74Ccfe17B2bdeF7715fAC740BA0ba)
  * vFIL: [`0xf91d58b5aE142DAcC749f58A49FCBac340Cb0343`](https://bscscan.com/address/0xf91d58b5aE142DAcC749f58A49FCBac340Cb0343)
  * vLINK: [`0x650b940a1033B8A1b1873f78730FcFC73ec11f1f`](https://bscscan.com/address/0x650b940a1033B8A1b1873f78730FcFC73ec11f1f)
  * vlisUSD: [`0x689E0daB47Ab16bcae87Ec18491692BF621Dc6Ab`](https://bscscan.com/address/0x689E0daB47Ab16bcae87Ec18491692BF621Dc6Ab)
  * vLTC: [`0x57A5297F2cB2c0AaC9D554660acd6D385Ab50c6B`](https://bscscan.com/address/0x57A5297F2cB2c0AaC9D554660acd6D385Ab50c6B)
  * vMATIC: [`0x5c9476FcD6a4F9a3654139721c949c2233bBbBc8`](https://bscscan.com/address/0x5c9476FcD6a4F9a3654139721c949c2233bBbBc8)
  * vNVDAB: [`0xEb8Ca841cBe1BC4832A10b15c7dAB1081eDaD371`](https://bscscan.com/address/0xEb8Ca841cBe1BC4832A10b15c7dAB1081eDaD371)
  * vPT-sUSDE-26JUN2025 (listed; supply/borrow paused at the checkpoint): [`0x9e4E5fed5Ac5B9F732d0D850A615206330Bf1866`](https://bscscan.com/address/0x9e4E5fed5Ac5B9F732d0D850A615206330Bf1866)
  * vPT-USDe-30OCT2025 (unlisted; supply/redeem/borrow/repay paused at the checkpoint): [`0x6D0cDb3355c93A0cD20071aBbb3622731a95c73E`](https://bscscan.com/address/0x6D0cDb3355c93A0cD20071aBbb3622731a95c73E)
  * vPT-clisBNB-25JUN2026 (listed with zero CF/LT; borrow paused at the checkpoint): [`0x6d3BD68E90B42615cb5abF4B8DE92b154ADc435e`](https://bscscan.com/address/0x6d3BD68E90B42615cb5abF4B8DE92b154ADc435e)
  * vslisBNB: [`0x89c910Eb8c90df818b4649b508Ba22130Dc73Adc`](https://bscscan.com/address/0x89c910Eb8c90df818b4649b508Ba22130Dc73Adc)
  * vSOL: [`0xBf515bA4D1b52FFdCeaBF20d31D705Ce789F2cEC`](https://bscscan.com/address/0xBf515bA4D1b52FFdCeaBF20d31D705Ce789F2cEC)
  * vSolvBTC: [`0xf841cb62c19fCd4fF5CD0AaB5939f3140BaaC3Ea`](https://bscscan.com/address/0xf841cb62c19fCd4fF5CD0AaB5939f3140BaaC3Ea)
  * vsUSDe: [`0x699658323d58eE25c69F1a29d476946ab011bD18`](https://bscscan.com/address/0x699658323d58eE25c69F1a29d476946ab011bD18)
  * vSXP: [`0x2fF3d0F6990a40261c66E1ff2017aCBc282EB6d0`](https://bscscan.com/address/0x2fF3d0F6990a40261c66E1ff2017aCBc282EB6d0)
  * vSKHYB: [`0x3E281461efb3D53EC20DB207674373Ed8Ef3BbA9`](https://bscscan.com/address/0x3E281461efb3D53EC20DB207674373Ed8Ef3BbA9)
  * vSPCXB: [`0xC36dFaCc7a125859C106F29b9F2d874CCF29A55A`](https://bscscan.com/address/0xC36dFaCc7a125859C106F29b9F2d874CCF29A55A)
  * vTHE: [`0x86e06EAfa6A1eA631Eab51DE500E3D474933739f`](https://bscscan.com/address/0x86e06EAfa6A1eA631Eab51DE500E3D474933739f)
  * vTRX: [`0xC5D3466aA484B040eE977073fcF337f2c00071c1`](https://bscscan.com/address/0xC5D3466aA484B040eE977073fcF337f2c00071c1)
  * vTRXOLD: [`0x61eDcFe8Dd6bA3c891CB9bEc2dc7657B3B422E93`](https://bscscan.com/address/0x61eDcFe8Dd6bA3c891CB9bEc2dc7657B3B422E93)
  * vTUSD: [`0xBf762cd5991cA1DCdDaC9ae5C638F5B5Dc3Bee6E`](https://bscscan.com/address/0xBf762cd5991cA1DCdDaC9ae5C638F5B5Dc3Bee6E)
  * vTUSDOLD: [`0x08CEB3F4a7ed3500cA0982bcd0FC7816688084c3`](https://bscscan.com/address/0x08CEB3F4a7ed3500cA0982bcd0FC7816688084c3)
  * vTWT: [`0x4d41a36D04D97785bcEA57b057C412b278e6Edcc`](https://bscscan.com/address/0x4d41a36D04D97785bcEA57b057C412b278e6Edcc)
  * vTSLAB: [`0x97421799419Eb782628e73e7220d8E0A207469a3`](https://bscscan.com/address/0x97421799419Eb782628e73e7220d8E0A207469a3)
  * vUNI: [`0x27FF564707786720C71A2e5c1490A63266683612`](https://bscscan.com/address/0x27FF564707786720C71A2e5c1490A63266683612)
  * vUSDC: [`0xecA88125a5ADbe82614ffC12D0DB554E2e2867C8`](https://bscscan.com/address/0xecA88125a5ADbe82614ffC12D0DB554E2e2867C8)
  * vUSDe: [`0x74ca6930108F775CC667894EEa33843e691680d7`](https://bscscan.com/address/0x74ca6930108F775CC667894EEa33843e691680d7)
  * vUSDT: [`0xfD5840Cd36d94D7229439859C0112a4185BC0255`](https://bscscan.com/address/0xfD5840Cd36d94D7229439859C0112a4185BC0255)
  * vUSD1: [`0x0C1DA220D301155b87318B90692Da8dc43B67340`](https://bscscan.com/address/0x0C1DA220D301155b87318B90692Da8dc43B67340)
  * vU: [`0x3d5E269787d562b74aCC55F18Bd26C5D09Fa245E`](https://bscscan.com/address/0x3d5E269787d562b74aCC55F18Bd26C5D09Fa245E)
  * vvhU: [`0x80a5694441810d2b871BEeD644b6d16D113ce06E`](https://bscscan.com/address/0x80a5694441810d2b871BEeD644b6d16D113ce06E)
  * vvhUSDC: [`0xb1AB0399766997C5d66a30b2f2055277B7FA5D6C`](https://bscscan.com/address/0xb1AB0399766997C5d66a30b2f2055277B7FA5D6C)
  * vvhUSDT: [`0xc0768948e668B7BacFf8b4BD1BaBe0eD2b512d3c`](https://bscscan.com/address/0xc0768948e668B7BacFf8b4BD1BaBe0eD2b512d3c)
  * vWBETH: [`0x6CFdEc747f37DAf3b87a35a1D9c8AD3063A1A8A0`](https://bscscan.com/address/0x6CFdEc747f37DAf3b87a35a1D9c8AD3063A1A8A0)
  * vWBNB: [`0x6bCa74586218dB34cdB402295796b79663d816e9`](https://bscscan.com/address/0x6bCa74586218dB34cdB402295796b79663d816e9)
  * vXRP: [`0xB248a295732e0225acd3337607cc01068e3b9c10`](https://bscscan.com/address/0xB248a295732e0225acd3337607cc01068e3b9c10)
  * vxSolvBTC: [`0xd804dE60aFD05EE6B89aab5D152258fD461B07D5`](https://bscscan.com/address/0xd804dE60aFD05EE6B89aab5D152258fD461B07D5)
  * vXVS: [`0x151B1e2635A717bcDc836ECd6FbB62B674FE3E1D`](https://bscscan.com/address/0x151B1e2635A717bcDc836ECd6FbB62B674FE3E1D)
  * vXAUM: [`0x92e6Ea74a1A3047DabF4186405a21c7D63a0612A`](https://bscscan.com/address/0x92e6Ea74a1A3047DabF4186405a21c7D63a0612A)
  * vCAN: [`0xeBD0070237a0713E8D94fEf1B728d3d993d290ef`](https://bscscan.com/address/0xeBD0070237a0713E8D94fEf1B728d3d993d290ef)
  * vUST: [`0x78366446547D062f45b4C0f320cDaa6d710D87bb`](https://bscscan.com/address/0x78366446547D062f45b4C0f320cDaa6d710D87bb)
  * vLUNA: [`0xb91A659E88B51474767CD97EF3196A3e7cEDD2c8`](https://bscscan.com/address/0xb91A659E88B51474767CD97EF3196A3e7cEDD2c8)

### BTC Pool (Legacy / exit-only)

* Comptroller: [`0x9DF11376Cf28867E2B0741348044780FbB7cb1d6`](https://bscscan.com/address/0x9DF11376Cf28867E2B0741348044780FbB7cb1d6)
* SwapRouter: [`0x70D06f42a463f0f398eCBc6abfDFbbd726626346`](https://bscscan.com/address/0x70D06f42a463f0f398eCBc6abfDFbbd726626346)
* Underlying tokens:
  * BTCB: [`0x7130d2A12B9BCbFAe4f2634d864A1Ee1Ce3Ead9c`](https://bscscan.com/address/0x7130d2A12B9BCbFAe4f2634d864A1Ee1Ce3Ead9c)
  * PT-SolvBTC.BBN-27MAR2025: [`0x541B5eEAC7D4434C8f87e2d32019d67611179606`](https://bscscan.com/address/0x541B5eEAC7D4434C8f87e2d32019d67611179606)
* Markets:
  * vBTCB\_BTC: [`0x8F2AE20b25c327714248C95dFD3b02815cC82302`](https://bscscan.com/address/0x8F2AE20b25c327714248C95dFD3b02815cC82302)
  * vPT-SolvBTC.BBN-27MAR2025\_BTC: [`0x02243F036897E3bE1cce1E540FA362fd58749149`](https://bscscan.com/address/0x02243F036897E3bE1cce1E540FA362fd58749149)

### DeFi Pool (Legacy / exit-only)

* Comptroller: [`0x3344417c9360b963ca93A4e8305361AEde340Ab9`](https://bscscan.com/address/0x3344417c9360b963ca93A4e8305361AEde340Ab9)
* SwapRouter: [`0x47bEe99BD8Cf5D8d7e815e2D2a3E2985CBCcC04b`](https://bscscan.com/address/0x47bEe99BD8Cf5D8d7e815e2D2a3E2985CBCcC04b)
* Underlying tokens:
  * ALPACA: [`0x8F0528cE5eF7B51152A59745bEfDD91D97091d2F`](https://bscscan.com/address/0x8F0528cE5eF7B51152A59745bEfDD91D97091d2F)
  * ANKR: [`0xf307910A4c7bbc79691fD374889b36d8531B08e3`](https://bscscan.com/address/0xf307910A4c7bbc79691fD374889b36d8531B08e3)
  * ankrBNB: [`0x52F24a5e03aee338Da5fd9Df68D2b6FAe1178827`](https://bscscan.com/address/0x52F24a5e03aee338Da5fd9Df68D2b6FAe1178827)
  * BSW: [`0x965F527D9159dCe6288a2219DB51fc6Eef120dD1`](https://bscscan.com/address/0x965F527D9159dCe6288a2219DB51fc6Eef120dD1)
  * PLANET: [`0xCa6d678e74f553f0E59cccC03ae644a3c2c5EE7d`](https://bscscan.com/address/0xCa6d678e74f553f0E59cccC03ae644a3c2c5EE7d)
  * TWT: [`0x4B0F1812e5Df2A09796481Ff14017e6005508003`](https://bscscan.com/address/0x4B0F1812e5Df2A09796481Ff14017e6005508003)
  * USDD: [`0xd17479997f34dd9156deef8f95a52d81d265be9c`](https://bscscan.com/address/0xd17479997f34dd9156deef8f95a52d81d265be9c)
  * USDT: [`0x55d398326f99059fF775485246999027B3197955`](https://bscscan.com/address/0x55d398326f99059fF775485246999027B3197955)
* Markets:
  * vALPACA\_DeFi: [`0x02c5Fb0F26761093D297165e902e96D08576D344`](https://bscscan.com/address/0x02c5Fb0F26761093D297165e902e96D08576D344)
  * vANKR\_DeFi: [`0x19CE11C8817a1828D1d357DFBF62dCf5b0B2A362`](https://bscscan.com/address/0x19CE11C8817a1828D1d357DFBF62dCf5b0B2A362)
  * vankrBNB\_DeFi: [`0x53728FD51060a85ac41974C6C3Eb1DaE42776723`](https://bscscan.com/address/0x53728FD51060a85ac41974C6C3Eb1DaE42776723)
  * vBSW\_DeFi: [`0x8f657dFD3a1354DEB4545765fE6840cc54AFd379`](https://bscscan.com/address/0x8f657dFD3a1354DEB4545765fE6840cc54AFd379)
  * vPLANET\_DeFi: [`0xFf1112ba7f88a53D4D23ED4e14A117A2aE17C6be`](https://bscscan.com/address/0xFf1112ba7f88a53D4D23ED4e14A117A2aE17C6be)
  * vTWT\_DeFi: [`0x736bf1D21A28b5DC19A1aC8cA71Fc2856C23c03F`](https://bscscan.com/address/0x736bf1D21A28b5DC19A1aC8cA71Fc2856C23c03F)
  * vUSDD\_DeFi: [`0xA615467caE6B9E0bb98BC04B4411d9296fd1dFa0`](https://bscscan.com/address/0xA615467caE6B9E0bb98BC04B4411d9296fd1dFa0)
  * vUSDT\_DeFi: [`0x1D8bBDE12B6b34140604E18e9f9c6e14deC16854`](https://bscscan.com/address/0x1D8bBDE12B6b34140604E18e9f9c6e14deC16854)

### GameFi Pool (Legacy / exit-only)

* Comptroller: [`0x1b43ea8622e76627B81665B1eCeBB4867566B963`](https://bscscan.com/address/0x1b43ea8622e76627B81665B1eCeBB4867566B963)
* SwapRouter: [`0x9B15462a79D0948BdDF679E0E5a9841C44aAFB7A`](https://bscscan.com/address/0x9B15462a79D0948BdDF679E0E5a9841C44aAFB7A)
* Underlying tokens:
  * FLOKI: [`0xfb5B838b6cfEEdC2873aB27866079AC55363D37E`](https://bscscan.com/address/0xfb5B838b6cfEEdC2873aB27866079AC55363D37E)
  * RACA: [`0x12BB890508c125661E03b09EC06E404bc9289040`](https://bscscan.com/address/0x12BB890508c125661E03b09EC06E404bc9289040)
  * USDD: [`0xd17479997f34dd9156deef8f95a52d81d265be9c`](https://bscscan.com/address/0xd17479997f34dd9156deef8f95a52d81d265be9c)
  * USDT: [`0x55d398326f99059fF775485246999027B3197955`](https://bscscan.com/address/0x55d398326f99059fF775485246999027B3197955)
* Markets:
  * vFLOKI\_GameFi: [`0xc353B7a1E13dDba393B5E120D4169Da7185aA2cb`](https://bscscan.com/address/0xc353B7a1E13dDba393B5E120D4169Da7185aA2cb)
  * vRACA\_GameFi: [`0xE5FE5527A5b76C75eedE77FdFA6B80D52444A465`](https://bscscan.com/address/0xE5FE5527A5b76C75eedE77FdFA6B80D52444A465)
  * vUSDD\_GameFi: [`0x9f2FD23bd0A5E08C5f2b9DD6CF9C96Bfb5fA515C`](https://bscscan.com/address/0x9f2FD23bd0A5E08C5f2b9DD6CF9C96Bfb5fA515C)
  * vUSDT\_GameFi: [`0x4978591f17670A846137d9d613e333C38dc68A37`](https://bscscan.com/address/0x4978591f17670A846137d9d613e333C38dc68A37)

### Liquid Staked BNB Pool (Legacy / exit-only)

* Comptroller: [`0xd933909A4a2b7A4638903028f44D1d38ce27c352`](https://bscscan.com/address/0xd933909A4a2b7A4638903028f44D1d38ce27c352)
* SwapRouter: [`0x5f0ce69Aa564468492e860e8083BB001e4eb8d56`](https://bscscan.com/address/0x5f0ce69Aa564468492e860e8083BB001e4eb8d56)
* NativeTokenGateway:[`0x24896601A4bf1b6a27E51Cb3eff750Bd9FE00d08`](https://bscscan.com/address/0x24896601A4bf1b6a27E51Cb3eff750Bd9FE00d08)
* Underlying tokens:
  * ankrBNB: [`0x52F24a5e03aee338Da5fd9Df68D2b6FAe1178827`](https://bscscan.com/address/0x52F24a5e03aee338Da5fd9Df68D2b6FAe1178827)
  * asBNB: [`0x77734e70b6E88b4d82fE632a168EDf6e700912b6`](https://bscscan.com/address/0x77734e70b6E88b4d82fE632a168EDf6e700912b6)
  * BNBx: [`0x1bdd3Cf7F79cfB8EdbB955f20ad99211551BA275`](https://bscscan.com/address/0x1bdd3Cf7F79cfB8EdbB955f20ad99211551BA275)
  * PT-clisBNB-24APR2025: [`0xe8f1c9804770e11ab73395be54686ad656601e9e`](https://bscscan.com/address/0xe8f1c9804770e11ab73395be54686ad656601e9e)
  * slisBNB: [`0xB0b84D294e0C75A6abe60171b70edEb2EFd14A1B`](https://bscscan.com/address/0xB0b84D294e0C75A6abe60171b70edEb2EFd14A1B)
  * stkBNB: [`0xc2E9d07F66A89c44062459A47a0D2Dc038E4fb16`](https://bscscan.com/address/0xc2E9d07F66A89c44062459A47a0D2Dc038E4fb16)
  * WBNB: [`0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c`](https://bscscan.com/address/0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c)
* Markets:
  * vankrBNB\_LiquidStakedBNB: [`0xBfe25459BA784e70E2D7a718Be99a1f3521cA17f`](https://bscscan.com/address/0xBfe25459BA784e70E2D7a718Be99a1f3521cA17f)
  * vasBNB\_LiquidStakedBNB: [`0x4A50a0a1c832190362e1491D5bB464b1bc2Bd288`](https://bscscan.com/address/0x4A50a0a1c832190362e1491D5bB464b1bc2Bd288)
  * vBNBx\_LiquidStakedBNB: [`0x5E21bF67a6af41c74C1773E4b473ca5ce8fd3791`](https://bscscan.com/address/0x5E21bF67a6af41c74C1773E4b473ca5ce8fd3791)
  * vPT-clisBNB-24APR2025\_LiquidStakedBNB: [`0xA537ACf381b12Bbb91C58398b66D1D220f1C77c8`](https://bscscan.com/address/0xA537ACf381b12Bbb91C58398b66D1D220f1C77c8)
  * vslisBNB\_LiquidStakedBNB: [`0xd3CC9d8f3689B83c91b7B59cAB4946B063EB894A`](https://bscscan.com/address/0xd3CC9d8f3689B83c91b7B59cAB4946B063EB894A)
  * vstkBNB\_LiquidStakedBNB: [`0xcc5D9e502574cda17215E70bC0B4546663785227`](https://bscscan.com/address/0xcc5D9e502574cda17215E70bC0B4546663785227)
  * vWBNB\_LiquidStakedBNB: [`0xe10E80B7FD3a29fE46E16C30CC8F4dd938B742e2`](https://bscscan.com/address/0xe10E80B7FD3a29fE46E16C30CC8F4dd938B742e2)

### Liquid Staked ETH Pool (Legacy / exit-only)

* Comptroller: [`0xBE609449Eb4D76AD8545f957bBE04b596E8fC529`](https://bscscan.com/address/0xBE609449Eb4D76AD8545f957bBE04b596E8fC529)
* SwapRouter: [`0xfb4A3c6D25B4f66C103B4CD0C0D58D24D6b51dC1`](https://bscscan.com/address/0xfb4A3c6D25B4f66C103B4CD0C0D58D24D6b51dC1)
* Underlying tokens:
  * ETH: [`0x2170Ed0880ac9A755fd29B2688956BD959F933F8`](https://bscscan.com/address/0x2170Ed0880ac9A755fd29B2688956BD959F933F8)
  * weETH: [`0x04C0599Ae5A44757c0af6F9eC3b93da8976c150A`](https://bscscan.com/address/0x04C0599Ae5A44757c0af6F9eC3b93da8976c150A)
  * wstETH: [`0x26c5e01524d2E6280A48F2c50fF6De7e52E9611C`](https://bscscan.com/address/0x26c5e01524d2E6280A48F2c50fF6De7e52E9611C)
* Markets:
  * vETH\_LiquidStakedETH: [`0xeCCACF760FEA7943C5b0285BD09F601505A29c05`](https://bscscan.com/address/0xeCCACF760FEA7943C5b0285BD09F601505A29c05)
  * vweETH\_LiquidStakedETH: [`0xc5b24f347254bD8cF8988913d1fd0F795274900F`](https://bscscan.com/address/0xc5b24f347254bD8cF8988913d1fd0F795274900F)
  * vwstETH\_LiquidStakedETH: [`0x94180a3948296530024Ef7d60f60B85cfe0422c8`](https://bscscan.com/address/0x94180a3948296530024Ef7d60f60B85cfe0422c8)

### Meme Pool (Legacy / exit-only)

* Comptroller: [`0x33B6fa34cd23e5aeeD1B112d5988B026b8A5567d`](https://bscscan.com/address/0x33B6fa34cd23e5aeeD1B112d5988B026b8A5567d)
* SwapRouter: [`0x9Db0CBD9A73339949f98C5E6a51e036d0dEaFf21`](https://bscscan.com/address/0x9Db0CBD9A73339949f98C5E6a51e036d0dEaFf21)
* Underlying tokens:
  * BabyDoge: [`0xc748673057861a797275CD8A068AbB95A902e8de`](https://bscscan.com/address/0xc748673057861a797275CD8A068AbB95A902e8de)
  * USDT: [`0x55d398326f99059fF775485246999027B3197955`](https://bscscan.com/address/0x55d398326f99059fF775485246999027B3197955)
* Markets:
  * vBabyDoge\_Meme: [`0x52eD99Cd0a56d60451dD4314058854bc0845bbB5`](https://bscscan.com/address/0x52eD99Cd0a56d60451dD4314058854bc0845bbB5)
  * vUSDT\_Meme: [`0x4a9613D06a241B76b81d3777FCe3DDd1F61D4Bd0`](https://bscscan.com/address/0x4a9613D06a241B76b81d3777FCe3DDd1F61D4Bd0)

### Stablecoin Pool (Legacy / exit-only)

* Comptroller: [`0x94c1495cD4c557f1560Cbd68EAB0d197e6291571`](https://bscscan.com/address/0x94c1495cD4c557f1560Cbd68EAB0d197e6291571)
* SwapRouter: [`0xBBd8E2b5d69fcE9Aaa599c50F0f0960AA58B32aA`](https://bscscan.com/address/0xBBd8E2b5d69fcE9Aaa599c50F0f0960AA58B32aA)
* Underlying tokens:
  * EURA: [`0x12f31B73D812C6Bb0d735a218c086d44D5fe5f89`](https://bscscan.com/address/0x12f31B73D812C6Bb0d735a218c086d44D5fe5f89)
  * lisUSD: [`0x0782b6d8c4551B9760e74c0545a9bCD90bdc41E5`](https://bscscan.com/address/0x0782b6d8c4551B9760e74c0545a9bCD90bdc41E5)
  * USDD: [`0xd17479997f34dd9156deef8f95a52d81d265be9c`](https://bscscan.com/address/0xd17479997f34dd9156deef8f95a52d81d265be9c)
  * USDT: [`0x55d398326f99059fF775485246999027B3197955`](https://bscscan.com/address/0x55d398326f99059fF775485246999027B3197955)
* Markets:
  * vEURA\_Stablecoins: [`0x795DE779Be00Ea46eA97a28BDD38d9ED570BCF0F`](https://bscscan.com/address/0x795DE779Be00Ea46eA97a28BDD38d9ED570BCF0F)
  * vlisUSD\_Stablecoins: [`0xCa2D81AA7C09A1a025De797600A7081146dceEd9`](https://bscscan.com/address/0xCa2D81AA7C09A1a025De797600A7081146dceEd9)
  * vUSDD\_Stablecoins: [`0xc3a45ad8812189cAb659aD99E64B1376f6aCD035`](https://bscscan.com/address/0xc3a45ad8812189cAb659aD99E64B1376f6aCD035)
  * vUSDT\_Stablecoins: [`0x5e3072305F9caE1c7A82F6Fe9E38811c74922c3B`](https://bscscan.com/address/0x5e3072305F9caE1c7A82F6Fe9E38811c74922c3B)

### Tron Pool (Legacy / exit-only)

* Comptroller: [`0x23b4404E4E5eC5FF5a6FFb70B7d14E3FabF237B0`](https://bscscan.com/address/0x23b4404E4E5eC5FF5a6FFb70B7d14E3FabF237B0)
* SwapRouter: [`0xacD270Ed7DFd4466Bd931d84fe5B904080E28Bfc`](https://bscscan.com/address/0xacD270Ed7DFd4466Bd931d84fe5B904080E28Bfc)
* Underlying tokens:
  * BTT: [`0x352Cb5E19b12FC216548a2677bD0fce83BaE434B`](https://bscscan.com/address/0x352Cb5E19b12FC216548a2677bD0fce83BaE434B)
  * TRX: [`0xCE7de646e7208a4Ef112cb6ed5038FA6cC6b12e3`](https://bscscan.com/address/0xCE7de646e7208a4Ef112cb6ed5038FA6cC6b12e3)
  * USDD: [`0xd17479997f34dd9156deef8f95a52d81d265be9c`](https://bscscan.com/address/0xd17479997f34dd9156deef8f95a52d81d265be9c)
  * USDT: [`0x55d398326f99059fF775485246999027B3197955`](https://bscscan.com/address/0x55d398326f99059fF775485246999027B3197955)
  * WIN: [`0xaeF0d72a118ce24feE3cD1d43d383897D05B4e99`](https://bscscan.com/address/0xaeF0d72a118ce24feE3cD1d43d383897D05B4e99)
* Markets:
  * vBTT\_Tron: [`0x49c26e12959345472E2Fd95E5f79F8381058d3Ee`](https://bscscan.com/address/0x49c26e12959345472E2Fd95E5f79F8381058d3Ee)
  * vTRX\_Tron: [`0x836beb2cB723C498136e1119248436A645845F4E`](https://bscscan.com/address/0x836beb2cB723C498136e1119248436A645845F4E)
  * vUSDD\_Tron: [`0xf1da185CCe5BeD1BeBbb3007Ef738Ea4224025F7`](https://bscscan.com/address/0xf1da185CCe5BeD1BeBbb3007Ef738Ea4224025F7)
  * vUSDT\_Tron: [`0x281E5378f99A4bc55b295ABc0A3E7eD32Deba059`](https://bscscan.com/address/0x281E5378f99A4bc55b295ABc0A3E7eD32Deba059)
  * vWIN\_Tron: [`0xb114cfA615c828D88021a41bFc524B800E64a9D5`](https://bscscan.com/address/0xb114cfA615c828D88021a41bFc524B800E64a9D5)

## Ethereum

* PoolRegistry: [`0x61CAff113CCaf05FFc6540302c37adcf077C5179`](https://etherscan.io/address/0x61CAff113CCaf05FFc6540302c37adcf077C5179)
* PoolLens: [`0x277950603178BDD223eB53B9b7cF5D0053aa3473`](https://etherscan.io/address/0x277950603178BDD223eB53B9b7cF5D0053aa3473)
* DefaultProxyAdmin: [`0x567e4cc5e085d09f66f836fa8279f38b4e5866b9`](https://etherscan.io/address/0x567e4cc5e085d09f66f836fa8279f38b4e5866b9)
* Comptroller Beacon: [`0xAE2C3F21896c02510aA187BdA0791cDA77083708`](https://etherscan.io/address/0xAE2C3F21896c02510aA187BdA0791cDA77083708)
* VToken Beacon: [`0xfc08aADC7a1A93857f6296C3fb78aBA1d286533a`](https://etherscan.io/address/0xfc08aADC7a1A93857f6296C3fb78aBA1d286533a)

### Core Pool

* Comptroller: [`0x687a01ecF6d3907658f7A7c714749fAC32336D1B`](https://etherscan.io/address/0x687a01ecF6d3907658f7A7c714749fAC32336D1B)
* NativeTokenGateway: [`0x044dd75b9E043ACFD2d6EB56b6BB814df2a9c809`](https://etherscan.io/address/0x044dd75b9E043ACFD2d6EB56b6BB814df2a9c809)
* Underlying tokens:
  * BAL: [`0xba100000625a3754423978a60c9317c58a424e3D`](https://etherscan.io/address/0xba100000625a3754423978a60c9317c58a424e3D)
  * crvUSD: [`0xf939E0A03FB07F59A73314E73794Be0E57ac1b4E`](https://etherscan.io/address/0xf939E0A03FB07F59A73314E73794Be0E57ac1b4E)
  * DAI: [`0x6B175474E89094C44Da98b954EedeAC495271d0F`](https://etherscan.io/address/0x6B175474E89094C44Da98b954EedeAC495271d0F)
  * eBTC: [`0x657e8C867D8B37dCC18fA4Caead9C45EB088C642`](https://etherscan.io/address/0x657e8C867D8B37dCC18fA4Caead9C45EB088C642)
  * EIGEN: [`0xec53bF9167f50cDEB3Ae105f56099aaaB9061F83`](https://etherscan.io/address/0xec53bF9167f50cDEB3Ae105f56099aaaB9061F83)
  * FRAX: [`0x853d955aCEf822Db058eb8505911ED77F175b99e`](https://etherscan.io/address/0x853d955aCEf822Db058eb8505911ED77F175b99e)
  * LBTC: [`0x8236a87084f8B84306f72007F36F2618A5634494`](https://etherscan.io/address/0x8236a87084f8B84306f72007F36F2618A5634494)
  * sFRAX: [`0xA663B02CF0a4b149d2aD41910CB81e23e1c41c32`](https://etherscan.io/address/0xA663B02CF0a4b149d2aD41910CB81e23e1c41c32)
  * SUSDS: [`0xa3931d71877C0E7a3148CB7Eb4463524FEc27fbD`](https://etherscan.io/address/0xa3931d71877C0E7a3148CB7Eb4463524FEc27fbD)
  * sUSDe: [`0x9D39A5DE30e57443BfF2A8307A4256c8797A3497`](https://etherscan.io/address/0x9D39A5DE30e57443BfF2A8307A4256c8797A3497)
  * tBTC: [`0x18084fbA666a33d37592fA2633fD49a74DD93a88`](https://etherscan.io/address/0x18084fbA666a33d37592fA2633fD49a74DD93a88)
  * TUSD: [`0x0000000000085d4780B73119b644AE5ecd22b376`](https://etherscan.io/address/0x0000000000085d4780B73119b644AE5ecd22b376)
  * USDC: [`0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`](https://etherscan.io/address/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48)
  * USDe: [`0x4c9EDD5852cd905f086C759E8383e09bff1E68B3`](https://etherscan.io/address/0x4c9EDD5852cd905f086C759E8383e09bff1E68B3)
  * USDS: [`0xdC035D45d973E3EC169d2276DDab16f1e407384F`](https://etherscan.io/address/0xdC035D45d973E3EC169d2276DDab16f1e407384F)
  * USDT: [`0xdAC17F958D2ee523a2206206994597C13D831ec7`](https://etherscan.io/address/0xdAC17F958D2ee523a2206206994597C13D831ec7)
  * WBTC: [`0x2260FAC5E5542a773Aa44fBCfeDf7C193bc2C599`](https://etherscan.io/address/0x2260FAC5E5542a773Aa44fBCfeDf7C193bc2C599)
  * WETH: [`0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2`](https://etherscan.io/address/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2)
  * weETHs: [`0x917ceE801a67f933F2e6b33fC0cD1ED2d5909D88`](https://etherscan.io/address/0x917ceE801a67f933F2e6b33fC0cD1ED2d5909D88)
  * yvUSDC-1: [`0xBe53A109B494E5c9f97b9Cd39Fe969BE68BF6204`](https://etherscan.io/address/0xBe53A109B494E5c9f97b9Cd39Fe969BE68BF6204)
  * yvUSDT-1: [`0x310B7Ea7475A0B449Cfd73bE81522F1B88eFAFaa`](https://etherscan.io/address/0x310B7Ea7475A0B449Cfd73bE81522F1B88eFAFaa)
  * yvUSDS-1: [`0x182863131F9a4630fF9E27830d945B1413e347E8`](https://etherscan.io/address/0x182863131F9a4630fF9E27830d945B1413e347E8)
  * yvWETH-1: [`0xc56413869c6CDf96496f2b1eF801fEDBdFA7dDB0`](https://etherscan.io/address/0xc56413869c6CDf96496f2b1eF801fEDBdFA7dDB0)
* Markets:
  * vBAL\_Core: [`0x0Ec5488e4F8f319213a14cab188E01fB8517Faa8`](https://etherscan.io/address/0x0Ec5488e4F8f319213a14cab188E01fB8517Faa8)
  * vcrvUSD\_Core: [`0x672208C10aaAA2F9A6719F449C4C8227bc0BC202`](https://etherscan.io/address/0x672208C10aaAA2F9A6719F449C4C8227bc0BC202)
  * vDAI\_Core: [`0xd8AdD9B41D4E1cd64Edad8722AB0bA8D35536657`](https://etherscan.io/address/0xd8AdD9B41D4E1cd64Edad8722AB0bA8D35536657)
  * veBTC\_Core: [`0x325cEB02fe1C2fF816A83a5770eA0E88e2faEcF2`](https://etherscan.io/address/0x325cEB02fe1C2fF816A83a5770eA0E88e2faEcF2)
  * vEIGEN\_Core: [`0x256AdDBe0a387c98f487e44b85c29eb983413c5e`](https://etherscan.io/address/0x256AdDBe0a387c98f487e44b85c29eb983413c5e)
  * vFRAX\_Core: [`0x4fAfbDc4F2a9876Bd1764827b26fb8dc4FD1dB95`](https://etherscan.io/address/0x4fAfbDc4F2a9876Bd1764827b26fb8dc4FD1dB95)
  * vLBTC\_Core: [`0x25C20e6e110A1cE3FEbaCC8b7E48368c7b2F0C91`](https://etherscan.io/address/0x25C20e6e110A1cE3FEbaCC8b7E48368c7b2F0C91)
  * vsFRAX\_Core: [`0x17142a05fe678e9584FA1d88EfAC1bF181bF7ABe`](https://etherscan.io/address/0x17142a05fe678e9584FA1d88EfAC1bF181bF7ABe)
  * vsUSDS\_Core: [`0xE36Ae842DbbD7aE372ebA02C8239cd431cC063d6`](https://etherscan.io/address/0xE36Ae842DbbD7aE372ebA02C8239cd431cC063d6)
  * vsUSDe\_Core: [`0xa836ce315b7A6Bb19397Ee996551659B1D92298e`](https://etherscan.io/address/0xa836ce315b7A6Bb19397Ee996551659B1D92298e)
  * vtBTC\_Core: [`0x5e35C312862d53FD566737892aDCf010cb4928F7`](https://etherscan.io/address/0x5e35C312862d53FD566737892aDCf010cb4928F7)
  * vTUSD\_Core: [`0x13eB80FDBe5C5f4a7039728E258A6f05fb3B912b`](https://etherscan.io/address/0x13eB80FDBe5C5f4a7039728E258A6f05fb3B912b)
  * vUSDC\_Core: [`0x17C07e0c232f2f80DfDbd7a95b942D893A4C5ACb`](https://etherscan.io/address/0x17C07e0c232f2f80DfDbd7a95b942D893A4C5ACb)
  * vUSDe\_Core: [`0xa0EE2bAA024cC3AA1BC9395522D07B7970Ca75b3`](https://etherscan.io/address/0xa0EE2bAA024cC3AA1BC9395522D07B7970Ca75b3)
  * vUSDS\_Core: [`0x0c6B19287999f1e31a5c0a44393b24B62D2C0468`](https://etherscan.io/address/0x0c6B19287999f1e31a5c0a44393b24B62D2C0468)
  * vUSDT\_Core: [`0x8C3e3821259B82fFb32B2450A95d2dcbf161C24E`](https://etherscan.io/address/0x8C3e3821259B82fFb32B2450A95d2dcbf161C24E)
  * vWBTC\_Core: [`0x8716554364f20BCA783cb2BAA744d39361fd1D8d`](https://etherscan.io/address/0x8716554364f20BCA783cb2BAA744d39361fd1D8d)
  * vWETH\_Core: [`0x7c8ff7d2A1372433726f879BD945fFb250B94c65`](https://etherscan.io/address/0x7c8ff7d2A1372433726f879BD945fFb250B94c65)
  * vweETHs\_Core: [`0xc42E4bfb996ED35235bda505430cBE404Eb49F77`](https://etherscan.io/address/0xc42E4bfb996ED35235bda505430cBE404Eb49F77)
  * vyvUSDC-1\_Core: [`0xf87c0a64dc3a8622D6c63265FA29137788163879`](https://etherscan.io/address/0xf87c0a64dc3a8622D6c63265FA29137788163879)
  * vyvUSDT-1\_Core: [`0x475d0C68a8CD275c15D1F01F4f291804E445F677`](https://etherscan.io/address/0x475d0C68a8CD275c15D1F01F4f291804E445F677)
  * vyvUSDS-1\_Core: [`0x520d67226Bc904aC122dcE66ed2f8f61AA1ED764`](https://etherscan.io/address/0x520d67226Bc904aC122dcE66ed2f8f61AA1ED764)
  * vyvWETH-1\_Core: [`0xba3916302cBA4aBcB51a01e706fC6051AaF272A0`](https://etherscan.io/address/0xba3916302cBA4aBcB51a01e706fC6051AaF272A0)

### Curve Pool (Legacy / exit-only)

* Comptroller: [`0x67aA3eCc5831a65A5Ba7be76BED3B5dc7DB60796`](https://etherscan.io/address/0x67aA3eCc5831a65A5Ba7be76BED3B5dc7DB60796)
* Underlying tokens:
  * CRV: [`0xD533a949740bb3306d119CC777fa900bA034cd52`](https://etherscan.io/address/0xD533a949740bb3306d119CC777fa900bA034cd52)
  * crvUSD: [`0xf939E0A03FB07F59A73314E73794Be0E57ac1b4E`](https://etherscan.io/address/0xf939E0A03FB07F59A73314E73794Be0E57ac1b4E)
* Markets:
  * vCRV\_Curve: [`0x30aD10Bd5Be62CAb37863C2BfcC6E8fb4fD85BDa`](https://etherscan.io/address/0x30aD10Bd5Be62CAb37863C2BfcC6E8fb4fD85BDa)
  * vcrvUSD\_Curve: [`0x2d499800239C4CD3012473Cb1EAE33562F0A6933`](https://etherscan.io/address/0x2d499800239C4CD3012473Cb1EAE33562F0A6933)

### Ethena Pool (Legacy / exit-only)

* Comptroller: [`0x562d2b6FF1dbf5f63E233662416782318cC081E4`](https://etherscan.io/address/0x562d2b6FF1dbf5f63E233662416782318cC081E4)
* Underlying tokens:
  * PT-sUSDE-27MAR2025 [`0xE00bd3Df25fb187d6ABBB620b3dfd19839947b81`](https://etherscan.io/address/0xE00bd3Df25fb187d6ABBB620b3dfd19839947b81)
  * PT-USDe-27MAR2025[`0x8A47b431A7D947c6a3ED6E42d501803615a97EAa`](https://etherscan.io/address/0x8A47b431A7D947c6a3ED6E42d501803615a97EAa)
  * sUSDe: [`0x9D39A5DE30e57443BfF2A8307A4256c8797A3497`](https://etherscan.io/address/0x9D39A5DE30e57443BfF2A8307A4256c8797A3497)
  * USDC [`0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`](https://etherscan.io/address/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48)
* Markets:
  * vPT-sUSDE-27MAR2025\_Ethena: [`0xCca202a95E8096315E3F19E46e19E1b326634889`](https://etherscan.io/address/0xCca202a95E8096315E3F19E46e19E1b326634889)
  * vPT-USDe-27MAR2025\_Ethena: [`0x62D9E2010Cff87Bae05B91d5E04605ef864ABc3B`](https://etherscan.io/address/0x62D9E2010Cff87Bae05B91d5E04605ef864ABc3B)
  * vsUSDe\_Ethena: [`0x0792b9c60C728C1D2Fd6665b3D7A08762a9b28e0`](https://etherscan.io/address/0x0792b9c60C728C1D2Fd6665b3D7A08762a9b28e0)
  * vUSDC\_Ethena: [`0xa8e7f9473635a5CB79646f14356a9Fc394CA111A`](https://etherscan.io/address/0xa8e7f9473635a5CB79646f14356a9Fc394CA111A)

### Liquid Staked ETH Pool (Legacy / exit-only)

* Comptroller: [`0xF522cd0360EF8c2FF48B648d53EA1717Ec0F3Ac3`](https://etherscan.io/address/0xF522cd0360EF8c2FF48B648d53EA1717Ec0F3Ac3)
* NativeTokenGateway: [`0xBC1471308eb2287eBE137420Eb1664A964895D21`](https://etherscan.io/address/0xBC1471308eb2287eBE137420Eb1664A964895D21)
* Underlying tokens:
  * ezETH [`0xbf5495Efe5DB9ce00f80364C8B423567e58d2110`](https://etherscan.io/address/0xbf5495Efe5DB9ce00f80364C8B423567e58d2110)
  * pufETH: [`0xD9A442856C234a39a81a089C06451EBAa4306a72`](https://etherscan.io/address/0xD9A442856C234a39a81a089C06451EBAa4306a72)
  * rsETH [`0xA1290d69c65A6Fe4DF752f95823fae25cB99e5A7`](https://etherscan.io/address/0xA1290d69c65A6Fe4DF752f95823fae25cB99e5A7)
  * sfrxETH: [`0xac3E018457B222d93114458476f3E3416Abbe38F`](https://etherscan.io/address/0xac3E018457B222d93114458476f3E3416Abbe38F)
  * weETH: [`0xCd5fE23C85820F7B72D0926FC9b05b43E359b7ee`](https://etherscan.io/address/0xCd5fE23C85820F7B72D0926FC9b05b43E359b7ee)
  * weETHs: [`0x917ceE801a67f933F2e6b33fC0cD1ED2d5909D88`](https://etherscan.io/address/0x917ceE801a67f933F2e6b33fC0cD1ED2d5909D88)
  * WETH: [`0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2`](https://etherscan.io/address/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2)
  * wstETH: [`0x7f39C581F595B53c5cb19bD0b3f8dA6c935E2Ca0`](https://etherscan.io/address/0x7f39C581F595B53c5cb19bD0b3f8dA6c935E2Ca0)
  * PT-weETH-26DEC2024: [`0x6ee2b5E19ECBa773a352E5B21415Dc419A700d1d`](https://etherscan.io/address/0x6ee2b5E19ECBa773a352E5B21415Dc419A700d1d)
* Markets:
  * vezETH\_LiquidStakedETH: [`0xA854D35664c658280fFf27B6eDC6C4195c3229B3`](https://etherscan.io/address/0xA854D35664c658280fFf27B6eDC6C4195c3229B3)
  * vpufETH\_LiquidStakedETH: [`0xE0ee5dDeBFe0abe0a4Af50299D68b74Cec31668e`](https://etherscan.io/address/0xE0ee5dDeBFe0abe0a4Af50299D68b74Cec31668e)
  * vrsETH\_LiquidStakedETH: [`0xDB6C345f864883a8F4cae87852Ac342589E76D1B`](https://etherscan.io/address/0xDB6C345f864883a8F4cae87852Ac342589E76D1B)
  * vsfrxETH\_LiquidStakedETH: [`0xF9E9Fe17C00a8B96a8ac20c4E344C8688D7b947E`](https://etherscan.io/address/0xF9E9Fe17C00a8B96a8ac20c4E344C8688D7b947E)
  * vweETH\_LiquidStakedETH: [`0xb4933AF59868986316Ed37fa865C829Eba2df0C7`](https://etherscan.io/address/0xb4933AF59868986316Ed37fa865C829Eba2df0C7)
  * vweETHs\_LiquidStakedETH: [`0xEF26C64bC06A8dE4CA5D31f119835f9A1d9433b9`](https://etherscan.io/address/0xEF26C64bC06A8dE4CA5D31f119835f9A1d9433b9)
  * vWETH\_LiquidStakedETH: [`0xc82780Db1257C788F262FBbDA960B3706Dfdcaf2`](https://etherscan.io/address/0xc82780Db1257C788F262FBbDA960B3706Dfdcaf2)
  * vwstETH\_LiquidStakedETH: [`0x4a240F0ee138697726C8a3E43eFE6Ac3593432CB`](https://etherscan.io/address/0x4a240F0ee138697726C8a3E43eFE6Ac3593432CB)
  * vPT-weETH-26DEC2024\_LiquidStakedETH: [`0x76697f8eaeA4bE01C678376aAb97498Ee8f80D5C`](https://etherscan.io/address/0x76697f8eaeA4bE01C678376aAb97498Ee8f80D5C)

## opBNB Chain Mainnet

* PoolRegistry: [`0x345a030Ad22e2317ac52811AC41C1A63cfa13aEe`](https://opbnbscan.com/address/0x345a030Ad22e2317ac52811AC41C1A63cfa13aEe)
* PoolLens: [`0xA21E48d143818aB0b5231542A486609dFcc20Ee8`](https://opbnbscan.com/address/0xA21E48d143818aB0b5231542A486609dFcc20Ee8)
* DefaultProxyAdmin: [`0xF77bD1D893F67b3EB2Cd256239c98Ba3F238fb52`](https://opbnbscan.com/address/0xF77bD1D893F67b3EB2Cd256239c98Ba3F238fb52)
* Comptroller Beacon: [`0x11C3e19236ce17729FC66b74B537de00C54d44e7`](https://opbnbscan.com/address/0x11C3e19236ce17729FC66b74B537de00C54d44e7)
* VToken Beacon: [`0xfeD1d3a13597c5aBc893Af41ED5cb17e64c847c7`](https://opbnbscan.com/address/0xfeD1d3a13597c5aBc893Af41ED5cb17e64c847c7)

### Core Pool

* Comptroller: [`0xD6e3E2A1d8d95caE355D15b3b9f8E5c2511874dd`](https://opbnbscan.com/address/0xD6e3E2A1d8d95caE355D15b3b9f8E5c2511874dd)
* NativeTokenGateway: [`0x7bAf6019C90B93aD30f8aD6a2EcCD2B11427b29f`](https://opbnbscan.com/address/0x7bAf6019C90B93aD30f8aD6a2EcCD2B11427b29f)
* Underlying tokens:
  * BTCB: [`0x7c6b91D9Be155A6Db01f749217d76fF02A7227F2`](https://opbnbscan.com/address/0x7c6b91D9Be155A6Db01f749217d76fF02A7227F2)
  * ETH: [`0xE7798f023fC62146e8Aa1b36Da45fb70855a77Ea`](https://opbnbscan.com/address/0xE7798f023fC62146e8Aa1b36Da45fb70855a77Ea)
  * FDUSD: [`0x50c5725949A6F0c72E6C4a641F24049A917DB0Cb`](https://opbnbscan.com/address/0x50c5725949A6F0c72E6C4a641F24049A917DB0Cb)
  * USDT: [`0x9e5AAC1Ba1a2e6aEd6b32689DFcF62A509Ca96f3`](https://opbnbscan.com/address/0x9e5AAC1Ba1a2e6aEd6b32689DFcF62A509Ca96f3)
  * WBNB: [`0x4200000000000000000000000000000000000006`](https://opbnbscan.com/address/0x4200000000000000000000000000000000000006)
* Markets:
  * vBTCB\_Core: [`0xED827b80Bd838192EA95002C01B5c6dA8354219a`](https://opbnbscan.com/address/0xED827b80Bd838192EA95002C01B5c6dA8354219a)
  * vETH\_Core: [`0x509e81eF638D489936FA85BC58F52Df01190d26C`](https://opbnbscan.com/address/0x509e81eF638D489936FA85BC58F52Df01190d26C)
  * vFDUSD\_Core: [`0x13B492B8A03d072Bab5C54AC91Dba5b830a50917`](https://opbnbscan.com/address/0x13B492B8A03d072Bab5C54AC91Dba5b830a50917)
  * vUSDT\_Core: [`0xb7a01Ba126830692238521a1aA7E7A7509410b8e`](https://opbnbscan.com/address/0xb7a01Ba126830692238521a1aA7E7A7509410b8e)
  * vWBNB\_Core: [`0x53d11cB8A0e5320Cd7229C3acc80d1A0707F2672`](https://opbnbscan.com/address/0x53d11cB8A0e5320Cd7229C3acc80d1A0707F2672)

## Arbitrum One

* PoolRegistry: [`0x382238f07Bc4Fe4aA99e561adE8A4164b5f815DA`](https://arbiscan.io/address/0x382238f07Bc4Fe4aA99e561adE8A4164b5f815DA)
* PoolLens: [`0x53F34FF95367B2A4542461a6A63fD321F8da22AD`](https://arbiscan.io/address/0x53F34FF95367B2A4542461a6A63fD321F8da22AD)
* DefaultProxyAdmin: [`0xF6fF3e9459227f0cDE8B102b90bE25960317b216`](https://arbiscan.io/address/0xF6fF3e9459227f0cDE8B102b90bE25960317b216)
* Comptroller Beacon: [`0x8b6c2E8672504523Ca3a29a5527EcF47fC7d43FC`](https://arbiscan.io/address/0x8b6c2E8672504523Ca3a29a5527EcF47fC7d43FC)
* VToken Beacon: [`0xE9381D8CA7006c12Ae9eB97890575E705996fa66`](https://arbiscan.io/address/0xE9381D8CA7006c12Ae9eB97890575E705996fa66)

### Core Pool

* Comptroller: [`0x317c1A5739F39046E20b08ac9BeEa3f10fD43326`](https://arbiscan.io/address/0x317c1A5739F39046E20b08ac9BeEa3f10fD43326)
* NativeTokenGateway: [`0xc8e51418cadc001157506b306C6d0b878f1ff755`](https://arbiscan.io/address/0xc8e51418cadc001157506b306C6d0b878f1ff755)
* Underlying tokens:
  * ARB: [`0x912ce59144191c1204e64559fe8253a0e49e6548`](https://arbiscan.io/address/0x912ce59144191c1204e64559fe8253a0e49e6548)
  * GM (gmBTC-USDC): [`0x47c031236e19d024b42f8AE6780E44A573170703`](https://arbiscan.io/address/0x47c031236e19d024b42f8AE6780E44A573170703)
  * GM (gmWETH-USDC): [`0x70d95587d40A2caf56bd97485aB3Eec10Bee6336`](https://arbiscan.io/address/0x70d95587d40A2caf56bd97485aB3Eec10Bee6336)
  * USDC: [`0xaf88d065e77c8cc2239327c5edb3a432268e5831`](https://arbiscan.io/address/0xaf88d065e77c8cc2239327c5edb3a432268e5831)
  * USDT: [`0xfd086bc7cd5c481dcc9c85ebe478a1c0b69fcbb9`](https://arbiscan.io/address/0xfd086bc7cd5c481dcc9c85ebe478a1c0b69fcbb9)
  * WBTC: [`0x2f2a2543b76a4166549f7aab2e75bef0aefc5b0f`](https://arbiscan.io/address/0x2f2a2543b76a4166549f7aab2e75bef0aefc5b0f)
  * WETH: [`0x82af49447d8a07e3bd95bd0d56f35241523fbab1`](https://arbiscan.io/address/0x82af49447d8a07e3bd95bd0d56f35241523fbab1)
* Markets:
  * vARB\_Core: [`0xAeB0FEd69354f34831fe1D16475D9A83ddaCaDA6`](https://arbiscan.io/address/0xAeB0FEd69354f34831fe1D16475D9A83ddaCaDA6)
  * vgmBTC-USDC\_Core: [`0x4f3a73f318C5EA67A86eaaCE24309F29f89900dF`](https://arbiscan.io/address/0x4f3a73f318C5EA67A86eaaCE24309F29f89900dF)
  * vgmWETH-USDC\_Core: [`0x9bb8cEc9C0d46F53b4f2173BB2A0221F66c353cC`](https://arbiscan.io/address/0x9bb8cEc9C0d46F53b4f2173BB2A0221F66c353cC)
  * vUSDC\_Core: [`0x7D8609f8da70fF9027E9bc5229Af4F6727662707`](https://arbiscan.io/address/0x7D8609f8da70fF9027E9bc5229Af4F6727662707)
  * vUSDT\_Core: [`0xB9F9117d4200dC296F9AcD1e8bE1937df834a2fD`](https://arbiscan.io/address/0xB9F9117d4200dC296F9AcD1e8bE1937df834a2fD)
  * vWBTC\_Core: [`0xaDa57840B372D4c28623E87FC175dE8490792811`](https://arbiscan.io/address/0xaDa57840B372D4c28623E87FC175dE8490792811)
  * vWETH\_Core: [`0x68a34332983f4Bf866768DD6D6E638b02eF5e1f0`](https://arbiscan.io/address/0x68a34332983f4Bf866768DD6D6E638b02eF5e1f0)

### Liquid Staked ETH Pool (Legacy / exit-only)

* Comptroller: [`0x52bAB1aF7Ff770551BD05b9FC2329a0Bf5E23F16`](https://arbiscan.io/address/0x52bAB1aF7Ff770551BD05b9FC2329a0Bf5E23F16)
* NativeTokenGateway: [`0xD1e89806BAB8Cd7680DFc7425D1fA6d7D5F0C3FE`](https://arbiscan.io/address/0xD1e89806BAB8Cd7680DFc7425D1fA6d7D5F0C3FE)
* Underlying tokens:
  * weETH: [`0x35751007a407ca6FEFfE80b3cB397736D2cf4dbe`](https://arbiscan.io/address/0x35751007a407ca6FEFfE80b3cB397736D2cf4dbe)
  * WETH: [`0x82af49447d8a07e3bd95bd0d56f35241523fbab1`](https://arbiscan.io/address/0x82af49447d8a07e3bd95bd0d56f35241523fbab1)
  * wstETH: [`0x5979D7b546E38E414F7E9822514be443A4800529`](https://arbiscan.io/address/0x5979D7b546E38E414F7E9822514be443A4800529)
* Markets:
  * vweETH\_LiquidStakedETH: [`0x246a35E79a3a0618535A469aDaF5091cAA9f7E88`](https://arbiscan.io/address/0x246a35E79a3a0618535A469aDaF5091cAA9f7E88)
  * vWETH\_LiquidStakedETH: [`0x39D6d13Ea59548637104E40e729E4aABE27FE106`](https://arbiscan.io/address/0x39D6d13Ea59548637104E40e729E4aABE27FE106)
  * vwstETH\_LiquidStakedETH: [`0x9df6B5132135f14719696bBAe3C54BAb272fDb16`](https://arbiscan.io/address/0x9df6B5132135f14719696bBAe3C54BAb272fDb16)

## ZKsync Mainnet

* PoolRegistry: [`0xFD96B926298034aed9bBe0Cca4b651E41eB87Bc4`](https://explorer.zksync.io/address/0xFD96B926298034aed9bBe0Cca4b651E41eB87Bc4)
* PoolLens: [`0x69FC4232959131B4992597B739cEC97Ee898aA68`](https://explorer.zksync.io/address/0x69FC4232959131B4992597B739cEC97Ee898aA68)
* DefaultProxyAdmin: [`0x8Ea1A989B036f7Ef21bb95CE4E7961522Ca00287`](https://explorer.zksync.io/address/0x8Ea1A989B036f7Ef21bb95CE4E7961522Ca00287)
* Comptroller Beacon: [`0x0221415aF47FD261dD39B72018423dADe5d937c5`](https://explorer.zksync.io/address/0x0221415aF47FD261dD39B72018423dADe5d937c5)
* VToken Beacon: [`0x53523537aa330640B80400EB8B309fF5896E7eb5`](https://explorer.zksync.io/address/0x53523537aa330640B80400EB8B309fF5896E7eb5)

### Core Pool

* Comptroller: [`0xddE4D098D9995B659724ae6d5E3FB9681Ac941B1`](https://explorer.zksync.io/address/0xddE4D098D9995B659724ae6d5E3FB9681Ac941B1)
* NativeTokenGateway: [`0xeEDE4e1BDaC489BD851970bE3952B729C4238A68`](https://explorer.zksync.io/address/0xeEDE4e1BDaC489BD851970bE3952B729C4238A68)
* Underlying tokens:
  * USDC: [`0x1d17CBcF0D6D143135aE902365D2E5e2A16538D4`](https://explorer.zksync.io/address/0x1d17CBcF0D6D143135aE902365D2E5e2A16538D4)
  * USDC\_E: [`0x3355df6D4c9C3035724Fd0e3914dE96A5a83aaf4`](https://explorer.zksync.io/address/0x3355df6D4c9C3035724Fd0e3914dE96A5a83aaf4)
  * USDT: [`0x493257fD37EDB34451f62EDf8D2a0C418852bA4C`](https://explorer.zksync.io/address/0x493257fD37EDB34451f62EDf8D2a0C418852bA4C)
  * WBTC: [`0xBBeB516fb02a01611cBBE0453Fe3c580D7281011`](https://explorer.zksync.io/address/0xBBeB516fb02a01611cBBE0453Fe3c580D7281011)
  * WETH: [`0x5AEa5775959fBC2557Cc8789bC1bf90A239D9a91`](https://explorer.zksync.io/address/0x5AEa5775959fBC2557Cc8789bC1bf90A239D9a91)
  * wstETH: [`0x703b52F2b28fEbcB60E1372858AF5b18849FE867`](https://explorer.zksync.io/address/0x703b52F2b28fEbcB60E1372858AF5b18849FE867)
  * wUSDM: [`0xA900cbE7739c96D2B153a273953620A701d5442b`](https://explorer.zksync.io/address/0xA900cbE7739c96D2B153a273953620A701d5442b)
  * ZK: [`0x5A7d6b2F92C77FAD6CCaBd7EE0624E64907Eaf3E`](https://explorer.zksync.io/address/0x5A7d6b2F92C77FAD6CCaBd7EE0624E64907Eaf3E)
  * zkETH: [`0xb72207E1FB50f341415999732A20B6D25d8127aa`](https://explorer.zksync.io/address/0xb72207E1FB50f341415999732A20B6D25d8127aa)
* Markets:
  * vUSDC\_Core: [`0x84064c058F2EFea4AB648bB6Bd7e40f83fFDe39a`](https://explorer.zksync.io/address/0x84064c058F2EFea4AB648bB6Bd7e40f83fFDe39a)
  * vUSDC\_E\_Core: [`0x1aF23bD57c62A99C59aD48236553D0Dd11e49D2D`](https://explorer.zksync.io/address/0x1aF23bD57c62A99C59aD48236553D0Dd11e49D2D)
  * vUSDT\_Core: [`0x69cDA960E3b20DFD480866fFfd377Ebe40bd0A46`](https://explorer.zksync.io/address/0x69cDA960E3b20DFD480866fFfd377Ebe40bd0A46)
  * vWBTC\_Core: [`0xAF8fD83cFCbe963211FAaf1847F0F217F80B4719`](https://explorer.zksync.io/address/0xAF8fD83cFCbe963211FAaf1847F0F217F80B4719)
  * vWETH\_Core: [`0x1Fa916C27c7C2c4602124A14C77Dbb40a5FF1BE8`](https://explorer.zksync.io/address/0x1Fa916C27c7C2c4602124A14C77Dbb40a5FF1BE8)
  * vwstETH\_Core: [`0x03CAd66259f7F34EE075f8B62D133563D249eDa4`](https://explorer.zksync.io/address/0x03CAd66259f7F34EE075f8B62D133563D249eDa4)
  * vwUSDM\_Core: [`0x183dE3C349fCf546aAe925E1c7F364EA6FB4033c`](https://explorer.zksync.io/address/0x183dE3C349fCf546aAe925E1c7F364EA6FB4033c)
  * vZK\_Core: [`0x697a70779C1A03Ba2BD28b7627a902BFf831b616`](https://explorer.zksync.io/address/0x697a70779C1A03Ba2BD28b7627a902BFf831b616)
  * vzkETH\_Core: [`0xCEb7Da150d16aCE58F090754feF2775C23C8b631`](https://explorer.zksync.io/address/0xCEb7Da150d16aCE58F090754feF2775C23C8b631)

## Optimism Mainnet

* PoolRegistry: [`0x147780799840d541C1d7c998F0cbA996d11D62bb`](https://optimistic.etherscan.io/address/0x147780799840d541C1d7c998F0cbA996d11D62bb)
* PoolLens: [`0x142160A2E699e33af337741f157D96aAd6bC72aA`](https://optimistic.etherscan.io/address/0x142160A2E699e33af337741f157D96aAd6bC72aA)
* DefaultProxyAdmin: [`0xeaF9490cBEA6fF9bA1D23671C39a799CeD0DCED2`](https://optimistic.etherscan.io/address/0xeaF9490cBEA6fF9bA1D23671C39a799CeD0DCED2)
* Comptroller Beacon: [`0x64f9306496ccF7b7369d02d68D6abcA2Edfb871d`](https://optimistic.etherscan.io/address/0x64f9306496ccF7b7369d02d68D6abcA2Edfb871d)
* VToken Beacon: [`0xd550Bdfa9402e215De0BabCb99F7294BE0268367`](https://optimistic.etherscan.io/address/0xd550Bdfa9402e215De0BabCb99F7294BE0268367)

### Core Pool

* Comptroller: [`0x5593FF68bE84C966821eEf5F0a988C285D5B7CeC`](https://optimistic.etherscan.io/address/0x5593FF68bE84C966821eEf5F0a988C285D5B7CeC)
* NativeTokenGateway: [`0x5B1b7465cfDE450e267b562792b434277434413c`](https://optimistic.etherscan.io/address/0x5B1b7465cfDE450e267b562792b434277434413c)
* Underlying tokens:
  * OP: [`0x4200000000000000000000000000000000000042`](https://optimistic.etherscan.io/address/0x4200000000000000000000000000000000000042)
  * USDC: [`0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85`](https://optimistic.etherscan.io/address/0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85)
  * USDT: [`0x94b008aA00579c1307B0EF2c499aD98a8ce58e58`](https://optimistic.etherscan.io/address/0x94b008aA00579c1307B0EF2c499aD98a8ce58e58)
  * WBTC: [`0x68f180fcCe6836688e9084f035309E29Bf0A2095`](https://optimistic.etherscan.io/address/0x68f180fcCe6836688e9084f035309E29Bf0A2095)
  * WETH: [`0x4200000000000000000000000000000000000006`](https://optimistic.etherscan.io/address/0x4200000000000000000000000000000000000006)
* Markets:
  * vOP\_Core: [`0x6b846E3418455804C1920fA4CC7a31A51C659A2D`](https://optimistic.etherscan.io/address/0x6b846E3418455804C1920fA4CC7a31A51C659A2D)
  * vUSDC\_Core: [`0x1C9406ee95B7af55F005996947b19F91B6D55b15`](https://optimistic.etherscan.io/address/0x1C9406ee95B7af55F005996947b19F91B6D55b15)
  * vUSDT\_Core: [`0x37ac9731B0B02df54975cd0c7240e0977a051721`](https://optimistic.etherscan.io/address/0x37ac9731B0B02df54975cd0c7240e0977a051721)
  * vWBTC\_Core: [`0x9EfdCfC2373f81D3DF24647B1c46e15268884c46`](https://optimistic.etherscan.io/address/0x9EfdCfC2373f81D3DF24647B1c46e15268884c46)
  * vWETH\_Core: [`0x66d5AE25731Ce99D46770745385e662C8e0B4025`](https://optimistic.etherscan.io/address/0x66d5AE25731Ce99D46770745385e662C8e0B4025)

## Base Mainnet

* PoolRegistry: [`0xeef902918DdeCD773D4B422aa1C6e1673EB9136F`](https://basescan.org/address/0xeef902918DdeCD773D4B422aa1C6e1673EB9136F)
* PoolLens: [`0x89825677fb4845f5Fc0B227e387455ECa1200058`](https://basescan.org/address/0x89825677fb4845f5Fc0B227e387455ECa1200058)
* DefaultProxyAdmin: [`0x7B06EF6b68648C61aFE0f715740fE3950B90746B`](https://basescan.org/address/0x7B06EF6b68648C61aFE0f715740fE3950B90746B)
* Comptroller Beacon: [`0x1b6dE1C670db291bcbF793320a42dbBD858E67aC`](https://basescan.org/address/0x1b6dE1C670db291bcbF793320a42dbBD858E67aC)
* VToken Beacon: [`0x87a6476510368c4Bfb70d04A3B0e5a881eC7f0d1`](https://basescan.org/address/0x87a6476510368c4Bfb70d04A3B0e5a881eC7f0d1)

### Core Pool

* Comptroller: [`0x0C7973F9598AA62f9e03B94E92C967fD5437426C`](https://basescan.org/address/0x0C7973F9598AA62f9e03B94E92C967fD5437426C)
* NativeTokenGateway: [`0x8e890ca3829c740895cdEACd4a3BE36ff9343643`](https://basescan.org/address/0x8e890ca3829c740895cdEACd4a3BE36ff9343643)
* Underlying tokens:
  * cbBTC: [`0xcbb7c0000ab88b473b1f5afd9ef808440eed33bf`](https://basescan.org/address/0xcbb7c0000ab88b473b1f5afd9ef808440eed33bf)
  * USDC: [`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`](https://basescan.org/address/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913)
  * WETH: [`0x4200000000000000000000000000000000000006`](https://basescan.org/address/0x4200000000000000000000000000000000000006)
  * wstETH: [`0xc1cba3fcea344f92d9239c08c0568f6f2f0ee452`](https://basescan.org/address/0xc1cba3fcea344f92d9239c08c0568f6f2f0ee452)
  * wsuperOETHb: [`0x7FcD174E80f264448ebeE8c88a7C4476AAF58Ea6`](https://basescan.org/address/0x7FcD174E80f264448ebeE8c88a7C4476AAF58Ea6)
* Markets:
  * vcbBTC\_Core: [`0x7bBd1005bB24Ec84705b04e1f2DfcCad533b6D72`](https://basescan.org/address/0x7bBd1005bB24Ec84705b04e1f2DfcCad533b6D72)
  * vUSDC\_Core: [`0x3cb752d175740043Ec463673094e06ACDa2F9a2e`](https://basescan.org/address/0x3cb752d175740043Ec463673094e06ACDa2F9a2e)
  * vWETH\_Core: [`0xEB8A79bD44cF4500943bf94a2b4434c95C008599`](https://basescan.org/address/0xEB8A79bD44cF4500943bf94a2b4434c95C008599)
  * vwstETH\_Core: [`0x133d3BCD77158D125B75A17Cb517fFD4B4BE64C5`](https://basescan.org/address/0x133d3BCD77158D125B75A17Cb517fFD4B4BE64C5)
  * vwsuperOETHb\_Core: [`0x75201D81B3B0b9D17b179118837Be37f64fc4930`](https://basescan.org/address/0x75201D81B3B0b9D17b179118837Be37f64fc4930)

## Unichain Mainnet

* PoolRegistry: [`0x0C52403E16BcB8007C1e54887E1dFC1eC9765D7C`](https://uniscan.xyz/address/0x0C52403E16BcB8007C1e54887E1dFC1eC9765D7C)
* PoolLens: [`0xe192aeDBDBd235DBF33Ea1444f2B908Ea3E78419`](https://uniscan.xyz/address/0xe192aeDBDBd235DBF33Ea1444f2B908Ea3E78419)
* DefaultProxyAdmin: [`0x78e9fff2ab8daAB8559070d897C399E5e1C5074c`](https://uniscan.xyz/address/0x78e9fff2ab8daAB8559070d897C399E5e1C5074c)
* Comptroller Beacon: [`0xE57824ffF03fB19D7f93139A017a7E70f6F25166`](https://uniscan.xyz/address/0xE57824ffF03fB19D7f93139A017a7E70f6F25166)
* VToken Beacon: [`0x42c1Efb9Dd9424c5ac8e6EcEa4eb03940c4a15Fc`](https://uniscan.xyz/address/0x42c1Efb9Dd9424c5ac8e6EcEa4eb03940c4a15Fc)

### Core Pool

* Comptroller: [`0xe22af1e6b78318e1Fe1053Edbd7209b8Fc62c4Fe`](https://uniscan.xyz/address/0xe22af1e6b78318e1Fe1053Edbd7209b8Fc62c4Fe)
* NativeTokenGateway: [`0x4441aE3bCEd3210edbA35d0F7348C493E79F1C52`](https://uniscan.xyz/address/0x4441aE3bCEd3210edbA35d0F7348C493E79F1C52)
* Underlying tokens:
  * USDC: [`0x078D782b760474a361dDA0AF3839290b0EF57AD6`](https://uniscan.xyz/address/0x078D782b760474a361dDA0AF3839290b0EF57AD6)
  * USD₮0: [`0x9151434b16b9763660705744891fA906F660EcC5`](https://uniscan.xyz/address/0x9151434b16b9763660705744891fA906F660EcC5)
  * UNI: [`0x8f187aA05619a017077f5308904739877ce9eA21`](https://uniscan.xyz/address/0x8f187aA05619a017077f5308904739877ce9eA21)
  * WBTC: [`0x0555e30da8f98308edb960aa94c0db47230d2b9c`](https://uniscan.xyz/address/0x0555e30da8f98308edb960aa94c0db47230d2b9c)
  * WETH: [`0x4200000000000000000000000000000000000006`](https://uniscan.xyz/address/0x4200000000000000000000000000000000000006)
  * weETH: [`0x7DCC39B4d1C53CB31e1aBc0e358b43987FEF80f7`](https://uniscan.xyz/address/0x7DCC39B4d1C53CB31e1aBc0e358b43987FEF80f7)
  * wstETH: [`0xc02fE7317D4eb8753a02c35fe019786854A92001`](https://uniscan.xyz/address/0xc02fE7317D4eb8753a02c35fe019786854A92001)
* Markets:
  * vUSDC\_Core: [`0xB953f92B9f759d97d2F2Dec10A8A3cf75fcE3A95`](https://uniscan.xyz/address/0xB953f92B9f759d97d2F2Dec10A8A3cf75fcE3A95)
  * vUSD₮0\_Core: [`0xDa7Ce7Ba016d266645712e2e4Ebc6cC75eA8E4CD`](https://uniscan.xyz/address/0xDa7Ce7Ba016d266645712e2e4Ebc6cC75eA8E4CD)
  * vUNI\_Core: [`0x67716D6Bf76170Af816F5735e14c4d44D0B05eD2`](https://uniscan.xyz/address/0x67716D6Bf76170Af816F5735e14c4d44D0B05eD2)
  * vWBTC\_Core: [`0x68e2A6F7257FAc2F5a557b9E83E1fE6D5B408CE5`](https://uniscan.xyz/address/0x68e2A6F7257FAc2F5a557b9E83E1fE6D5B408CE5)
  * vWETH\_Core: [`0xc219BC179C7cDb37eACB03f993f9fDc2495e3374`](https://uniscan.xyz/address/0xc219BC179C7cDb37eACB03f993f9fDc2495e3374)
  * vweETH\_Core: [`0x0170398083eb0D0387709523baFCA6426146C218`](https://uniscan.xyz/address/0x0170398083eb0D0387709523baFCA6426146C218)
  * vwstETH\_Core: [`0xbEC19Bef402C697a7be315d3e59E5F65b89Fa1BB`](https://uniscan.xyz/address/0xbEC19Bef402C697a7be315d3e59E5F65b89Fa1BB)

## BNB Chain Testnet (Test-only)

* PoolRegistry: [`0xC85491616Fa949E048F3aAc39fbf5b0703800667`](https://testnet.bscscan.com/address/0xC85491616Fa949E048F3aAc39fbf5b0703800667)
* PoolLens: [`0xD9142f79C3aDF8A5B86594Bd012d828e5B39bB78`](https://testnet.bscscan.com/address/0xD9142f79C3aDF8A5B86594Bd012d828e5B39bB78)
* DefaultProxyAdmin: [`0x7877ffd62649b6a1557b55d4c20fcbab17344c91`](https://testnet.bscscan.com/address/0x7877ffd62649b6a1557b55d4c20fcbab17344c91)
* Comptroller Beacon: [`0xdDDD7725C073105fB2AbfCbdeC16708fC4c24B74`](https://testnet.bscscan.com/address/0xdDDD7725C073105fB2AbfCbdeC16708fC4c24B74)
* VToken Beacon: [`0xBF85A90673E61956f8c79b9150BAB7893b791bDd`](https://testnet.bscscan.com/address/0xBF85A90673E61956f8c79b9150BAB7893b791bDd)

### Core Pool

* Comptroller: [`0x94d1820b2D1c7c7452A163983Dc888CEC546b77D`](https://testnet.bscscan.com/address/0x94d1820b2D1c7c7452A163983Dc888CEC546b77D)
* Comptroller Lens: [`0x671c262a4FA3A408C303279600D664f91bf57Fd2`](https://testnet.bscscan.com/address/0x671c262a4FA3A408C303279600D664f91bf57Fd2)
* Venus Lens: [`0x01c4Ef2dD3327eee5F8dd29D825aDe730f225680`](https://testnet.bscscan.com/address/0x01c4Ef2dD3327eee5F8dd29D825aDe730f225680)
* SwapRouter: [`0xd3F226acA3210990DBA3f410b74E36b08F31FCf2`](https://testnet.bscscan.com/address/0xd3F226acA3210990DBA3f410b74E36b08F31FCf2)
* SwapRouterCorePool: [`0x83edf1deE1B730b7e8e13C00ba76027D63a51ac0`](https://testnet.bscscan.com/address/0x83edf1deE1B730b7e8e13C00ba76027D63a51ac0)
* NativeTokenGateway: [`0xF34AAfc540Adc827A84736553BD29DE87a117558`](https://testnet.bscscan.com/address/0xF34AAfc540Adc827A84736553BD29DE87a117558)
* Underlying tokens:
  * AAVE: [`0x4B7268FC7C727B88c5Fc127D41b491BfAe63e144`](https://testnet.bscscan.com/address/0x4B7268FC7C727B88c5Fc127D41b491BfAe63e144)
  * ADA: [`0xcD34BC54106bd45A04Ed99EBcC2A6a3e70d7210F`](https://testnet.bscscan.com/address/0xcD34BC54106bd45A04Ed99EBcC2A6a3e70d7210F)
  * asBNB: [`0xc625f060ad25f4A6c2d9eBF30C133dB61B7AF072`](https://testnet.bscscan.com/address/0xc625f060ad25f4A6c2d9eBF30C133dB61B7AF072)
  * BTCB: [`0xA808e341e8e723DC6BA0Bb5204Bafc2330d7B8e4`](https://testnet.bscscan.com/address/0xA808e341e8e723DC6BA0Bb5204Bafc2330d7B8e4)
  * BUSD: [`0x8301F2213c0eeD49a7E28Ae4c3e91722919B8B47`](https://testnet.bscscan.com/address/0x8301F2213c0eeD49a7E28Ae4c3e91722919B8B47)
  * CAKE: [`0xe8bd7cCC165FAEb9b81569B05424771B9A20cbEF`](https://testnet.bscscan.com/address/0xe8bd7cCC165FAEb9b81569B05424771B9A20cbEF)
  * DOGE: [`0x67D262CE2b8b846d9B94060BC04DC40a83F0e25B`](https://testnet.bscscan.com/address/0x67D262CE2b8b846d9B94060BC04DC40a83F0e25B)
  * ETH: [`0x98f7A83361F7Ac8765CcEBAB1425da6b341958a7`](https://testnet.bscscan.com/address/0x98f7A83361F7Ac8765CcEBAB1425da6b341958a7)
  * FDUSD: [`0xcF27439fA231af9931ee40c4f27Bb77B83826F3C`](https://testnet.bscscan.com/address/0xcF27439fA231af9931ee40c4f27Bb77B83826F3C)
  * lisUSD: [`0xe73774DfCD551BF75650772dC2cC56a2B6323453`](https://testnet.bscscan.com/address/0xe73774DfCD551BF75650772dC2cC56a2B6323453)
  * LTC: [`0x969F147B6b8D81f86175de33206A4FD43dF17913`](https://testnet.bscscan.com/address/0x969F147B6b8D81f86175de33206A4FD43dF17913)
  * MATIC: [`0xcfeb0103d4BEfa041EA4c2dACce7B3E83E1aE7E3`](https://testnet.bscscan.com/address/0xcfeb0103d4BEfa041EA4c2dACce7B3E83E1aE7E3)
  * PT-sUSDE-26JUN2025: [`0x95e58161BA2423c3034658d957F3f5b94DeAbf81`](https://testnet.bscscan.com/address/0x95e58161BA2423c3034658d957F3f5b94DeAbf81)
  * PT-USDe-30OCT2025: [`0x0c98334aCF440b9936D9cc1d99dc1A77bf26a93B`](https://testnet.bscscan.com/address/0x0c98334aCF440b9936D9cc1d99dc1A77bf26a93B)
  * PT-clisBNB-25JUN2026: [`0x60825e8eBbed5C32c1DAA7eA68ceCA70BEA65040`](https://testnet.bscscan.com/address/0x60825e8eBbed5C32c1DAA7eA68ceCA70BEA65040)
  * SKHYB: [`0xb52DE23C6D4be6Bb3E87fF64527E856Ab346FDf2`](https://testnet.bscscan.com/address/0xb52DE23C6D4be6Bb3E87fF64527E856Ab346FDf2)
  * slisBNB: [`0xd2aF6A916Bc77764dc63742BC30f71AF4cF423F4`](https://testnet.bscscan.com/address/0xd2aF6A916Bc77764dc63742BC30f71AF4cF423F4)
  * SOL: [`0xC337Dd0390FdFD0Ee5D2b682E425986EDD7b59da`](https://testnet.bscscan.com/address/0xC337Dd0390FdFD0Ee5D2b682E425986EDD7b59da)
  * SolvBTC: [`0x6855E14A6df91b8E4D55163d068E9ef2530fd4CE`](https://testnet.bscscan.com/address/0x6855E14A6df91b8E4D55163d068E9ef2530fd4CE)
  * sUSDe: [`0xcFec590e417Abb378cfEfE6296829E35fa25cEbd`](https://testnet.bscscan.com/address/0xcFec590e417Abb378cfEfE6296829E35fa25cEbd)
  * SXP: [`0x75107940Cf1121232C0559c747A986DEfbc69DA9`](https://testnet.bscscan.com/address/0x75107940Cf1121232C0559c747A986DEfbc69DA9)
  * THE: [`0x952653d23cB9bef19E442D2BF8fBc8843A968052`](https://testnet.bscscan.com/address/0x952653d23cB9bef19E442D2BF8fBc8843A968052)
  * TRX: [`0x7D21841DC10BA1C5797951EFc62fADBBDD06704B`](https://testnet.bscscan.com/address/0x7D21841DC10BA1C5797951EFc62fADBBDD06704B)
  * TRXOLD: [`0x19E7215abF8B2716EE807c9f4b83Af0e7f92653F`](https://testnet.bscscan.com/address/0x19E7215abF8B2716EE807c9f4b83Af0e7f92653F)
  * TUSD: [`0xB32171ecD878607FFc4F8FC0bCcE6852BB3149E0`](https://testnet.bscscan.com/address/0xB32171ecD878607FFc4F8FC0bCcE6852BB3149E0)
  * TUSDOLD: [`0xFeC3A63401Eb9C1476200d7C32c4009Be0154169`](https://testnet.bscscan.com/address/0xFeC3A63401Eb9C1476200d7C32c4009Be0154169)
  * TWT: [`0xb99c6b26fdf3678c6e2aff8466e3625a0e7182f8`](https://testnet.bscscan.com/address/0xb99c6b26fdf3678c6e2aff8466e3625a0e7182f8)
  * UNI: [`0x8D2f061C75780d8D91c10A7230B907411aCBC8fC`](https://testnet.bscscan.com/address/0x8D2f061C75780d8D91c10A7230B907411aCBC8fC)
  * USDC: [`0x16227D60f7a0e586C66B005219dfc887D13C9531`](https://testnet.bscscan.com/address/0x16227D60f7a0e586C66B005219dfc887D13C9531)
  * USDe: [`0x986C30591f5aAb401ea3aa63aFA595608721B1B9`](https://testnet.bscscan.com/address/0x986C30591f5aAb401ea3aa63aFA595608721B1B9)
  * USDF: [`0xC7a2b79432Fd3e3d5bd2d96A456c734AB93A0484`](https://testnet.bscscan.com/address/0xC7a2b79432Fd3e3d5bd2d96A456c734AB93A0484)
  * USDT: [`0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c`](https://testnet.bscscan.com/address/0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c)
  * USD1: [`0x7792af341a10ccc4B1CDd7B317F0460a37346a0A`](https://testnet.bscscan.com/address/0x7792af341a10ccc4B1CDd7B317F0460a37346a0A)
  * U: [`0x180Bc1a9843A65D4116e44886FD3558515a56A49`](https://testnet.bscscan.com/address/0x180Bc1a9843A65D4116e44886FD3558515a56A49)
  * VAI: [`0x5fFbE5302BadED40941A403228E6AD03f93752d9`](https://testnet.bscscan.com/address/0x5fFbE5302BadED40941A403228E6AD03f93752d9)
  * vSHARE: [`0x7cE6ADF754D0eC81A6CF8ACd9C7454F45077dc61`](https://testnet.bscscan.com/address/0x7cE6ADF754D0eC81A6CF8ACd9C7454F45077dc61)
  * WBETH: [`0xf9F98365566F4D55234f24b99caA1AfBE6428D44`](https://testnet.bscscan.com/address/0xf9F98365566F4D55234f24b99caA1AfBE6428D44)
  * WBNB: [`0xae13d989daC2f0dEbFf460aC112a837C89BAa7cd`](https://testnet.bscscan.com/address/0xae13d989daC2f0dEbFf460aC112a837C89BAa7cd)
  * XRP: [`0x3022A32fdAdB4f02281E8Fab33e0A6811237aab0`](https://testnet.bscscan.com/address/0x3022A32fdAdB4f02281E8Fab33e0A6811237aab0)
  * xSolvBTC: [`0x3ea87323806586A0282b50377e0FEa76070F532B`](https://testnet.bscscan.com/address/0x3ea87323806586A0282b50377e0FEa76070F532B)
  * XVS: [`0xB9e0E753630434d7863528cc73CB7AC638a7c8ff`](https://testnet.bscscan.com/address/0xB9e0E753630434d7863528cc73CB7AC638a7c8ff)
  * UST: [`0x5A79efD958432E72211ee73D5DDFa9bc8f248b5F`](https://testnet.bscscan.com/address/0x5A79efD958432E72211ee73D5DDFa9bc8f248b5F)
  * LUNA: [`0xf36160EC62E3B191EA375dadfe465E8Fa1F8CabB`](https://testnet.bscscan.com/address/0xf36160EC62E3B191EA375dadfe465E8Fa1F8CabB)
  * wBETH: [`0x9c37E59Ba22c4320547F00D4f1857AF1abd1Dd6f`](https://testnet.bscscan.com/address/0x9c37E59Ba22c4320547F00D4f1857AF1abd1Dd6f)
  * XAUM: [`0xd2e2575c24302C82d38A9079c85722e0D0C0D2cD`](https://testnet.bscscan.com/address/0xd2e2575c24302C82d38A9079c85722e0D0C0D2cD)
  * TSLAB: [`0x10d63B1203E5A0719AbbE927C8BFc87135b2F129`](https://testnet.bscscan.com/address/0x10d63B1203E5A0719AbbE927C8BFc87135b2F129)
  * NVDAB: [`0x8A7d8589A597619A7842d3BC284b9a5a276FaE56`](https://testnet.bscscan.com/address/0x8A7d8589A597619A7842d3BC284b9a5a276FaE56)
  * SPCXB: [`0x6D9e91cB766259af42619c14c994E694E57e6E85`](https://testnet.bscscan.com/address/0x6D9e91cB766259af42619c14c994E694E57e6E85)
  * vhTUSD: [`0x1fdD7eAFC771DA154B67Ca372FB80Ff78D7774D2`](https://testnet.bscscan.com/address/0x1fdD7eAFC771DA154B67Ca372FB80Ff78D7774D2)
* Markets:
  * vAAVE: [`0x714db6c38A17883964B68a07d56cE331501d9eb6`](https://testnet.bscscan.com/address/0x714db6c38A17883964B68a07d56cE331501d9eb6)
  * vADA: [`0x37C28DE42bA3d22217995D146FC684B2326Ede64`](https://testnet.bscscan.com/address/0x37C28DE42bA3d22217995D146FC684B2326Ede64)
  * vasBNB: [`0x73F506Aefd5e169D48Ea21A373B9B0a200E37585`](https://testnet.bscscan.com/address/0x73F506Aefd5e169D48Ea21A373B9B0a200E37585)
  * vBNB: [`0x2E7222e51c0f6e98610A1543Aa3836E092CDe62c`](https://testnet.bscscan.com/address/0x2E7222e51c0f6e98610A1543Aa3836E092CDe62c)
  * vBTC: [`0xb6e9322C49FD75a367Fcb17B0Fcd62C5070EbCBe`](https://testnet.bscscan.com/address/0xb6e9322C49FD75a367Fcb17B0Fcd62C5070EbCBe)
  * vBUSD: [`0x08e0A5575De71037aE36AbfAfb516595fE68e5e4`](https://testnet.bscscan.com/address/0x08e0A5575De71037aE36AbfAfb516595fE68e5e4)
  * vCAKE: [`0xeDaC03D29ff74b5fDc0CC936F6288312e1459BC6`](https://testnet.bscscan.com/address/0xeDaC03D29ff74b5fDc0CC936F6288312e1459BC6)
  * vDOGE: [`0xF912d3001CAf6DC4ADD366A62Cc9115B4303c9A9`](https://testnet.bscscan.com/address/0xF912d3001CAf6DC4ADD366A62Cc9115B4303c9A9)
  * vETH: [`0x162D005F0Fff510E54958Cfc5CF32A3180A84aab`](https://testnet.bscscan.com/address/0x162D005F0Fff510E54958Cfc5CF32A3180A84aab)
  * vFDUSD: [`0xF06e662a00796c122AaAE935EC4F0Be3F74f5636`](https://testnet.bscscan.com/address/0xF06e662a00796c122AaAE935EC4F0Be3F74f5636)
  * vlisUSD: [`0x9447b1D4Bd192f25416B6aCc3B7f06be2f7D6309`](https://testnet.bscscan.com/address/0x9447b1D4Bd192f25416B6aCc3B7f06be2f7D6309)
  * vLTC: [`0xAfc13BC065ABeE838540823431055D2ea52eBA52`](https://testnet.bscscan.com/address/0xAfc13BC065ABeE838540823431055D2ea52eBA52)
  * vMATIC: [`0x3619bdDc61189F33365CC572DF3a68FB3b316516`](https://testnet.bscscan.com/address/0x3619bdDc61189F33365CC572DF3a68FB3b316516)
  * vPT-sUSDE-26JUN2025: [`0x90535B06ddB00453a5e5f2bC094d498F1cc86032`](https://testnet.bscscan.com/address/0x90535B06ddB00453a5e5f2bC094d498F1cc86032)
  * vPT-USDe-30OCT2025: [`0x86a94290f2B8295daA3e53bA1286f2Ff21199143`](https://testnet.bscscan.com/address/0x86a94290f2B8295daA3e53bA1286f2Ff21199143)
  * vPT-clisBNB-25JUN2026: [`0xCd5A0037ebfC4a22A755923bB5C983947FaBdCe7`](https://testnet.bscscan.com/address/0xCd5A0037ebfC4a22A755923bB5C983947FaBdCe7)
  * vSKHYB: [`0x101843eAbA6b98fbF4bba078b86EFdE62DF0fc16`](https://testnet.bscscan.com/address/0x101843eAbA6b98fbF4bba078b86EFdE62DF0fc16)
  * vslisBNB: [`0xaB5504A3cde0d8253E8F981D663c7Ff7128B3e56`](https://testnet.bscscan.com/address/0xaB5504A3cde0d8253E8F981D663c7Ff7128B3e56)
  * vSOL: [`0xbd9EB061444665Df7282Ec0888b72D60aC41Eb8C`](https://testnet.bscscan.com/address/0xbd9EB061444665Df7282Ec0888b72D60aC41Eb8C)
  * vSolvBTC: [`0xA38110ae4451A86ab754695057d5B5a9BEAd0387`](https://testnet.bscscan.com/address/0xA38110ae4451A86ab754695057d5B5a9BEAd0387)
  * vsUSDe: [`0x8c8A1a0b6e1cb8058037F7bF24de6b79Aca5B7B0`](https://testnet.bscscan.com/address/0x8c8A1a0b6e1cb8058037F7bF24de6b79Aca5B7B0)
  * vSXP: [`0x74469281310195A04840Daf6EdF576F559a3dE80`](https://testnet.bscscan.com/address/0x74469281310195A04840Daf6EdF576F559a3dE80)
  * vTHE: [`0x39A239F5117BFaC7a1b0b3A517c454113323451d`](https://testnet.bscscan.com/address/0x39A239F5117BFaC7a1b0b3A517c454113323451d)
  * vTRX: [`0x6AF3Fdb3282c5bb6926269Db10837fa8Aec67C04`](https://testnet.bscscan.com/address/0x6AF3Fdb3282c5bb6926269Db10837fa8Aec67C04)
  * vTRXOLD: [`0x369Fea97f6fB7510755DCA389088d9E2e2819278`](https://testnet.bscscan.com/address/0x369Fea97f6fB7510755DCA389088d9E2e2819278)
  * vTUSD: [`0xEFAACF73CE2D38ED40991f29E72B12C74bd4cf23`](https://testnet.bscscan.com/address/0xEFAACF73CE2D38ED40991f29E72B12C74bd4cf23)
  * vTUSDOLD: [`0x3A00d9B02781f47d033BAd62edc55fBF8D083Fb0`](https://testnet.bscscan.com/address/0x3A00d9B02781f47d033BAd62edc55fBF8D083Fb0)
  * vTWT: [`0x95DaED37fdD3F557b3A5cCEb7D50Be65b36721DF`](https://testnet.bscscan.com/address/0x95DaED37fdD3F557b3A5cCEb7D50Be65b36721DF)
  * vUNI: [`0x171B468b52d7027F12cEF90cd065d6776a25E24e`](https://testnet.bscscan.com/address/0x171B468b52d7027F12cEF90cd065d6776a25E24e)
  * vUSDC: [`0xD5C4C2e2facBEB59D0216D0595d63FcDc6F9A1a7`](https://testnet.bscscan.com/address/0xD5C4C2e2facBEB59D0216D0595d63FcDc6F9A1a7)
  * vUSDe: [`0x86f8DfB7CA84455174EE9C3edd94867b51Da46BD`](https://testnet.bscscan.com/address/0x86f8DfB7CA84455174EE9C3edd94867b51Da46BD)
  * vUSDF: [`0x140d5Da2cE9fb9A8725cabdDB2Fe8ea831342C78`](https://testnet.bscscan.com/address/0x140d5Da2cE9fb9A8725cabdDB2Fe8ea831342C78)
  * vUSDT: [`0xb7526572FFE56AB9D7489838Bf2E18e3323b441A`](https://testnet.bscscan.com/address/0xb7526572FFE56AB9D7489838Bf2E18e3323b441A)
  * vUSD1: [`0x519e61D2CDA04184FB086bbD2322C1bfEa0917Cf`](https://testnet.bscscan.com/address/0x519e61D2CDA04184FB086bbD2322C1bfEa0917Cf)
  * vU: [`0x93969F17d4c1C7B22000eA26D5C2766E0f616D90`](https://testnet.bscscan.com/address/0x93969F17d4c1C7B22000eA26D5C2766E0f616D90)
  * vvSHARE: [`0xb846eEbaC8b014296709dc660Bfcb6ea182718e8`](https://testnet.bscscan.com/address/0xb846eEbaC8b014296709dc660Bfcb6ea182718e8)
  * vWBETH: [`0x35566ED3AF9E537Be487C98b1811cDf95ad0C32b`](https://testnet.bscscan.com/address/0x35566ED3AF9E537Be487C98b1811cDf95ad0C32b)
  * vWBNB: [`0xd9E77847ec815E56ae2B9E69596C69b6972b0B1C`](https://testnet.bscscan.com/address/0xd9E77847ec815E56ae2B9E69596C69b6972b0B1C)
  * vXRP: [`0x488aB2826a154da01CC4CC16A8C83d4720D3cA2C`](https://testnet.bscscan.com/address/0x488aB2826a154da01CC4CC16A8C83d4720D3cA2C)
  * vxSolvBTC: [`0x97cB97B05697c377C0bd09feDce67DBd86B7aB1e`](https://testnet.bscscan.com/address/0x97cB97B05697c377C0bd09feDce67DBd86B7aB1e)
  * vXVS: [`0x6d6F697e34145Bb95c54E77482d97cc261Dc237E`](https://testnet.bscscan.com/address/0x6d6F697e34145Bb95c54E77482d97cc261Dc237E)
  * vUST: [`0xF206af85BC2761c4F876d27Bd474681CfB335EfA`](https://testnet.bscscan.com/address/0xF206af85BC2761c4F876d27Bd474681CfB335EfA)
  * vLUNA: [`0x9C3015191d39cF1930F92EB7e7BCbd020bCA286a`](https://testnet.bscscan.com/address/0x9C3015191d39cF1930F92EB7e7BCbd020bCA286a)
  * vXAUM: [`0xc93CBF6CA7F3124737F2f4daDa8dBBC7be56d125`](https://testnet.bscscan.com/address/0xc93CBF6CA7F3124737F2f4daDa8dBBC7be56d125)
  * vTSLAB: [`0x3Ed56f6937fc8549f9325405d1e8E650739647Fa`](https://testnet.bscscan.com/address/0x3Ed56f6937fc8549f9325405d1e8E650739647Fa)
  * vNVDAB: [`0x9e1ECb2671AfabE9eaAA2e74Cb2318a9b6A2Eb5d`](https://testnet.bscscan.com/address/0x9e1ECb2671AfabE9eaAA2e74Cb2318a9b6A2Eb5d)
  * vSPCXB: [`0x05B2EC5B7437FB188175bf440e3EB36af79fe319`](https://testnet.bscscan.com/address/0x05B2EC5B7437FB188175bf440e3EB36af79fe319)
  * vvhTUSD: [`0xc9cc8D6F8dE76943B8f34C8aA730A0e892322f28`](https://testnet.bscscan.com/address/0xc9cc8D6F8dE76943B8f34C8aA730A0e892322f28)
  * vvhTUSD: [`0xa7CB7C1cf9C31fC077Fd7c6dEa30119Bec796f1D`](https://testnet.bscscan.com/address/0xa7CB7C1cf9C31fC077Fd7c6dEa30119Bec796f1D)

### BTC Pool

* Comptroller: [`0xfE87008bf29DeCACC09a75FaAc2d128367D46e7a`](https://testnet.bscscan.com/address/0xfE87008bf29DeCACC09a75FaAc2d128367D46e7a)
* SwapRouter: [`0x98C108285E389A5a12EdDa585b70b30C786AFb86`](https://testnet.bscscan.com/address/0x98C108285E389A5a12EdDa585b70b30C786AFb86)
* Underlying tokens:
  * BTCB: [`0xA808e341e8e723DC6BA0Bb5204Bafc2330d7B8e4`](https://testnet.bscscan.com/address/0xA808e341e8e723DC6BA0Bb5204Bafc2330d7B8e4)
  * PT-SolvBTC-27MAR2025.BBN: [`0x964Ea3dC70Ee5b35Ea881cf8416B7a5F50E13f56`](https://testnet.bscscan.com/address/0x964Ea3dC70Ee5b35Ea881cf8416B7a5F50E13f56)
* Markets:
  * vBTCB\_BTC: [`0x138500e8502f32f004F79507143E4FaaCA03E26d`](https://testnet.bscscan.com/address/0x138500e8502f32f004F79507143E4FaaCA03E26d)
  * vPT-SolvBTC.BBN-27MAR2025\_BTC: [`0xf3bF150A7D3d42E8C712e2461102593Dc50266Bb`](https://testnet.bscscan.com/address/0xf3bF150A7D3d42E8C712e2461102593Dc50266Bb)

### DeFi Pool

* Comptroller: [`0x23a73971A6B9f6580c048B9CB188869B2A2aA2aD`](https://testnet.bscscan.com/address/0x23a73971A6B9f6580c048B9CB188869B2A2aA2aD)
* SwapRouter: [`0x89Bc8dFe0Af08b60ec285071d133FCdfa9B3C08e`](https://testnet.bscscan.com/address/0x89Bc8dFe0Af08b60ec285071d133FCdfa9B3C08e)
* Underlying tokens:
  * ankrBNB: [`0x5269b7558D3d5E113010Ef1cFF0901c367849CC9`](https://testnet.bscscan.com/address/0x5269b7558D3d5E113010Ef1cFF0901c367849CC9)
  * BSW: [`0x7FCC76fc1F573d8Eb445c236Cc282246bC562bCE`](https://testnet.bscscan.com/address/0x7FCC76fc1F573d8Eb445c236Cc282246bC562bCE)
  * ALPACA: [`0x6923189d91fdF62dBAe623a55273F1d20306D9f2`](https://testnet.bscscan.com/address/0x6923189d91fdF62dBAe623a55273F1d20306D9f2)
  * USDT: [`0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c`](https://testnet.bscscan.com/address/0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c)
  * USDD: [`0x2E2466e22FcbE0732Be385ee2FBb9C59a1098382`](https://testnet.bscscan.com/address/0x2E2466e22FcbE0732Be385ee2FBb9C59a1098382)
  * ANKR: [`0xe4a90EB942CF2DA7238e8F6cC9EF510c49FC8B4B`](https://testnet.bscscan.com/address/0xe4a90EB942CF2DA7238e8F6cC9EF510c49FC8B4B)
  * TWT: [`0xb99C6B26Fdf3678c6e2aff8466E3625a0e7182f8`](https://testnet.bscscan.com/address/0xb99C6B26Fdf3678c6e2aff8466E3625a0e7182f8)
  * PLANET: [`0x52b4E1A2ba407813F829B4b3943A1e57768669A9`](https://testnet.bscscan.com/address/0x52b4E1A2ba407813F829B4b3943A1e57768669A9)
* Markets:
  * vALPACA\_DeFi: [`0xb7caC5Ef82cb7f9197ee184779bdc52c5490C02a`](https://testnet.bscscan.com/address/0xb7caC5Ef82cb7f9197ee184779bdc52c5490C02a)
  * vANKR\_DeFi: [`0xb677e080148368EeeE70fA3865d07E92c6500174`](https://testnet.bscscan.com/address/0xb677e080148368EeeE70fA3865d07E92c6500174)
  * vankrBNB\_DeFi: [`0xe507B30C41E9e375BCe05197c1e09fc9ee40c0f6`](https://testnet.bscscan.com/address/0xe507B30C41E9e375BCe05197c1e09fc9ee40c0f6)
  * vBSW\_DeFi: [`0x5e68913fbbfb91af30366ab1B21324410b49a308`](https://testnet.bscscan.com/address/0x5e68913fbbfb91af30366ab1B21324410b49a308)
  * vPLANET\_DeFi: [`0xe237aA131E7B004aC88CB808Fa56AF3dc4C408f1`](https://testnet.bscscan.com/address/0xe237aA131E7B004aC88CB808Fa56AF3dc4C408f1)
  * vTWT\_DeFi: [`0x4C94e67d239aD585275Fdd3246Ab82c8a2668564`](https://testnet.bscscan.com/address/0x4C94e67d239aD585275Fdd3246Ab82c8a2668564)
  * vUSDD\_DeFi: [`0xa109DE0abaeefC521Ec29D89eA42E64F37A6882E`](https://testnet.bscscan.com/address/0xa109DE0abaeefC521Ec29D89eA42E64F37A6882E)
  * vUSDT\_DeFi: [`0x80CC30811e362aC9aB857C3d7875CbcCc0b65750`](https://testnet.bscscan.com/address/0x80CC30811e362aC9aB857C3d7875CbcCc0b65750)

### GameFi Pool

* Comptroller: [`0x1F4f0989C51f12DAcacD4025018176711f3Bf289`](https://testnet.bscscan.com/address/0x1F4f0989C51f12DAcacD4025018176711f3Bf289)
* SwapRouter: [`0x5D254Bc7c7f2670395B9E0716C21249083D41a4f`](https://testnet.bscscan.com/address/0x5D254Bc7c7f2670395B9E0716C21249083D41a4f)
* Underlying tokens:
  * RACA: [`0xD60cC803d888A3e743F21D0bdE4bF2cAfdEA1F26`](https://testnet.bscscan.com/address/0xD60cC803d888A3e743F21D0bdE4bF2cAfdEA1F26)
  * FLOKI: [`0xb22cF15FBc089d470f8e532aeAd2baB76bE87c88`](https://testnet.bscscan.com/address/0xb22cF15FBc089d470f8e532aeAd2baB76bE87c88)
  * USDT: [`0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c`](https://testnet.bscscan.com/address/0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c)
  * USDD: [`0x2E2466e22FcbE0732Be385ee2FBb9C59a1098382`](https://testnet.bscscan.com/address/0x2E2466e22FcbE0732Be385ee2FBb9C59a1098382)
* Markets:
  * vFLOKI\_GameFi: [`0xef470AbC365F88e4582D8027172a392C473A5B53`](https://testnet.bscscan.com/address/0xef470AbC365F88e4582D8027172a392C473A5B53)
  * vRACA\_GameFi: [`0x1958035231E125830bA5d17D168cEa07Bb42184a`](https://testnet.bscscan.com/address/0x1958035231E125830bA5d17D168cEa07Bb42184a)
  * vUSDD\_GameFi: [`0xdeDf3B2bcF25d0023115fd71a0F8221C91C92B1a`](https://testnet.bscscan.com/address/0xdeDf3B2bcF25d0023115fd71a0F8221C91C92B1a)
  * vUSDT\_GameFi: [`0x0bFE4e0B8A2a096A27e5B18b078d25be57C08634`](https://testnet.bscscan.com/address/0x0bFE4e0B8A2a096A27e5B18b078d25be57C08634)

### Liquid Staked BNB Pool

* Comptroller: [`0x596B11acAACF03217287939f88d63b51d3771704`](https://testnet.bscscan.com/address/0x596B11acAACF03217287939f88d63b51d3771704)
* SwapRouter: [`0xb16792E90d6478DaBbd0144e13f41CeA21ACE116`](https://testnet.bscscan.com/address/0xb16792E90d6478DaBbd0144e13f41CeA21ACE116)
* NativeTokenGateway: [`0xCf4C75398DaD73f16c762026144a1496f6869CD1`](https://testnet.bscscan.com/address/0xCf4C75398DaD73f16c762026144a1496f6869CD1)
* Underlying tokens:
  * ankrBNB: [`0x5269b7558D3d5E113010Ef1cFF0901c367849CC9`](https://testnet.bscscan.com/address/0x5269b7558D3d5E113010Ef1cFF0901c367849CC9)
  * BNBx: [`0x327d6E6FAC0228070884e913263CFF9eFed4a2C8`](https://testnet.bscscan.com/address/0x327d6E6FAC0228070884e913263CFF9eFed4a2C8)
  * stkBNB: [`0x2999C176eBf66ecda3a646E70CeB5FF4d5fCFb8C`](https://testnet.bscscan.com/address/0x2999C176eBf66ecda3a646E70CeB5FF4d5fCFb8C)
  * WBNB: [`0xae13d989daC2f0dEbFf460aC112a837C89BAa7cd`](https://testnet.bscscan.com/address/0xae13d989daC2f0dEbFf460aC112a837C89BAa7cd)
  * USDT: [`0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c`](https://testnet.bscscan.com/address/0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c)
  * USDD: [`0x2E2466e22FcbE0732Be385ee2FBb9C59a1098382`](https://testnet.bscscan.com/address/0x2E2466e22FcbE0732Be385ee2FBb9C59a1098382)
  * SnBNB: [`0xd2aF6A916Bc77764dc63742BC30f71AF4cF423F4`](https://testnet.bscscan.com/address/0xd2aF6A916Bc77764dc63742BC30f71AF4cF423F4)
  * PT-clisBNB-24APR2025: [`0x14AECeEc177085fd09EA07348B4E1F7Fcc030fA1`](https://testnet.bscscan.com/address/0x14AECeEc177085fd09EA07348B4E1F7Fcc030fA1)
  * asBNB: [`0xc625f060ad25f4A6c2d9eBF30C133dB61B7AF072`](https://testnet.bscscan.com/address/0xc625f060ad25f4A6c2d9eBF30C133dB61B7AF072)
* Markets:
  * vankrBNB\_LiquidStakedBNB: [`0x57a664Dd7f1dE19545fEE9c86C949e3BF43d6D47`](https://testnet.bscscan.com/address/0x57a664Dd7f1dE19545fEE9c86C949e3BF43d6D47)
  * vasBNB\_LiquidStakedBNB: [`0xc9D979AA6F3bE732A53a27188D74e929FD107187`](https://testnet.bscscan.com/address/0xc9D979AA6F3bE732A53a27188D74e929FD107187)
  * vBNBx\_LiquidStakedBNB: [`0x644A149853E5507AdF3e682218b8AC86cdD62951`](https://testnet.bscscan.com/address/0x644A149853E5507AdF3e682218b8AC86cdD62951)
  * vPT-clisBNB-24APR2025\_LiquidStakedBNB: [`0x7C4890D673985CE22A4D38761473f190e434c956`](https://testnet.bscscan.com/address/0x7C4890D673985CE22A4D38761473f190e434c956)
  * vslisBNB\_LiquidStakedBNB: [`0xeffE7874C345aE877c1D893cd5160DDD359b24dA`](https://testnet.bscscan.com/address/0xeffE7874C345aE877c1D893cd5160DDD359b24dA)
  * vstkBNB\_LiquidStakedBNB: [`0x75aa42c832a8911B77219DbeBABBB40040d16987`](https://testnet.bscscan.com/address/0x75aa42c832a8911B77219DbeBABBB40040d16987)
  * vWBNB\_LiquidStakedBNB: [`0x231dED0Dfc99634e52EE1a1329586bc970d773b3`](https://testnet.bscscan.com/address/0x231dED0Dfc99634e52EE1a1329586bc970d773b3)
  * vUSDT\_LiquidStakedBNB: [`0x2197d02cC9cd1ad51317A0a85A656a0c82383A7c`](https://testnet.bscscan.com/address/0x2197d02cC9cd1ad51317A0a85A656a0c82383A7c)
  * vUSDD\_LiquidStakedBNB: [`0xD5b20708d8f0FcA52cb609938D0594C4e32E5DaD`](https://testnet.bscscan.com/address/0xD5b20708d8f0FcA52cb609938D0594C4e32E5DaD)

### Liquid Staked ETH Pool

* Comptroller: [`0xC7859B809Ed5A2e98659ab5427D5B69e706aE26b`](https://testnet.bscscan.com/address/0xC7859B809Ed5A2e98659ab5427D5B69e706aE26b)
* SwapRouter: [`0x4A73EbD3dcA511CF3574768BD6184747342C23f2`](https://testnet.bscscan.com/address/0x4A73EbD3dcA511CF3574768BD6184747342C23f2)
* Underlying tokens:
  * ETH: [`0x98f7A83361F7Ac8765CcEBAB1425da6b341958a7`](https://testnet.bscscan.com/address/0x98f7A83361F7Ac8765CcEBAB1425da6b341958a7)
  * weETH: [`0x7df9372096c8ca2401f30B3dF931bEFF493f1FdC`](https://testnet.bscscan.com/address/0x7df9372096c8ca2401f30B3dF931bEFF493f1FdC)
  * wstETH: [`0x4349016259FCd8eE452f696b2a7beeE31667D129`](https://testnet.bscscan.com/address/0x4349016259FCd8eE452f696b2a7beeE31667D129)
* Markets:
  * vETH\_LiquidStakedETH: [`0x46D49adF48172d2e79d813A3f4F27aB61724B01e`](https://testnet.bscscan.com/address/0x46D49adF48172d2e79d813A3f4F27aB61724B01e)
  * vweETH\_LiquidStakedETH: [`0x4BD7EfB423f06fa033404FBd0935A2097918084d`](https://testnet.bscscan.com/address/0x4BD7EfB423f06fa033404FBd0935A2097918084d)
  * vwstETH\_LiquidStakedETH: [`0x16eb5Ce6d186B49709dD588518CD545985096Ff5`](https://testnet.bscscan.com/address/0x16eb5Ce6d186B49709dD588518CD545985096Ff5)

### Meme Pool

* Comptroller: [`0x92e8E3C202093A495e98C10f9fcaa5Abe288F74A`](https://testnet.bscscan.com/address/0x92e8E3C202093A495e98C10f9fcaa5Abe288F74A)
* SwapRouter: [`0x18995825f033F33fa30CF59c117aD21ff6BdB48c`](https://testnet.bscscan.com/address/0x18995825f033F33fa30CF59c117aD21ff6BdB48c)
* Underlying tokens:
  * BabyDoge: [`0x4FA37fFA9f36Ec0e0e685C06a7bF169bb50409ce`](https://testnet.bscscan.com/address/0x4FA37fFA9f36Ec0e0e685C06a7bF169bb50409ce)
  * USDT: [`0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c`](https://testnet.bscscan.com/address/0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c)
* Markets:
  * vBabyDoge\_Meme: [`0x73d2F6e0708599a4eA70F6A0c55A4C59196a101c`](https://testnet.bscscan.com/address/0x73d2F6e0708599a4eA70F6A0c55A4C59196a101c)
  * vUSDT\_Meme: [`0x3AF2bE7AbEF0f840b196D99d79F4B803a5dB14a1`](https://testnet.bscscan.com/address/0x3AF2bE7AbEF0f840b196D99d79F4B803a5dB14a1)

### Stablecoin Pool

* Comptroller:  [`0x10b57706AD2345e590c2eA4DC02faef0d9f5b08B`](https://testnet.bscscan.com/address/0x10b57706AD2345e590c2eA4DC02faef0d9f5b08B)
* SwapRouter: [`0x8Ff3c0a74b4CBD4dFA3A35Cca756490bE351F936`](https://testnet.bscscan.com/address/0x8Ff3c0a74b4CBD4dFA3A35Cca756490bE351F936)
* Underlying tokens:
  * HAY: [`0xe73774DfCD551BF75650772dC2cC56a2B6323453`](https://testnet.bscscan.com/address/0xe73774DfCD551BF75650772dC2cC56a2B6323453)
  * USDT: [`0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c`](https://testnet.bscscan.com/address/0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c)
  * USDD: [`0x2E2466e22FcbE0732Be385ee2FBb9C59a1098382`](https://testnet.bscscan.com/address/0x2E2466e22FcbE0732Be385ee2FBb9C59a1098382)
  * agEUR: [`0x63061de4A25f24279AAab80400040684F92Ee319`](https://testnet.bscscan.com/address/0x63061de4A25f24279AAab80400040684F92Ee319)
* Markets:
  * VToken lisUSD: [`0x170d3b2da05cc2124334240fB34ad1359e34C562`](https://testnet.bscscan.com/address/0x170d3b2da05cc2124334240fB34ad1359e34C562)
  * VToken vUSDD: [`0x899dDf81DfbbF5889a16D075c352F2b959Dd24A4`](https://testnet.bscscan.com/address/0x899dDf81DfbbF5889a16D075c352F2b959Dd24A4)
  * VToken vUSDT: [`0x3338988d0beb4419Acb8fE624218754053362D06`](https://testnet.bscscan.com/address/0x3338988d0beb4419Acb8fE624218754053362D06)
  * VToken vEURA: [`0x4E1D35166776825402d50AfE4286c500027211D1`](https://testnet.bscscan.com/address/0x4E1D35166776825402d50AfE4286c500027211D1)
* Rewards Distributors:
  * RewardsDistributor lisUSD: [`0xb0269d68CfdCc30Cb7Cd2E0b52b08Fa7Ffd3079b`](https://testnet.bscscan.com/address/0xb0269d68CfdCc30Cb7Cd2E0b52b08Fa7Ffd3079b)
  * RewardsDistributor lisUSD Implementation: [`0x69b26CCa98609156e98bb2973A80749D6dc24D38`](https://testnet.bscscan.com/address/0x69b26CCa98609156e98bb2973A80749D6dc24D38)

### Tron Pool

* Comptroller: [`0x11537D023f489E4EF0C7157cc729C7B69CbE0c97`](https://testnet.bscscan.com/address/0x11537D023f489E4EF0C7157cc729C7B69CbE0c97)
* SwapRouter: [`0x1D8cA5AFB88F07489786A3d2E0FF50F3F9314d97`](https://testnet.bscscan.com/address/0x1D8cA5AFB88F07489786A3d2E0FF50F3F9314d97)
* Underlying tokens:
  * BTT: [`0xE98344A7c691B200EF47c9b8829110087D832C64`](https://testnet.bscscan.com/address/0xE98344A7c691B200EF47c9b8829110087D832C64)
  * WIN: [`0x2E6Af3f3F059F43D764060968658c9F3c8f9479D`](https://testnet.bscscan.com/address/0x2E6Af3f3F059F43D764060968658c9F3c8f9479D)
  * TRX: [`0x7D21841DC10BA1C5797951EFc62fADBBDD06704B`](https://testnet.bscscan.com/address/0x7D21841DC10BA1C5797951EFc62fADBBDD06704B)
  * USDT: [`0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c`](https://testnet.bscscan.com/address/0xA11c8D9DC9b66E209Ef60F0C8D969D3CD988782c)
  * USDD: [`0x2E2466e22FcbE0732Be385ee2FBb9C59a1098382`](https://testnet.bscscan.com/address/0x2E2466e22FcbE0732Be385ee2FBb9C59a1098382)
* Markets:
  * vBTT\_Tron: [`0x47793540757c6E6D84155B33cd8D9535CFdb9334`](https://testnet.bscscan.com/address/0x47793540757c6E6D84155B33cd8D9535CFdb9334)
  * vTRX\_Tron: [`0x410286c43a525E1DCC7468a9B091C111C8324cd1`](https://testnet.bscscan.com/address/0x410286c43a525E1DCC7468a9B091C111C8324cd1)
  * vUSDD\_Tron: [`0xD804F74fe21290d213c46610ab171f7c2EeEBDE7`](https://testnet.bscscan.com/address/0xD804F74fe21290d213c46610ab171f7c2EeEBDE7)
  * vUSDT\_Tron: [`0x712774CBFFCBD60e9825871CcEFF2F917442b2c3`](https://testnet.bscscan.com/address/0x712774CBFFCBD60e9825871CcEFF2F917442b2c3)
  * vWIN\_Tron: [`0xEe543D5de2Dbb5b07675Fc72831A2f1812428393`](https://testnet.bscscan.com/address/0xEe543D5de2Dbb5b07675Fc72831A2f1812428393)

## Sepolia (Ethereum testnet; Test-only)

* PoolRegistry: [`0x758f5715d817e02857Ba40889251201A5aE3E186`](https://sepolia.etherscan.io/address/0x758f5715d817e02857Ba40889251201A5aE3E186)
* PoolLens: [`0x07C0Ce579fCf5641A3DF45663BCa58955d7a0a34`](https://sepolia.etherscan.io/address/0x07C0Ce579fCf5641A3DF45663BCa58955d7a0a34)
* DefaultProxyAdmin: [`0xe98a3110929c6650c73031756288Ec518f65e846`](https://sepolia.etherscan.io/address/0xe98a3110929c6650c73031756288Ec518f65e846)
* Comptroller Beacon: [`0x6cE54143a88CC22500D49D744fb6535D66a8294F`](https://sepolia.etherscan.io/address/0x6cE54143a88CC22500D49D744fb6535D66a8294F)
* VToken Beacon: [`0x0463a7E5221EAE1990cEddB51A5821a68cdA6008`](https://sepolia.etherscan.io/address/0x0463a7E5221EAE1990cEddB51A5821a68cdA6008)

### Core Pool

* Comptroller: [`0x7Aa39ab4BcA897F403425C9C6FDbd0f882Be0D70`](https://sepolia.etherscan.io/address/0x7Aa39ab4BcA897F403425C9C6FDbd0f882Be0D70)
* NativeTokenGateway: [`0xb8fD67f215117FADeF06447Af31590309750529D`](https://sepolia.etherscan.io/address/0xb8fD67f215117FADeF06447Af31590309750529D)
* Underlying tokens:
  * WBTC: [`0x92A2928f5634BEa89A195e7BeCF0f0FEEDAB885b`](https://sepolia.etherscan.io/address/0x92A2928f5634BEa89A195e7BeCF0f0FEEDAB885b)
  * WETH: [`0x7b79995e5f793A07Bc00c21412e50Ecae098E7f9`](https://sepolia.etherscan.io/address/0x7b79995e5f793A07Bc00c21412e50Ecae098E7f9)
  * USDC: [`0x772d68929655ce7234C8C94256526ddA66Ef641E`](https://sepolia.etherscan.io/address/0x772d68929655ce7234C8C94256526ddA66Ef641E)
  * USDT: [`0x8d412FD0bc5d826615065B931171Eed10F5AF266`](https://sepolia.etherscan.io/address/0x8d412FD0bc5d826615065B931171Eed10F5AF266)
  * crvUSD: [`0x36421d873abCa3E2bE6BB3c819C0CF26374F63b6`](https://sepolia.etherscan.io/address/0x36421d873abCa3E2bE6BB3c819C0CF26374F63b6)
  * CRV: [`0x2c78EF7eab67A6e0C9cAa6f2821929351bdDF3d3`](https://sepolia.etherscan.io/address/0x2c78EF7eab67A6e0C9cAa6f2821929351bdDF3d3)
  * DAI: [`0x75236711d42D0f7Ba91E03fdCe0C9377F5b76c07`](https://sepolia.etherscan.io/address/0x75236711d42D0f7Ba91E03fdCe0C9377F5b76c07)
  * TUSD: [`0x78b292069da1661b7C12B6E766cB506C220b987a`](https://sepolia.etherscan.io/address/0x78b292069da1661b7C12B6E766cB506C220b987a)
  * FRAX: [`0x10630d59848547c9F59538E2d8963D63B912C075`](https://sepolia.etherscan.io/address/0x10630d59848547c9F59538E2d8963D63B912C075)
  * sFRAX: [`0xd85FfECdB4287587BC53c1934D548bF7480F11C4`](https://sepolia.etherscan.io/address/0xd85FfECdB4287587BC53c1934D548bF7480F11C4)
  * sfrxETH: [`0x14AECeEc177085fd09EA07348B4E1F7Fcc030fA1`](https://sepolia.etherscan.io/address/0x14AECeEc177085fd09EA07348B4E1F7Fcc030fA1)
  * EIGEN: [`0xf140594470Bff436aE82F2116ab8a438671C6e83`](https://sepolia.etherscan.io/address/0xf140594470Bff436aE82F2116ab8a438671C6e83)
  * eBTC: [`0xd48392CCf3fe028023D0783E570DFc71996859d7`](https://sepolia.etherscan.io/address/0xd48392CCf3fe028023D0783E570DFc71996859d7)
  * LBTC: [`0x37798CaB3Adde2F4064afBc1C7F9bbBc6A826375`](https://sepolia.etherscan.io/address/0x37798CaB3Adde2F4064afBc1C7F9bbBc6A826375)
  * USDS: [`0xfB287f9A45E54df6AADad95C6F37b1471e744762`](https://sepolia.etherscan.io/address/0xfB287f9A45E54df6AADad95C6F37b1471e744762)
  * sUSDS: [`0xE9E34fd81982438E96Bd945f5810F910e35F0165`](https://sepolia.etherscan.io/address/0xE9E34fd81982438E96Bd945f5810F910e35F0165)
  * BAL: [`0xa18a6F0F51ddA0BAE3f2368bEE4b1542f6BE66C0`](https://sepolia.etherscan.io/address/0xa18a6F0F51ddA0BAE3f2368bEE4b1542f6BE66C0)
  * yvUSDC-1: [`0x9fE6052B9534F134171F567dAC9c9B22556c1DDb`](https://sepolia.etherscan.io/address/0x9fE6052B9534F134171F567dAC9c9B22556c1DDb)
  * yvUSDT-1: [`0x5cBA66C5415E56CC0Ace55148ffC63f61327478B`](https://sepolia.etherscan.io/address/0x5cBA66C5415E56CC0Ace55148ffC63f61327478B)
  * yvUSDS-1: [`0xC6A0e98B8D9E9F1160E9cE1f2E0172F41FB06BC2`](https://sepolia.etherscan.io/address/0xC6A0e98B8D9E9F1160E9cE1f2E0172F41FB06BC2)
  * yvWETH-1: [`0x99AD7ecf9b1C5aC2A11BB00D7D8a7C54fCd41517`](https://sepolia.etherscan.io/address/0x99AD7ecf9b1C5aC2A11BB00D7D8a7C54fCd41517)
  * weETHs: [`0xE233527306c2fa1E159e251a2E5893334505A5E0`](https://sepolia.etherscan.io/address/0xE233527306c2fa1E159e251a2E5893334505A5E0)
  * sUSDe: [`0xA3A3e5ecEA56940a4Ae32d0927bfd8821DdA848A`](https://sepolia.etherscan.io/address/0xA3A3e5ecEA56940a4Ae32d0927bfd8821DdA848A)
  * USDe: [`0x8bAe3E12870a002A0D4b6Eb0F0CBf91b29d9806F`](https://sepolia.etherscan.io/address/0x8bAe3E12870a002A0D4b6Eb0F0CBf91b29d9806F)
  * tBTC: [`0x5B377e8d43D7D11978A83D7F055Dce30daf385AF`](https://sepolia.etherscan.io/address/0x5B377e8d43D7D11978A83D7F055Dce30daf385AF)
* Markets:
  * vBAL\_Core: [`0xD4B82B7B7CdedB029e0E58AC1B6a04F6616BEd40`](https://sepolia.etherscan.io/address/0xD4B82B7B7CdedB029e0E58AC1B6a04F6616BEd40)
  * vCRV\_Core: [`0x121E3be152F283319310D807ed847E8b98319C1e`](https://sepolia.etherscan.io/address/0x121E3be152F283319310D807ed847E8b98319C1e)
  * vcrvUSD\_Core: [`0xA09cFAd2e138fe6d8FF62df803892cbCb79ED082`](https://sepolia.etherscan.io/address/0xA09cFAd2e138fe6d8FF62df803892cbCb79ED082)
  * vDAI\_Core: [`0xfe050f628bF5278aCfA1e7B13b59fF207e769235`](https://sepolia.etherscan.io/address/0xfe050f628bF5278aCfA1e7B13b59fF207e769235)
  * veBTC\_Core: [`0x8E6241389e823111259413810b81a050bd45e5cE`](https://sepolia.etherscan.io/address/0x8E6241389e823111259413810b81a050bd45e5cE)
  * vEIGEN\_Core: [`0x6DB4aDbA8F144a57a397b57183BF619e957040B1`](https://sepolia.etherscan.io/address/0x6DB4aDbA8F144a57a397b57183BF619e957040B1)
  * vFRAX\_Core: [`0x33942B932159A67E3274f54bC4082cbA4A704340`](https://sepolia.etherscan.io/address/0x33942B932159A67E3274f54bC4082cbA4A704340)
  * vLBTC\_Core: [`0x315F064cF5B5968fE1655436e1856F3ca558d395`](https://sepolia.etherscan.io/address/0x315F064cF5B5968fE1655436e1856F3ca558d395)
  * vsFRAX\_Core: [`0x18995825f033F33fa30CF59c117aD21ff6BdB48c`](https://sepolia.etherscan.io/address/0x18995825f033F33fa30CF59c117aD21ff6BdB48c)
  * vsUSDS\_Core: [`0x083a24648614df4b72EFD4e4C81141C044dBB253`](https://sepolia.etherscan.io/address/0x083a24648614df4b72EFD4e4C81141C044dBB253)
  * vsUSDe\_Core: [`0x33e4C9227b8Fca017739419119BbBA33A089D4a0`](https://sepolia.etherscan.io/address/0x33e4C9227b8Fca017739419119BbBA33A089D4a0)
  * vtBTC\_Core: [`0x834078D691d431aAdC80197f7a61239F9F89547b`](https://sepolia.etherscan.io/address/0x834078D691d431aAdC80197f7a61239F9F89547b)
  * vTUSD\_Core: [`0xE23A1fC1545F1b072308c846a38447b23d322Ee2`](https://sepolia.etherscan.io/address/0xE23A1fC1545F1b072308c846a38447b23d322Ee2)
  * vUSDC\_Core: [`0xF87bceab8DD37489015B426bA931e08A4D787616`](https://sepolia.etherscan.io/address/0xF87bceab8DD37489015B426bA931e08A4D787616)
  * vUSDe\_Core: [`0x36e8955c305aa48A99e4c953C9883989a7364a42`](https://sepolia.etherscan.io/address/0x36e8955c305aa48A99e4c953C9883989a7364a42)
  * vUSDS\_Core: [`0x459C6a6036e2094d1764a9ca32939b9820b2C8e0`](https://sepolia.etherscan.io/address/0x459C6a6036e2094d1764a9ca32939b9820b2C8e0)
  * vUSDT\_Core: [`0x19252AFD0B2F539C400aEab7d460CBFbf74c17ff`](https://sepolia.etherscan.io/address/0x19252AFD0B2F539C400aEab7d460CBFbf74c17ff)
  * vWBTC\_Core: [`0x74E708A7F5486ed73CCCAe54B63e71B1988F1383`](https://sepolia.etherscan.io/address/0x74E708A7F5486ed73CCCAe54B63e71B1988F1383)
  * vWETH\_Core: [`0xc2931B1fEa69b6D6dA65a50363A8D75d285e4da9`](https://sepolia.etherscan.io/address/0xc2931B1fEa69b6D6dA65a50363A8D75d285e4da9)
  * vweETHs\_Core: [`0x81aab41B868f8b5632E8eE6a98AdA7a7fDBc8823`](https://sepolia.etherscan.io/address/0x81aab41B868f8b5632E8eE6a98AdA7a7fDBc8823)
  * vyvUSDC-1\_Core: [`0x4bC731477aF00ea83C5eCbAc31E1E9fF85eD8A1e`](https://sepolia.etherscan.io/address/0x4bC731477aF00ea83C5eCbAc31E1E9fF85eD8A1e)
  * vyvUSDT-1\_Core: [`0x9Ec91759d4EBaDE3109cCAD1B7AE199a02312c10`](https://sepolia.etherscan.io/address/0x9Ec91759d4EBaDE3109cCAD1B7AE199a02312c10)
  * vyvUSDS-1\_Core: [`0x5e2fB6a1e1570eB61360E87Da44979cb932090B0`](https://sepolia.etherscan.io/address/0x5e2fB6a1e1570eB61360E87Da44979cb932090B0)
  * vyvWETH-1\_Core: [`0x271D914014Ac2CD8EB89a4e106Ac15a4e948eEE2`](https://sepolia.etherscan.io/address/0x271D914014Ac2CD8EB89a4e106Ac15a4e948eEE2)
  * vsfrxETH\_LiquidStakedETH: [`0x7C4890D673985CE22A4D38761473f190e434c956`](https://sepolia.etherscan.io/address/0x7C4890D673985CE22A4D38761473f190e434c956)

### Curve Pool

* Comptroller: [`0xD298182D3ACb43e98e32757FF09C91F203e9E67E`](https://sepolia.etherscan.io/address/0xD298182D3ACb43e98e32757FF09C91F203e9E67E)
* Underlying tokens:
  * crvUSD: [`0x36421d873abCa3E2bE6BB3c819C0CF26374F63b6`](https://sepolia.etherscan.io/address/0x36421d873abCa3E2bE6BB3c819C0CF26374F63b6)
  * CRV: [`0x2c78EF7eab67A6e0C9cAa6f2821929351bdDF3d3`](https://sepolia.etherscan.io/address/0x2c78EF7eab67A6e0C9cAa6f2821929351bdDF3d3)
* Markets:
  * vCRV\_Curve: [`0x9Db62c5BBc6fb79416545FcCBDB2204099217b78`](https://sepolia.etherscan.io/address/0x9Db62c5BBc6fb79416545FcCBDB2204099217b78)
  * vcrvUSD\_Curve: [`0xc7be132027e191636172798B933202E0f9CAD548`](https://sepolia.etherscan.io/address/0xc7be132027e191636172798B933202E0f9CAD548)

### Ethena Pool

* Comptroller: [`0x05Cdc6c3dceA796971Db0d9edDbC7C56f2176D1c`](https://sepolia.etherscan.io/address/0x05Cdc6c3dceA796971Db0d9edDbC7C56f2176D1c)
* Underlying tokens:
  * PT-USDe-27MAR2025: [`0x74671106a04496199994787B6BcB064d08afbCCf`](https://sepolia.etherscan.io/address/0x74671106a04496199994787B6BcB064d08afbCCf)
  * PT-sUSDE-27MAR2025: [`0x3EBa2Aa29eC2498c2124523634324d4ce89c8579`](https://sepolia.etherscan.io/address/0x3EBa2Aa29eC2498c2124523634324d4ce89c8579)
  * sUSDe: [`0xA3A3e5ecEA56940a4Ae32d0927bfd8821DdA848A`](https://sepolia.etherscan.io/address/0xA3A3e5ecEA56940a4Ae32d0927bfd8821DdA848A)
  * USDC: [`0x772d68929655ce7234C8C94256526ddA66Ef641E`](https://sepolia.etherscan.io/address/0x772d68929655ce7234C8C94256526ddA66Ef641E)
* Markets:
  * vPT-sUSDE-27MAR2025\_Ethena: [`0x6c87587b1813eAf5571318E2139048b04eAaFf97`](https://sepolia.etherscan.io/address/0x6c87587b1813eAf5571318E2139048b04eAaFf97)
  * vPT-USDe-27MAR2025\_Ethena: [`0xf2C00a9C3314f7997721253c49276c8531a30803`](https://sepolia.etherscan.io/address/0xf2C00a9C3314f7997721253c49276c8531a30803)
  * vsUSDe\_Ethena: [`0x643a2BE96e7675Ca34bcceCB33F4f0fECA1ba9fC`](https://sepolia.etherscan.io/address/0x643a2BE96e7675Ca34bcceCB33F4f0fECA1ba9fC)
  * vUSDC\_Ethena: [`0x466fe60aE3d8520e49D67e3483626786Ba0E6416`](https://sepolia.etherscan.io/address/0x466fe60aE3d8520e49D67e3483626786Ba0E6416)

### Liquid Staked ETH Pool

* Comptroller: [`0xd79CeB8EF8188E44b7Eb899094e8A3A4d7A1e236`](https://sepolia.etherscan.io/address/0xd79CeB8EF8188E44b7Eb899094e8A3A4d7A1e236)
* NativeTokenGateway: [`0x1FD30e761C3296fE36D9067b1e398FD97B4C0407`](https://sepolia.etherscan.io/address/0x1FD30e761C3296fE36D9067b1e398FD97B4C0407)
* Underlying tokens:
  * wstETH: [`0x9b87Ea90FDb55e1A0f17FBEdDcF7EB0ac4d50493`](https://sepolia.etherscan.io/address/0x9b87Ea90FDb55e1A0f17FBEdDcF7EB0ac4d50493)
  * WETH: [`0x7b79995e5f793A07Bc00c21412e50Ecae098E7f9`](https://sepolia.etherscan.io/address/0x7b79995e5f793A07Bc00c21412e50Ecae098E7f9)
  * weETH: [`0x3b8b6E96e57f0d1cD366AaCf4CcC68413aF308D0`](https://sepolia.etherscan.io/address/0x3b8b6E96e57f0d1cD366AaCf4CcC68413aF308D0)
  * PT-weETH-26DEC2024: [`0x56107201d3e4b7Db92dEa0Edb9e0454346AEb8B5`](https://sepolia.etherscan.io/address/0x56107201d3e4b7Db92dEa0Edb9e0454346AEb8B5)
  * rsETH: [`0xfA0614E5C803E15070d31f7C38d2d430EBe68E47`](https://sepolia.etherscan.io/address/0xfA0614E5C803E15070d31f7C38d2d430EBe68E47)
  * sfrxETH: [`0x14AECeEc177085fd09EA07348B4E1F7Fcc030fA1`](https://sepolia.etherscan.io/address/0x14AECeEc177085fd09EA07348B4E1F7Fcc030fA1)
  * ezETH: [`0xB8eb706b85Ae7355c9FE4371a499F50f3484809c`](https://sepolia.etherscan.io/address/0xB8eb706b85Ae7355c9FE4371a499F50f3484809c)
  * weETHs: [`0xE233527306c2fa1E159e251a2E5893334505A5E0`](https://sepolia.etherscan.io/address/0xE233527306c2fa1E159e251a2E5893334505A5E0)
  * pufETH: [`0x6D9f78b57AEeB0543a3c3B32Cc038bFB14a4bA68`](https://sepolia.etherscan.io/address/0x6D9f78b57AEeB0543a3c3B32Cc038bFB14a4bA68)
* Markets:
  * vezETH\_LiquidStakedETH: [`0xF4C1B7528f8B266D8ADf1a85c91d93114FeDbA2A`](https://sepolia.etherscan.io/address/0xF4C1B7528f8B266D8ADf1a85c91d93114FeDbA2A)
  * vpufETH\_LiquidStakedETH: [`0x1E4d64B7c6f1F71969E5137B5Ee8cBa9Ab9c9356`](https://sepolia.etherscan.io/address/0x1E4d64B7c6f1F71969E5137B5Ee8cBa9Ab9c9356)
  * vrsETH\_LiquidStakedETH: [`0x20a83DE526F2CF2fCec2131E07b11F956d8f3Cdf`](https://sepolia.etherscan.io/address/0x20a83DE526F2CF2fCec2131E07b11F956d8f3Cdf)
  * vsfrxETH\_Core: [`0x83F63118dcAAdAACBFF36D78ffB88dd474309e70`](https://sepolia.etherscan.io/address/0x83F63118dcAAdAACBFF36D78ffB88dd474309e70)
  * vweETH\_LiquidStakedETH: [`0x30c31bA6f4652B548fe7a142A949987c3f3Bf80b`](https://sepolia.etherscan.io/address/0x30c31bA6f4652B548fe7a142A949987c3f3Bf80b)
  * vweETHs\_LiquidStakedETH: [`0xB3A201887396F57bad3fF50DFd02022fE1Fd1774`](https://sepolia.etherscan.io/address/0xB3A201887396F57bad3fF50DFd02022fE1Fd1774)
  * vWETH\_LiquidStakedETH: [`0x9f6213dFa9069a5426Fe8fAE73857712E1259Ed4`](https://sepolia.etherscan.io/address/0x9f6213dFa9069a5426Fe8fAE73857712E1259Ed4)
  * vwstETH\_LiquidStakedETH: [`0x0a95088403229331FeF1EB26a11F9d6C8E73f23D`](https://sepolia.etherscan.io/address/0x0a95088403229331FeF1EB26a11F9d6C8E73f23D)
  * vPT-weETH-26DEC2024\_LiquidStakedETH: [`0x3AF2bE7AbEF0f840b196D99d79F4B803a5dB14a1`](https://sepolia.etherscan.io/address/0x3AF2bE7AbEF0f840b196D99d79F4B803a5dB14a1)

### Stablecoins Pool

* Comptroller: [`0x18eF8D2bee415b731C25662568dc1035001cEB2c`](https://sepolia.etherscan.io/address/0x18eF8D2bee415b731C25662568dc1035001cEB2c)
* Underlying tokens:
  * USDC: [`0x772d68929655ce7234C8C94256526ddA66Ef641E`](https://sepolia.etherscan.io/address/0x772d68929655ce7234C8C94256526ddA66Ef641E)
  * USDT: [`0x8d412FD0bc5d826615065B931171Eed10F5AF266`](https://sepolia.etherscan.io/address/0x8d412FD0bc5d826615065B931171Eed10F5AF266)
  * crvUSD: [`0x36421d873abCa3E2bE6BB3c819C0CF26374F63b6`](https://sepolia.etherscan.io/address/0x36421d873abCa3E2bE6BB3c819C0CF26374F63b6)
* Markets:
  * vcrvUSD\_Stablecoins: [`0x9C5e7a3B4db931F07A6534f9e44100DDDc78c408`](https://sepolia.etherscan.io/address/0x9C5e7a3B4db931F07A6534f9e44100DDDc78c408)
  * vUSDC\_Stablecoins: [`0xD5f83FCbb4a62779D0B37b9E603CD19Ad84884F0`](https://sepolia.etherscan.io/address/0xD5f83FCbb4a62779D0B37b9E603CD19Ad84884F0)
  * vUSDT\_Stablecoins: [`0x93dff2053D4B08823d8B39F1dCdf8497f15200f4`](https://sepolia.etherscan.io/address/0x93dff2053D4B08823d8B39F1dCdf8497f15200f4)

## opBNB Chain Testnet (Test-only)

* PoolRegistry: [`0x560eA4e1cC42591E9f5F5D83Ad2fd65F30128951`](https://testnet.opbnbscan.com/address/0x560eA4e1cC42591E9f5F5D83Ad2fd65F30128951)
* PoolLens: [`0x7f292ed458C8de5d51b3008B9100aCaacC41f7B4`](https://testnet.opbnbscan.com/address/0x7f292ed458C8de5d51b3008B9100aCaacC41f7B4)
* DefaultProxyAdmin: [`0xB1281ADC816fba7df64B798D7A0BC4bd2a6d42f4`](https://testnet.opbnbscan.com/address/0xB1281ADC816fba7df64B798D7A0BC4bd2a6d42f4)
* Comptroller Beacon: [`0x2020BDa1F931E07B14C9d346E2f6D5943b4cd56D`](https://testnet.opbnbscan.com/address/0x2020BDa1F931E07B14C9d346E2f6D5943b4cd56D)
* VToken Beacon: [`0xcc633492097078Ae590C0d11924e82A23f3Ab3E2`](https://testnet.opbnbscan.com/address/0xcc633492097078Ae590C0d11924e82A23f3Ab3E2)

### Core Pool

* Comptroller: [`0x2FCABb31E57F010D623D8d68e1E18Aed11d5A388`](https://testnet.opbnbscan.com/address/0x2FCABb31E57F010D623D8d68e1E18Aed11d5A388)
* NativeTokenGateway: [`0x78FB73687209019CC1799B99Af30b6FB0A5b8e14`](https://testnet.opbnbscan.com/address/0x78FB73687209019CC1799B99Af30b6FB0A5b8e14)
* Underlying tokens:
  * BTCB: [`0x7Af23F9eA698E9b953D2BD70671173AaD0347f19`](https://testnet.opbnbscan.com/address/0x7Af23F9eA698E9b953D2BD70671173AaD0347f19)
  * ETH: [`0x94680e003861D43C6c0cf18333972312B6956FF1`](https://testnet.opbnbscan.com/address/0x94680e003861D43C6c0cf18333972312B6956FF1)
  * USDT: [`0x8ac9B3801D0a8f5055428ae0bF301CA1Da976855`](https://testnet.opbnbscan.com/address/0x8ac9B3801D0a8f5055428ae0bF301CA1Da976855)
  * WBNB: [`0x4200000000000000000000000000000000000006`](https://testnet.opbnbscan.com/address/0x4200000000000000000000000000000000000006)
* Markets:
  * vBTCB\_Core: [`0x86F82bca79774fc04859966917D2291A68b870A9`](https://testnet.opbnbscan.com/address/0x86F82bca79774fc04859966917D2291A68b870A9)
  * vETH\_Core: [`0x034Cc5097379B13d3Ed5F6c85c8FAf20F48aE480`](https://testnet.opbnbscan.com/address/0x034Cc5097379B13d3Ed5F6c85c8FAf20F48aE480)
  * vUSDT\_Core: [`0xe3923805f6E117E51f5387421240a86EF1570abC`](https://testnet.opbnbscan.com/address/0xe3923805f6E117E51f5387421240a86EF1570abC)
  * vWBNB\_Core: [`0xD36a31AcD3d901AeD998da6E24e848798378474e`](https://testnet.opbnbscan.com/address/0xD36a31AcD3d901AeD998da6E24e848798378474e)

## Arbitrum Sepolia (Test-only)

* PoolRegistry: [`0xf93Df3135e0D555185c0BC888073374cA551C5fE`](https://sepolia.arbiscan.io/address/0xf93Df3135e0D555185c0BC888073374cA551C5fE)
* PoolLens: [`0xd08422A9A7b19404cC01FB970a247d19CE4EA7fE`](https://sepolia.arbiscan.io/address/0xd08422A9A7b19404cC01FB970a247d19CE4EA7fE)
* DefaultProxyAdmin: [`0xA78A1Df376c3CEeBC5Fab574fe6EdDbbF76fd03e`](https://sepolia.arbiscan.io/address/0xA78A1Df376c3CEeBC5Fab574fe6EdDbbF76fd03e)
* Comptroller Beacon: [`0x12Dcb8D9F1eE7Ad7410F5B36B07bcC7891ab4cEf`](https://sepolia.arbiscan.io/address/0x12Dcb8D9F1eE7Ad7410F5B36B07bcC7891ab4cEf)
* VToken Beacon: [`0x74ae9919F5866cE148c81331a5FCdE71b81c4056`](https://sepolia.arbiscan.io/address/0x74ae9919F5866cE148c81331a5FCdE71b81c4056)

### Core Pool

* Comptroller: [`0x006D44b6f5927b3eD83bD0c1C36Fb1A3BaCaC208`](https://sepolia.arbiscan.io/address/0x006D44b6f5927b3eD83bD0c1C36Fb1A3BaCaC208)
* NativeTokenGateway: [`0x196b19C2037863409C65CbF63592ae2a3CD2Dc2C`](https://sepolia.arbiscan.io/address/0x196b19C2037863409C65CbF63592ae2a3CD2Dc2C)
* Underlying tokens:
  * WBTC: [`0xFb8d93FD3Cf18386a5564bb5619cD1FdB130dF7D`](https://sepolia.arbiscan.io/address/0xFb8d93FD3Cf18386a5564bb5619cD1FdB130dF7D)
  * WETH: [`0x980B62Da83eFf3D4576C647993b0c1D7faf17c73`](https://sepolia.arbiscan.io/address/0x980B62Da83eFf3D4576C647993b0c1D7faf17c73)
  * USDC: [`0x86f096B1D970990091319835faF3Ee011708eAe8`](https://sepolia.arbiscan.io/address/0x86f096B1D970990091319835faF3Ee011708eAe8)
  * USDT: [`0xf3118a17863996B9F2A073c9A66Faaa664355cf8`](https://sepolia.arbiscan.io/address/0xf3118a17863996B9F2A073c9A66Faaa664355cf8)
  * ARB: [`0x4371bb358aB5cC192E481543417D2F67b8781731`](https://sepolia.arbiscan.io/address/0x4371bb358aB5cC192E481543417D2F67b8781731)
  * gmETH: [`0x0012875a7395a293Adfc9b5cDC2Cfa352C4cDcD3`](https://sepolia.arbiscan.io/address/0x0012875a7395a293Adfc9b5cDC2Cfa352C4cDcD3)
  * gmBTC: [`0xbd3AAd064295dcA0f45fab4C6A5adFb0D23a19D2`](https://sepolia.arbiscan.io/address/0xbd3AAd064295dcA0f45fab4C6A5adFb0D23a19D2)
* Markets:
  * vARB\_Core: [`0x292Ec2b45C549Bc2c6B31937dBd511beaAEabea8`](https://sepolia.arbiscan.io/address/0x292Ec2b45C549Bc2c6B31937dBd511beaAEabea8)
  * vgmBTC-USDC\_Core: [`0x6089B1F477e13459C4d1D1f767c974e5A72a541F`](https://sepolia.arbiscan.io/address/0x6089B1F477e13459C4d1D1f767c974e5A72a541F)
  * vgmWETH-USDC\_Core: [`0x4A80b19Cd8BbBd14c425fB17F8E06c6B60801d63`](https://sepolia.arbiscan.io/address/0x4A80b19Cd8BbBd14c425fB17F8E06c6B60801d63)
  * vUSDC\_Core: [`0xd9d1e754464eFc7493B177d2c7be04816E089b4C`](https://sepolia.arbiscan.io/address/0xd9d1e754464eFc7493B177d2c7be04816E089b4C)
  * vUSDT\_Core: [`0xdEFbf0F9Ab6CdDd0a1FdDC894b358D0c0a39B052`](https://sepolia.arbiscan.io/address/0xdEFbf0F9Ab6CdDd0a1FdDC894b358D0c0a39B052)
  * vWBTC\_Core: [`0x49FB90A5815904649C44B87001a160C1301D6a2C`](https://sepolia.arbiscan.io/address/0x49FB90A5815904649C44B87001a160C1301D6a2C)
  * vWETH\_Core: [`0x807dCB6946dDF4C5C6446B1B07ACd248B08F45e2`](https://sepolia.arbiscan.io/address/0x807dCB6946dDF4C5C6446B1B07ACd248B08F45e2)

### Liquid Staked ETH Pool

* Comptroller: [`0x3D04F926b2a165BBa17FBfccCCB61513634fa5e4`](https://sepolia.arbiscan.io/address/0x3D04F926b2a165BBa17FBfccCCB61513634fa5e4)
* NativeTokenGateway: [`0x63cEE24b12648E36d708163587aC17a777096a47`](https://sepolia.arbiscan.io/address/0x63cEE24b12648E36d708163587aC17a777096a47)
* Underlying tokens:
  * weETH: [`0x243141DBff86BbB0a082d790fdC21A6ff615Fa34`](https://sepolia.arbiscan.io/address/0x243141DBff86BbB0a082d790fdC21A6ff615Fa34)
  * WETH: [`0x980B62Da83eFf3D4576C647993b0c1D7faf17c73`](https://sepolia.arbiscan.io/address/0x980B62Da83eFf3D4576C647993b0c1D7faf17c73)
  * wstETH: [`0x4A9dc15aA6094eF2c7eb9d9390Ac1d71f9406fAE`](https://sepolia.arbiscan.io/address/0x4A9dc15aA6094eF2c7eb9d9390Ac1d71f9406fAE)
* Markets:
  * vweETH\_LiquidStakedETH: [`0x75f841b14305935D8D7E806f249D9FA52EF1550B`](https://sepolia.arbiscan.io/address/0x75f841b14305935D8D7E806f249D9FA52EF1550B)
  * vWETH\_LiquidStakedETH: [`0xd7057250b439c0849377bB6C3263eb8f9cf49d98`](https://sepolia.arbiscan.io/address/0xd7057250b439c0849377bB6C3263eb8f9cf49d98)
  * vwstETH\_LiquidStakedETH: [`0x253515E19e8b888a4CA5a0a3363B712402ce4046`](https://sepolia.arbiscan.io/address/0x253515E19e8b888a4CA5a0a3363B712402ce4046)

## ZKsync Sepolia (Test-only)

* PoolRegistry: [`0x1401404e6279BB8C06E5E3999eCA3e2008B46A76`](https://sepolia.explorer.zksync.io/address/0x1401404e6279BB8C06E5E3999eCA3e2008B46A76)
* PoolLens: [`0x214Ed51c798EE53f0be79d810E9Fc91662FDE243`](https://sepolia.explorer.zksync.io/address/0x214Ed51c798EE53f0be79d810E9Fc91662FDE243)
* DefaultProxyAdmin: [`0x18E44f588a4DcF2F7145d35A5C226e129040b6D3`](https://sepolia.explorer.zksync.io/address/0x18E44f588a4DcF2F7145d35A5C226e129040b6D3)
* Comptroller Beacon: [`0xf8bD27B4a4df30F6c2961663212f2200A8e5D5F3`](https://sepolia.explorer.zksync.io/address/0xf8bD27B4a4df30F6c2961663212f2200A8e5D5F3)
* VToken Beacon: [`0xA95B8eb3Be3CfFCf340A094574338010A4ffB2Ca`](https://sepolia.explorer.zksync.io/address/0xA95B8eb3Be3CfFCf340A094574338010A4ffB2Ca)

### Core Pool

* Comptroller: [`0xC527DE08E43aeFD759F7c0e6aE85433923064669`](https://sepolia.explorer.zksync.io/address/0xC527DE08E43aeFD759F7c0e6aE85433923064669)
* NativeTokenGateway: [`0xC2bc5881f2c1ee08a1f0fee65Fbf2BB4C4DD81e9`](https://sepolia.explorer.zksync.io/address/0xC2bc5881f2c1ee08a1f0fee65Fbf2BB4C4DD81e9)
* Underlying tokens:
  * WBTC: [`0xeF891B3FA37FfD83Ce8cC7b682E4CADBD8fFc6F0`](https://sepolia.explorer.zksync.io/address/0xeF891B3FA37FfD83Ce8cC7b682E4CADBD8fFc6F0)
  * WETH: [`0x53F7e72C7ac55b44c7cd73cC13D4EF4b121678e6`](https://sepolia.explorer.zksync.io/address/0x53F7e72C7ac55b44c7cd73cC13D4EF4b121678e6)
  * USDC.e: [`0xF98780C8a0843829f98e624d83C3FfDDf43BE984`](https://sepolia.explorer.zksync.io/address/0xF98780C8a0843829f98e624d83C3FfDDf43BE984)
  * USDT: [`0x9Bf62C9C6AaB7AB8e01271f0d7A401306579709B`](https://sepolia.explorer.zksync.io/address/0x9Bf62C9C6AaB7AB8e01271f0d7A401306579709B)
  * ZK: [`0x8A2E9048F5d658E88D6eD89DdD1F3B5cA0250B9F`](https://sepolia.explorer.zksync.io/address/0x8A2E9048F5d658E88D6eD89DdD1F3B5cA0250B9F)
  * USDC: [`0x512F8b4a3c466a30e8c9BAC9c64638dd710968c2`](https://sepolia.explorer.zksync.io/address/0x512F8b4a3c466a30e8c9BAC9c64638dd710968c2)
  * wUSDM: [`0x0b3C8fB109f144f6296bF4Ac52F191181bEa003a`](https://sepolia.explorer.zksync.io/address/0x0b3C8fB109f144f6296bF4Ac52F191181bEa003a)
  * wstETH: [`0x8507bb4F4f0915D05432011E384850B65a7FCcD1`](https://sepolia.explorer.zksync.io/address/0x8507bb4F4f0915D05432011E384850B65a7FCcD1)
  * zkETH: [`0x13231E8B60BE0900fB3a3E9dc52C2b39FA4794df`](https://sepolia.explorer.zksync.io/address/0x13231E8B60BE0900fB3a3E9dc52C2b39FA4794df)
* Markets:
  * vUSDC\_Core: [`0xA266EfCC7D1a8F1AAd093446E3C0115467ea8b9C`](https://sepolia.explorer.zksync.io/address/0xA266EfCC7D1a8F1AAd093446E3C0115467ea8b9C)
  * vUSDC\_E\_Core: [`0x58b0b248BB11DCAA9336bBf8a81914201fD49461`](https://sepolia.explorer.zksync.io/address/0x58b0b248BB11DCAA9336bBf8a81914201fD49461)
  * vUSDT\_Core: [`0x7Bfd185eF8380a72027bF65bFEEAb0242b147778`](https://sepolia.explorer.zksync.io/address/0x7Bfd185eF8380a72027bF65bFEEAb0242b147778)
  * vWBTC\_Core: [`0x9c2379ed8ab06B44328487f61873C7c44BD6E87D`](https://sepolia.explorer.zksync.io/address/0x9c2379ed8ab06B44328487f61873C7c44BD6E87D)
  * vWETH\_Core: [`0x31eb7305f9fE281027028D0ba0d7f57ddA836d49`](https://sepolia.explorer.zksync.io/address/0x31eb7305f9fE281027028D0ba0d7f57ddA836d49)
  * vwstETH\_Core: [`0x853ed4e6ab3a6747d71Bb79eDbc0A64FF87D31BF`](https://sepolia.explorer.zksync.io/address/0x853ed4e6ab3a6747d71Bb79eDbc0A64FF87D31BF)
  * vwUSDM\_Core: [`0x63abcB1f579dB71b4b8A1E182adbA2F131b75681`](https://sepolia.explorer.zksync.io/address/0x63abcB1f579dB71b4b8A1E182adbA2F131b75681)
  * vZK\_Core: [`0x92f4BD794303c0BD0791B350Be5531DB38414f47`](https://sepolia.explorer.zksync.io/address/0x92f4BD794303c0BD0791B350Be5531DB38414f47)
  * vzkETH\_Core: [`0xac01abfbe100b56Fc414C346B175599E5f582912`](https://sepolia.explorer.zksync.io/address/0xac01abfbe100b56Fc414C346B175599E5f582912)

## Optimism Sepolia (Test-only)

* PoolRegistry: [`0x6538C861C7A6997602311342657b9143dD9E8152`](https://sepolia-optimism.etherscan.io/address/0x6538C861C7A6997602311342657b9143dD9E8152)
* PoolLens: [`0x1b977533bABE14D40E5D66ec65483300dD5f6B0A`](https://sepolia-optimism.etherscan.io/address/0x1b977533bABE14D40E5D66ec65483300dD5f6B0A)
* DefaultProxyAdmin: [`0xa9aaf2A1cCf2C3a87997942abaA740887cC89241`](https://sepolia-optimism.etherscan.io/address/0xa9aaf2A1cCf2C3a87997942abaA740887cC89241)
* Comptroller Beacon: [`0x38f5dF439ff02CCC45eA5837128E9328C3338A90`](https://sepolia-optimism.etherscan.io/address/0x38f5dF439ff02CCC45eA5837128E9328C3338A90)
* VToken Beacon: [`0x77C3435DD7D40fA0435e8cCAD4051f2904471ca3`](https://sepolia-optimism.etherscan.io/address/0x77C3435DD7D40fA0435e8cCAD4051f2904471ca3)

### Core Pool

* Comptroller: [`0x59d10988974223B042767aaBFb6D926863069535`](https://sepolia-optimism.etherscan.io/address/0x59d10988974223B042767aaBFb6D926863069535)
* NativeTokenGateway: [`0x521f59b2670bcc70961FB2edD4F62c3f3B1E7f6b`](https://sepolia-optimism.etherscan.io/address/0x521f59b2670bcc70961FB2edD4F62c3f3B1E7f6b)
* Underlying tokens:
  * WBTC: [`0x9f5039a86AF12AB10Ff16659eA0885bb4C04d013`](https://sepolia-optimism.etherscan.io/address/0x9f5039a86AF12AB10Ff16659eA0885bb4C04d013)
  * WETH: [`0x4200000000000000000000000000000000000006`](https://sepolia-optimism.etherscan.io/address/0x4200000000000000000000000000000000000006)
  * USDC: [`0x71B49d40B10Aa76cc44954e821eB6eA038Cf196F`](https://sepolia-optimism.etherscan.io/address/0x71B49d40B10Aa76cc44954e821eB6eA038Cf196F)
  * USDT: [`0x9AD0542c71c09B764cf58d38918892F3Ae7ecc63`](https://sepolia-optimism.etherscan.io/address/0x9AD0542c71c09B764cf58d38918892F3Ae7ecc63)
  * OP: [`0xEC5f6eB84677F562FC568B89121C5E5C19639776`](https://sepolia-optimism.etherscan.io/address/0xEC5f6eB84677F562FC568B89121C5E5C19639776)
* Markets:
  * vOP\_Core: [`0x49cceCdd0b399C1b13260452893A3A835bDad5DC`](https://sepolia-optimism.etherscan.io/address/0x49cceCdd0b399C1b13260452893A3A835bDad5DC)
  * vUSDC\_Core: [`0x2419606690B08060ebFd7581e0a6Ae45f1915ee9`](https://sepolia-optimism.etherscan.io/address/0x2419606690B08060ebFd7581e0a6Ae45f1915ee9)
  * vUSDT\_Core: [`0xC23D18536E7069f924B3717B2710CA6A09e53ea9`](https://sepolia-optimism.etherscan.io/address/0xC23D18536E7069f924B3717B2710CA6A09e53ea9)
  * vWBTC\_Core: [`0x6149eFAd7671f496C900B3BeC16Ba31Aed60BE4b`](https://sepolia-optimism.etherscan.io/address/0x6149eFAd7671f496C900B3BeC16Ba31Aed60BE4b)
  * vWETH\_Core: [`0x4E610626BeF901EEE22D558b2ed19e6f7B87cf51`](https://sepolia-optimism.etherscan.io/address/0x4E610626BeF901EEE22D558b2ed19e6f7B87cf51)

## Base Sepolia (Test-only)

* PoolRegistry: [`0xCa330282BEeb07a81963336d0bf8f5f34317916c`](https://sepolia.basescan.org/address/0xCa330282BEeb07a81963336d0bf8f5f34317916c)
* PoolLens: [`0x968E60E2Aaf7a99d1FB33825E7a58EdA7841C7a6`](https://sepolia.basescan.org/address/0x968E60E2Aaf7a99d1FB33825E7a58EdA7841C7a6)
* DefaultProxyAdmin: [`0xB85dD19112c4BF1240FeD0f26E8D0b0576a82546`](https://sepolia.basescan.org/address/0xB85dD19112c4BF1240FeD0f26E8D0b0576a82546)
* Comptroller Beacon: [`0x5c06f1FBCE587f64752c037cA83262F08d9Cb648`](https://sepolia.basescan.org/address/0x5c06f1FBCE587f64752c037cA83262F08d9Cb648)
* VToken Beacon: [`0x72F924aeE730395576764422C277c964f558351D`](https://sepolia.basescan.org/address/0x72F924aeE730395576764422C277c964f558351D)

### Core Pool

* Comptroller: [`0x272795dd6c5355CF25765F36043F34014454Eb5b`](https://sepolia.basescan.org/address/0x272795dd6c5355CF25765F36043F34014454Eb5b)
* NativeTokenGateway: [`0x3C13241910b56fF00C672E4A2c17E3758B925EC3`](https://sepolia.basescan.org/address/0x3C13241910b56fF00C672E4A2c17E3758B925EC3)
* Underlying tokens:
  * cbBTC: [`0x0948001047A07e38F685f9a11ea1ddB16B234af9`](https://sepolia.basescan.org/address/0x0948001047A07e38F685f9a11ea1ddB16B234af9)
  * USDC: [`0xFa264c13d657180e65245a9C3ac8d08b9F5Fc54D`](https://sepolia.basescan.org/address/0xFa264c13d657180e65245a9C3ac8d08b9F5Fc54D)
  * WETH: [`0x4200000000000000000000000000000000000006`](https://sepolia.basescan.org/address/0x4200000000000000000000000000000000000006)
  * wsuperOETHb: [`0x02B1136d9E223333E0083aeAB76bC441f230a033`](https://sepolia.basescan.org/address/0x02B1136d9E223333E0083aeAB76bC441f230a033)
  * wstETH: [`0xAd69AA3811fE0EE7dBd4e25C4bae40e6422c76C8`](https://sepolia.basescan.org/address/0xAd69AA3811fE0EE7dBd4e25C4bae40e6422c76C8)
* Markets:
  * vcbBTC\_Core: [`0x776f14D624aBdAfa912d6Cd0864976DdaF5Ca4a7`](https://sepolia.basescan.org/address/0x776f14D624aBdAfa912d6Cd0864976DdaF5Ca4a7)
  * vUSDC\_Core: [`0xA31D67c056Aadc2501535f2776bF1157904f810e`](https://sepolia.basescan.org/address/0xA31D67c056Aadc2501535f2776bF1157904f810e)
  * vWETH\_Core: [`0x436E5A07F58AAA86277e8b992bC3e596eC423d09`](https://sepolia.basescan.org/address/0x436E5A07F58AAA86277e8b992bC3e596eC423d09)
  * vwstETH\_Core: [`0x40A30E1B01e0CF3eE3F22f769b0E437160550eEa`](https://sepolia.basescan.org/address/0x40A30E1B01e0CF3eE3F22f769b0E437160550eEa)
  * vwsuperOETHb\_Core: [`0xF9d609ba31724E199ccaacaD3e3e7ED8462C20C5`](https://sepolia.basescan.org/address/0xF9d609ba31724E199ccaacaD3e3e7ED8462C20C5)

## Unichain Sepolia (Test-only)

* PoolRegistry: [`0x9027cF782515F3184bbF7A6cD7a33052dc52E439`](https://sepolia.uniscan.xyz/address/0x9027cF782515F3184bbF7A6cD7a33052dc52E439)
* PoolLens: [`0xE32DD86fc8cc7984E453703Ef04Fe822aF411f74`](https://sepolia.uniscan.xyz/address/0xE32DD86fc8cc7984E453703Ef04Fe822aF411f74)
* DefaultProxyAdmin: [`0x256735eFdfDf135bD6991854e0065909e57804aa`](https://sepolia.uniscan.xyz/address/0x256735eFdfDf135bD6991854e0065909e57804aa)
* Comptroller Beacon: [`0x1f5f89b3C53b0b07dc0E7EF80864842E41Df480a`](https://sepolia.uniscan.xyz/address/0x1f5f89b3C53b0b07dc0E7EF80864842E41Df480a)
* VToken Beacon: [`0x123AC6429C00333D5b2E140e54d9037E154b27E4`](https://sepolia.uniscan.xyz/address/0x123AC6429C00333D5b2E140e54d9037E154b27E4)

### Core Pool

* Comptroller: [`0xFeD3eAA668a6179c9E5E1A84e3A7d6883F06f7c1`](https://sepolia.uniscan.xyz/address/0xFeD3eAA668a6179c9E5E1A84e3A7d6883F06f7c1)
* NativeTokenGateway: [`0x148C41b07A5c1f289CFB57C2F40d5EEF8ab30DB1`](https://sepolia.uniscan.xyz/address/0x148C41b07A5c1f289CFB57C2F40d5EEF8ab30DB1)
* Underlying tokens:
  * cbBTC: [`0x2979ef1676bb28192ac304173C717D7322b3b586`](https://sepolia.uniscan.xyz/address/0x2979ef1676bb28192ac304173C717D7322b3b586)
  * USDC: [`0xf16d4774893eB578130a645d5c69E9c4d183F3A5`](https://sepolia.uniscan.xyz/address/0xf16d4774893eB578130a645d5c69E9c4d183F3A5)
  * USDT: [`0x7bc1b67fde923fd3667Fde59684c6c354C8EbFdA`](https://sepolia.uniscan.xyz/address/0x7bc1b67fde923fd3667Fde59684c6c354C8EbFdA)
  * USD₮0: [`0x6f64364A62F9c0eb102b54E0dDa7666E1d3266aB`](https://sepolia.uniscan.xyz/address/0x6f64364A62F9c0eb102b54E0dDa7666E1d3266aB)
  * UNI: [`0x873A6C4B1e3D883920541a0C61Dc4dcb772140b3`](https://sepolia.uniscan.xyz/address/0x873A6C4B1e3D883920541a0C61Dc4dcb772140b3)
  * WBTC: [`0x0f850f13fd273348046f1BaDc5aCb80271A672C4`](https://sepolia.uniscan.xyz/address/0x0f850f13fd273348046f1BaDc5aCb80271A672C4)
  * WETH: [`0x4200000000000000000000000000000000000006`](https://sepolia.uniscan.xyz/address/0x4200000000000000000000000000000000000006)
  * weETH: [`0x3B3aCc90D848981E69052FD461123EA19dca6cAF`](https://sepolia.uniscan.xyz/address/0x3B3aCc90D848981E69052FD461123EA19dca6cAF)
  * wstETH: [`0x114B3fD3dA17F8EDBc19a3AEE43aC168Ca5b03b4`](https://sepolia.uniscan.xyz/address/0x114B3fD3dA17F8EDBc19a3AEE43aC168Ca5b03b4)
* Markets:
  * vcbBTC\_Core: [`0x7d39496Ac9FdA5a336CB2A96FD5Eaa022Fd6Fb05`](https://sepolia.uniscan.xyz/address/0x7d39496Ac9FdA5a336CB2A96FD5Eaa022Fd6Fb05)
  * vUSDC\_Core: [`0x0CA7edfcCF5dbf8AFdeAFB2D918409d439E3320A`](https://sepolia.uniscan.xyz/address/0x0CA7edfcCF5dbf8AFdeAFB2D918409d439E3320A)
  * vUSDT\_Core: [`0x2d8814e1358D71B6B271295893F7409E3127CBBf`](https://sepolia.uniscan.xyz/address/0x2d8814e1358D71B6B271295893F7409E3127CBBf)
  * vUSD₮0\_Core: [`0x02A5E844C4B0FF5a587B4EE239BEe7c479530447`](https://sepolia.uniscan.xyz/address/0x02A5E844C4B0FF5a587B4EE239BEe7c479530447)
  * vUNI\_Core: [`0xaE43aAd383b93FCeE5d3e0dD2d40b6e94639c642`](https://sepolia.uniscan.xyz/address/0xaE43aAd383b93FCeE5d3e0dD2d40b6e94639c642)
  * vWBTC\_Core: [`0x3aaa754E66fcACd84b01Ae5493c922AF8D4E77c7`](https://sepolia.uniscan.xyz/address/0x3aaa754E66fcACd84b01Ae5493c922AF8D4E77c7)
  * vWETH\_Core: [`0x3dEAcBe87e4B6333140a46aBFD12215f4130B132`](https://sepolia.uniscan.xyz/address/0x3dEAcBe87e4B6333140a46aBFD12215f4130B132)
  * vweETH\_Core: [`0xF46F0E1Fe165018EC778e0c61a71661f55aEa09B`](https://sepolia.uniscan.xyz/address/0xF46F0E1Fe165018EC778e0c61a71661f55aEa09B)
  * vwstETH\_Core: [`0xb24c9a851542B4599Eb6C1644ce2e245074c885f`](https://sepolia.uniscan.xyz/address/0xb24c9a851542B4599Eb6C1644ce2e245074c885f)
