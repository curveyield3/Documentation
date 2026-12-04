# Technical reference: hooks and deployments

CurveYield DEX uses Balancer V3-style contracts. The factory creates pools with a particular design. The vault keeps pool accounting, and a router provides an entry point for supported user actions. Read the factory, vault, router and pool data for the network you intend to use.

## Optional hooks

A hook may apply a pool policy around swaps or liquidity operations. Some deployments include hooks for conditions such as trading volume or opportunities to retain value that would otherwise be taken by transaction ordering (MEV). Check the hook attached to the actual pool and what it is allowed to change. The presence of a hook contract in a deployment is not evidence that a pool uses it.

## Check the network before integrating

Use the [Base contract references](../../docs/reference/contracts.md#base-dex-contracts) for the original Base records, and the [CurveYield Chain registry](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/contract-registry-v1.md#dex-26) for chain 7333. Do not copy a router, factory, rate provider or hook address from one deployment into another.

[CurveYield DEX](README.md)
