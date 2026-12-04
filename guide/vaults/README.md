# Yield Vaults

A CurveYield vault takes one deposit asset and issues shares. The vault puts pooled deposits to work in a defined strategy. When you exit, the contract calculates how much of the deposit asset your shares represent and checks whether it can release that amount.

## What the vault does after a deposit

A vault can supply liquidity, collect rewards or manage a borrowing position. When the route compounds, the strategy reinvests the rewards rather than sending them to each depositor. An exit can require the vault to sell rewards, repay debt or withdraw from another protocol first. That is why two vaults with similar share balances can have very different withdrawal times.

## Choose by deposit asset and strategy

| Vault | What to check first |
|---|---|
| **cycvxCRV** | The vault compounds cvxCRV exposure. Check how you obtain the deposit asset and what asset you get back. |
| **cyavKAT** | The core Katana vault uses avKAT. Its external positions can affect how much is available to exit at once. |
| **cyvbWBTC** | The Katana implementation accepts **vbWBTC** and uses a borrowing strategy. Do not assume that plain WBTC is a valid deposit. |

BoostHub is a separate family for Stake DAO liquid lockers. If you want to select the strategy destinations yourself instead of joining a CurveYield-managed route, start with the Omni vault builder.

## In this section

- [Deposits, shares and withdrawals](deposits-and-withdrawals.md)
- [Convex cvxCRV vault](cvxcrv.md)
- [Katana vaults: cyavKAT and cyvbWBTC](katana-vaults.md)
- [Technical reference: Yearn V3 and IPOR Fusion](vault-frameworks.md)

[BoostHub](../boosthub/README.md) · [Build an Omni vault](../markets/build-a-vault.md)
