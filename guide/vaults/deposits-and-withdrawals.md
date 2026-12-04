# Deposits, shares and withdrawals

Suppose 100 vault shares represent 100 units of the deposit asset. If the vault later accounts for 105 units and there are still 100 shares, one share represents 1.05 units before any applicable exit fee. If the strategy loses assets, your share can represent less than you put in.

## Why the withdrawal quote can differ

A share conversion describes accounting. To pay an exit, the vault also needs liquid assets. It may use assets sitting in the vault, redeem shares from an external vault, or close part of a borrowing position. An instant withdrawal can be limited by any of those steps. Some versions offer a scheduled exit, where you request the withdrawal and collect once it becomes claimable. Check whether the scheduler is enabled and whether the amount is set at request or fulfillment.

## What to check before signing

Check the asset address, expected shares or payout, applicable fees and the exit the app is actually quoting. A harvest collects rewards; a rebalance changes where capital is held. Neither operation guarantees withdrawal liquidity. The vault can depend on external market liquidity even when the share conversion reads normally.

[Yield Vaults](README.md) · [Deployment and risk reference](../reference.md)
