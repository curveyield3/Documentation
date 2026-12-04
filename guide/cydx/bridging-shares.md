# Bridging CYDx shares

The native reverse bridge links CYDx on CurveYield Chain to its Arbitrum representation. Going out, it holds canonical shares in escrow and issues the corresponding external shares. On an ordinary return, the bridge burns the Arbitrum token and releases the matching canonical share from escrow. “Burn” on the Arbitrum receipt does not mean the canonical share was destroyed. The [Burner](freezer-and-burner.md) uses a separate path that destroys the matching canonical shares after the bridge completes, without withdrawing the backing wCYD.

## Before moving shares

Check the exact source token, the destination token, the fees and any delay before the destination can be used. A receipt on the sending chain does not establish delivery on the receiving chain. Retain the source transaction hash so you can follow the message.

Other network paths use separate contracts and may use LayerZero. Do not substitute a native bridge address for a route using a different messaging system. To redeem into wCYD, check how to return to the canonical vault; a remote balance alone does not make the canonical assets locally redeemable.

[CYDx](README.md) · [Native reverse bridge design](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/dvn-data-relay-v8.md) · [LayerZero routes](layerzero.md)
