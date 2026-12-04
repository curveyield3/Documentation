# Technical reference: Yearn V3 and IPOR Fusion

ERC-4626 gives applications a common interface for an asset and its vault shares. It does not require two vaults to manage positions or provide withdrawals in the same way. Before integrating a vault, identify its strategy framework and check what the deployed version can do.

## Yearn V3-style vaults

Use the vault's asset address and share decimals when integrating deposits. Strategy allocation and accounting belong to the particular vault. Compare conversion methods, which report the asset/share relationship, with limits and previews for the specific deposit or redemption. A share can be supported by a pool or lending market on one network without being accepted by another.

## IPOR Fusion vaults

IPOR Fusion uses modules called **fuses** for specific protocol operations. A route can use one module to hold a position, another to read position balances, and others for rewards or withdrawal handling. Review which modules and market identifiers are enabled, how the vault prices those positions, and who can change the setup. A fuse present in the repository is not necessarily installed on the vault.

[Yearn and IPOR architecture reference](../../docs/architecture/vault-layer.md) · [IPOR Fusion source](https://github.com/curveyield3/ipor-fusion) · [Yield Vaults](README.md)
