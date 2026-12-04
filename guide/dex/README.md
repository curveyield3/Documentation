# CurveYield DEX

Use CurveYield DEX to swap tokens or provide liquidity to a pool. A pool holds tokens and quotes a trade against its reserves. When you add liquidity, your pool shares represent your portion of those reserves. If the mix of assets changes as people trade, you can withdraw a different mix from the one you deposited.

## Choose the pool for the assets

Weighted pools let creators choose how much of the pool each token represents. Stable and StableSurge-style pools are designed for assets that usually move together. The CurveYield Chain registry also lists a ReClamm factory for pools with a managed concentrated-liquidity range. The type of pool determines how it handles trades when prices move away from their starting relationship.

## Look at the pool, not just the token pair

Two pools for the same pair can have different reserves, fees, rate providers and optional hooks. A hook is a contract that can change how certain pool operations behave. A partner-branded frontend can use the same underlying exchange, so use the pool address and network to identify what you are interacting with.

The public product page describes Base. CurveYield Chain has its own contracts. Select a network before comparing quotes or using a pool address.

## In this section

- [Swapping and removing liquidity](swaps-and-liquidity.md)
- [Choosing a pool type and creating a pool](pool-types.md)
- [Partner pools and incentives](partner-pools.md)
- [Technical reference: hooks and deployments](hooks-and-deployments.md)

[Open CurveYield DEX](https://dex.curveyield.com/) · [Original DEX product page](../../docs/products/curveyield-dex.md)
