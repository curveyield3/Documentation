# Pool types and rate providers

## Weighted pools

A weighted pool can hold assets in set proportions, such as 80% of one asset and 20% of another by value. Traders change the balances, and the pool's formula changes the quoted price as those balances move. Use weights to understand the exposure you are generally taking, not as a promise about the token amounts you can exit with.

## Stable and rate-aware pools

Stable pools give better pricing near an expected relationship, such as two tokens intended to track the same currency. That relationship can break. If traders sell the weaker asset into the pool, liquidity providers can accumulate more of it. A rate provider can tell a compatible pool what a yield-bearing token represents in underlying units. The rate provider does not guarantee that those units can be redeemed at that price.

## ReClamm pools

A ReClamm pool uses a managed concentrated-liquidity range. It can provide more trading depth in its active range than the same capital spread over all prices. Range behavior depends on the pool settings. A factory entry establishes that this pool type can exist on the chain; it tells you nothing about liquidity in a particular pool.

[CurveYield DEX](README.md) · [Chain DEX registry](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/contract-registry-v1.md#dex-26)
