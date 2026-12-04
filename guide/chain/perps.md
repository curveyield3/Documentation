# CurveYield Perps

**Status: implementation plan.** The proposed first perpetual market tracks CYD and uses wCYD for collateral. A perpetual is a trading position on price rather than a spot purchase of the token. It stays open without an expiry date until closed or liquidated.

The design uses GMX V2 as its starting point. Traders would post wCYD in either direction, and the proposed market would settle profits, losses and applicable fees in wCYD. The exchange would still need reliable price inputs and operating controls. Later markets are outside the first launch.

## What must exist before use

The plan separates deployment from opening the market. Price feeds, contract wiring, liquidity and risk settings need to be checked before trading is enabled. The presence of a plan, a contract address or a frontend is not a launch announcement.

[Perps implementation plan](https://github.com/curveyield3/CurveYield-Chain/blob/main/Perps/CurveYield_Perps_Implementation_Plan_v2.md) · [CurveYield Chain](README.md)
