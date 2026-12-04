# Technical reference: customizable Omni interest-rate models

An interest-rate model (IRM) tells a lending market what borrowers owe for using its capital over time. The Omni factory gives creators a choice of models and supported parameters. The contracts and permissions on your network determine which models the market can use.

| Model | What to inspect |
|---|---|
| Fixed rate | The configured rate and the units the contract expects. A fixed borrowing rate does not imply a fixed return for suppliers. |
| Utilization curve | Rates at specified utilization points and the slope above a **kink**, where the rate starts changing faster or slower. Utilization measures how much of supplied liquidity has been borrowed. |
| Collateral-yield-linked | The source of the yield reading, what makes it valid, and how the model uses it at different utilization levels. |
| Trigger-based | The condition that chooses the rate model and what applies on either side of that condition. |

## Review the behavior, not only the starting rate

Compare the quoted rate at low, normal and high utilization. For a yield-linked model, check what happens if the yield feed is unavailable or reports a lower rate. Pay attention to the timing and units of each reading: a model input and an app's annualized quote may use different units.

[Create a market](create-a-market.md) · [Omni IRM source and factory](https://github.com/curveyield3/Smart-Contracts/tree/main/Markets/Custom%20Deployed%20Market%20Contracts/fraxtal)
