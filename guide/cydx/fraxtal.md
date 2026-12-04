# Fraxtal routes and fees

The documented Fraxtal extension connects CYD and CYDx transfer paths to Arbitrum and adds Fraxtal freezer reporting. Each direction has its own message and fee configuration. Public implementation and test records show how the extension is meant to work; they do not confirm that every direction is ready for transfers.

## Read the quote for the exact route

A transfer can have network gas, a messaging charge and a token fee. The fee-enabled design allows both a flat token amount and a percentage. The configured CYD fee goes to a Freezer; the CYDx token fee can be split between the Freezer and Burner. An exemption from the added bridge fee need not exempt the transfer from gas, messaging costs or a separate token fee.

On Fraxtal, native FRAX pays network gas. Check the active quote for any other payment, the token received after fees, and the route status before signing. Do not use figures from an earlier test or deployment package as the current fee schedule.

[CYDx](README.md) · [Fraxtal extension and qualification](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/fraxtal-cydx-extension-v1.md)
