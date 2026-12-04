# Governance

CurveYield contracts have different permissions for different jobs. A role can manage a vault's allocations, change settings for a market, or authorize an upgrade. To know who controls a feature, look at the contract that enforces the permission on that chain.

## Where a Safe fits

A Safe is a wallet that can require more than one approval before it executes a transaction. The native registry lists the Safe contracts and templates on CurveYield Chain. To know who can approve a particular change, check the Safe that owns the product and its current approval threshold. A deployed Safe factory does not tell you who owns a vault.

## Governance across chains

The architecture describes Aragon DAO governance and cross-chain policy. Use that description to understand how governance is intended to work. Check the live owner, controller or message receiver for the product before assuming a DAO vote can change it. A vote, a message sent to another chain and a change executed by a destination contract are distinct events.

## In this section

- [Technical reference: checking permissions](permissions.md)
- [Original governance architecture](../../docs/architecture/governance-and-automation.md#aragon-dao-and-cross-chain-control)

[Native Safe registry](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/contract-registry-v1.md#safe-governance-10) · [CurveYield Security](../../docs/safety.md)
