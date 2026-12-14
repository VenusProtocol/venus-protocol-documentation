---
title: "AsBNBOracle"
---

[`AsBNBOracle`](https://github.com/VenusProtocol/oracle/blob/v2.16.0/contracts/oracles/AsBNBOracle.sol) converts one asBNB into slisBNB through the asBNB minter, then prices slisBNB through the ResilientOracle. It is not `SlisBNBOracle`; the two contracts have separate tokens and exchange-rate sources.

```solidity
constructor(
    address asBNB,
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

The BNB mainnet v2.16.0 artifact is the non-proxy capped V2 contract `0x652B90D1d45a7cD5BE82c5Fb61a4A00bA126dde5`. At block `136339120`, after [VIP-683](https://app.venus.io/#/governance/proposal/683?chainId=56) lowered its annual growth rate from 5% to 2% and its snapshot gap from 2.5% to 0.17%, its snapshot interval was `2,592,000` seconds, its growth rate was `634,195,839` per second, its gap was `1,746,770,746,594,100`, and `isCapped()` returned false.

See the [common V2 API](/technical-reference/reference-oracle/correlated-token-oracles/correlated-token-oracle) for mutable snapshot controls and permissions.
