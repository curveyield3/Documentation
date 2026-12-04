# CYDx

CYDx is a share in the CurveYield Vault. The original vault lives on CurveYield Chain and holds wrapped CYD (wCYD). Its accounting determines how much wCYD each share represents. CYD pays for gas; CYDx represents a vault position.

## Hold or move a share

When you deposit wCYD into the canonical vault, you receive CYDx shares. When you redeem there, the vault calculates the wCYD your shares represent. Rewards can change that amount. Check the vault's current quote and any applicable fees.

CYDx on another network represents shares backed by the same canonical system. Moving shares does not create a second pool of wCYD. To move or redeem them, check which network currently holds the shares and the route supported in that direction.

## What freezing and burning do

A Freezer holds designated tokens permanently. A Burner sends designated shares for destruction. A reporter tells the canonical system about balances held by a remote Freezer, and the MegaFreezer brings those reports together with local holdings. An ordinary bridge transfer is neither a freeze nor a burn of canonical shares.

## In this section

- [Deposits, rewards and share value](share-value.md)
- [Bridging CYDx shares](bridging-shares.md)
- [Freezer, Burner and balance reporting](freezer-and-burner.md)
- [Technical reference: LayerZero, verification and rates](layerzero.md)
- [Fraxtal routes and fees](fraxtal.md)

[Canonical and external contracts](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/contract-registry-v1.md#canonical-cydx-and-freezer-4) · [CYD and wCYD](../chain/cyd-and-gas.md)
