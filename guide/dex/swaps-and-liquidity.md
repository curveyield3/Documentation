# Swapping and removing liquidity

Before a swap, read the output quote and minimum received. A small pool can give you a worse price on a larger trade, even when the price shown before you enter an amount looks reasonable. Your minimum received sets how far the final output can fall before the swap fails.

## Approval and swap are separate

If your wallet first asks to approve a token, you’re giving the named contract permission to spend it. Check the spender and the approved amount. After approval, you still need to confirm the swap itself. If you only see an approval in the explorer, no trade has taken place.

## Supplying liquidity

Read the amounts of each token going in and the pool shares coming out. You own a share of the pool's current balances. As trades change those balances, what you can take out changes too. Fees earned by the pool may not make up for a loss relative to holding the tokens separately.

## Removing liquidity

Check whether you are withdrawing the pool's token mix or asking for one asset. Where a single-asset exit is available, the quote can include costs from converting your share into that asset. Verify the amount you will receive rather than assuming that an exit in one token and an exit in all tokens have the same value.

[CurveYield DEX](README.md) · [Original guide to pools](../../docs/products/curveyield-pools.md)
