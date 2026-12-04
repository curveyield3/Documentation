# Bridging CYDx shares

The native reverse bridge links CYDx on CurveYield Chain to its Arbitrum representation. Going out, it holds canonical shares in escrow and issues the corresponding external shares. Returning, it removes the external representation and releases canonical shares. Ordinary transfers preserve the underlying position.

## Before moving shares

Check the exact source token, the destination token, the fees and any delay before the destination can be used. A receipt on the sending chain does not establish delivery on the receiving chain. Retain the source transaction hash so you can follow the message.

Other network paths use separate contracts and may use LayerZero. Do not substitute a native bridge address for a route using a different messaging system. To redeem into wCYD, check how to return to the canonical vault; a remote balance alone does not make the canonical assets locally redeemable.

[CYDx](README.md) · [Native reverse bridge design](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/dvn-data-relay-v8.md) · [LayerZero routes](layerzero.md)
