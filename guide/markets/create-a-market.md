# Create an isolated lending market

A market lets suppliers lend one token and borrowers use another as collateral. Each market has separate terms. Supplying the same token to two markets can expose you to different collateral, pricing and liquidation risks.

## Choose the terms

| Decide | What it changes |
|---|---|
| Loan asset and collateral | What suppliers lend, what borrowers owe and what secures the loan. |
| Price oracle | The price the contracts use to value collateral. It can differ from the price you can trade at. |
| Liquidation loan-to-value (LLTV) | The debt-to-collateral threshold at which a position can be liquidated. Borrowing at the threshold leaves no room for prices or interest to move against you. |
| Interest-rate model | How the cost of borrowing changes. Compare what the model does when the market is nearly full. |

## How the liquidation threshold works

Suppose a borrower owes $75 and an oracle values their collateral at $100. Their loan-to-value is 75%. If the collateral falls to $90 and the debt is unchanged, the ratio rises to about 83%. In a market with an 80% liquidation threshold, the position can now be liquidated. Interest can also push the ratio higher even if the collateral price stays the same.

## Before you create the market

Review the exact token addresses and the selected settings before creation. Where supported, the flow also records the creator's fee recipient. A market can exist with no suppliers; borrowers need available lending capital before they can use it.

[Market creator fees](creator-fees.md) · [Interest-rate models](interest-rate-models.md) · [CurveYield Markets](README.md)
