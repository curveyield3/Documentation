# CurveYield Chain

CurveYield Chain is a network for CurveYield's exchange, lending and vault contracts. It runs Ethereum-compatible smart contracts and settles to Arbitrum One. Its mainnet chain ID is **7333**. Transactions on CurveYield Chain use **CYD** for gas.

## Connect and find your assets

| Wallet field | Value |
|---|---|
| Network | CurveYield Chain |
| Chain ID | 7333 |
| Currency symbol | CYD |
| RPC | https://rpc.curveyield.org |
| Explorer | [scan.curveyield.org](https://scan.curveyield.org/) |

Selecting CurveYield Chain in a wallet does not move any tokens. A bridge transfer is a separate operation. Check both the source and destination networks and make sure you know which token you will receive. Keep some native CYD if you want to transact after arrival.

## What settles to Arbitrum One

CurveYield Chain executes transactions on its own network using Arbitrum Orbit and Nitro. It posts batches of transactions to Arbitrum One. An explorer can show a child-chain transaction before the corresponding parent-chain settlement or bridge exit is complete.

## In this section

- [CYD, wCYD and transaction fees](cyd-and-gas.md)
- [Bridging assets to and from CurveYield Chain](native-bridge.md)
- [Reading the explorer and contract registry](explorer.md)
- [CurveYield Perps: planned native market](perps.md)
- [Technical reference: execution and settlement](settlement.md)

[Mainnet contract registry](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/contract-registry-v1.md) · [CYDx share vault](../cydx/README.md)
