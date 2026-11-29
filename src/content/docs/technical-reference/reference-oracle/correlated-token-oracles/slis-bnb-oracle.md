---
title: "SlisBNBOracle"
---

[`SlisBNBOracle`](https://github.com/VenusProtocol/oracle/blob/v2.16.0/contracts/oracles/SlisBNBOracle.sol) calls Synclub's StakeManager to convert one slisBNB into BNB, then applies the ResilientOracle native-token price. It inherits the [capped V2 base](/technical-reference/reference-oracle/correlated-token-oracles/correlated-token-oracle).

```solidity
constructor(
    address stakeManager,
    address slisBNB,
    address resilientOracle,
    uint256 annualGrowthRate,
    uint256 snapshotInterval,
    uint256 initialSnapshotMaxExchangeRate,
    uint256 initialSnapshotTimestamp,
    address accessControlManager,
    uint256 snapshotGap
)
```

The BNB mainnet v2.16.0 artifact is the non-proxy contract `0xDDE6446E66c786afF4cd3D183a908bCDa57DF9c1`. At block `136339120`, after [VIP-683](https://app.venus.io/#/governance/proposal/683?chainId=56) lowered its annual growth rate from 5% to 2% and its snapshot gap from 0.35% to 0.17%, its snapshot interval was `2,592,000` seconds, its growth rate was `634,195,839` per second, its gap was `1,767,387,825,274,791`, and `isCapped()` returned false.

`STAKE_MANAGER()` exposes the immutable Synclub dependency, and `NATIVE_TOKEN_ADDR()` exposes the BNB pricing sentinel.

This contract is separate from `AsBNBOracle`, even though asBNB uses slisBNB as its underlying price route.
