# Yield looping: what the protections do

A loop starts when you borrow against a deposit and use what you borrowed to increase your exposure to the same strategy. The extra deposit can earn rewards. The loan adds interest and leaves you with more exposure if the position moves against you.

## The BoostHub design

In a protected looping market, the interest rate can follow the vault's yield instead of relying only on borrowing demand. As the market runs out of available lending capital, borrowing can become more expensive than the vault earns. That gives borrowers a reason to repay and lenders a reason to supply more.

The design also limits how quickly the oracle can change the collateral price it reports. A limit on the oracle's reported price is not a limit on the price you can get in a sale. Debt, rates and liquidity can change while the reported price catches up.

## Before using a looping market

The public docs describe this as a design for eligible routes, not a feature enabled for every BoostHub vault. If a route is offered, check the exact collateral, debt asset, borrowing rate, oracle and liquidation threshold. A regular stablecoin loan can have different pricing and liquidation rules. Do not use the historical examples as current terms or as a timetable for monitoring a position.

[BoostHub](README.md) · [Original looping design](../../docs/boosthub/yield-looping-coming-soon.md) · [Interest-rate models](../markets/interest-rate-models.md)
