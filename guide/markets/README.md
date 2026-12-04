# CurveYield Markets

CurveYield Markets is CurveYield's fork of Morpho markets and vaults. You can use it to create a lending market around a particular asset pair, or build a vault that puts deposits into opportunities you select. Both options are available without writing a strategy contract where the required contracts are connected.

## Build a vault

Choose the token users will deposit, set who can manage the vault and decide where it can put that token. Depositors receive shares of one vault. They do not have to open and manage a separate position at each destination.

An Omni vault can connect to compatible vaults, lending markets and strategies on the same chain, including opportunities outside CurveYield. The opportunity index helps you find them. It does not move capital or grant permission to a destination.

## Create a market

A market pairs a loan asset with collateral. The creator selects how the collateral is priced, the point at which a position can be liquidated, and the model that sets borrowing costs. Supported deployments can record a creator fee recipient at launch and account for the creator's share of fees inside the lending contracts.

## In this section

- [Build a vault without code](build-a-vault.md)
- [Find and connect opportunities](opportunities.md)
- [Create an isolated lending market](create-a-market.md)
- [Market creator fees](creator-fees.md)
- [External lending and strategy integrations](external-credit.md)
- [Technical reference: customizable Omni interest-rate models](interest-rate-models.md)
- [Technical reference: the Omni Adapter and allocation limits](omni-adapter.md)

[Open CurveYield Markets](https://markets.curveyield.org/) · [Markets interface and deployment notes](https://github.com/curveyield3/Smart-Contracts/tree/main/CurveYield%20Markets/Marketplace%20Web%20UI) · [Deployment and risk reference](../reference.md)
