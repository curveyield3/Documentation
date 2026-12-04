# Katana vaults: cyavKAT and cyvbWBTC

Both vaults use Katana strategies, but their shares give you exposure to different assets and different borrowing positions. Compare their exits separately.

## cyavKAT

The core cyavKAT vault manages avKAT strategies using IPOR Fusion. Its strategy can manage lending and borrowing positions and harvest rewards. If a withdrawal cannot be paid from available assets, the vault may need to reduce those positions. Check the asset in the deposit and withdrawal previews before treating KAT and avKAT as interchangeable.

## cyvbWBTC

The public cyvbWBTC implementation accepts vbWBTC. It posts vbWBTC as collateral in f(x)/fxMINT, borrows fxUSD and sends the borrowed funds to configured strategies. A withdrawal can require those funds to be recovered and debt to be repaid before the vault can release collateral. Current integrations and exit settings depend on the deployed version.

### Reading the strategy figures

Collateral, debt and strategy balances describe different sides of the position. The cyvbWBTC reference distinguishes balances used to calculate share value from indicators that show the stablecoin strategy and debt. Adding every displayed number together will not reproduce the vault's share valuation.

[Core cyavKAT source](https://github.com/curveyield3/Smart-Contracts/tree/main/cyavKAT%20Ipor%20Vault) · [cyvbWBTC implementation](https://github.com/curveyield3/Smart-Contracts/blob/main/cyvbWBTC/README_v1.md) · [Yield Vaults](README.md)
