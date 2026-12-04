# Pool types and rate providers

## Weighted pools

A weighted pool can give one token more weight than another, such as 80% to one and 20% to the other. The weights are inputs to the pricing formula. The balances change as people trade, so an 80/20 pool does not promise that an exit returns the amounts you put in.

## Stable and rate-aware pools

Stable pools give better pricing near an expected relationship, such as two tokens intended to track the same currency. That relationship can break. If traders sell the weaker asset into the pool, liquidity providers can accumulate more of it. A rate provider can tell a compatible pool what a yield-bearing token represents in underlying units. The rate provider does not guarantee that those units can be redeemed at that price.

## ReClamm pools

A ReClamm pool uses a managed concentrated-liquidity range. It can provide more trading depth in its active range than the same capital spread over all prices. Range behavior depends on the pool settings. A factory entry establishes that this pool type can exist on the chain; it tells you nothing about liquidity in a particular pool.

## Creating a pool

1. Choose the network and the exact token addresses. Use a pool type available on that network.
2. Set the pool’s parameters. For a weighted pool, review the weights. For a pool with yield-bearing assets, check whether it needs a rate provider and which asset that provider reads. If the app offers a hook, check what it changes before selecting it.
3. Review pool creation and the initial liquidity deposit separately. A pool can have an address and still have no reserves for trading. If you seed it, check the starting price and the deposit amounts.
4. Verify the pool address and balances in the app or explorer before sharing the pool with others.

[CurveYield DEX](README.md) · [Chain DEX registry](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/contract-registry-v1.md#dex-26)
