# Freezer, Burner and balance reporting

| Component | What happens to the tokens |
|---|---|
| **Freezer** | Holds designated tokens permanently. The tokens remain recorded in custody. |
| **Burner** | Batches designated shares for destruction. The canonical supply changes when the burn completes in the canonical system. |
| **Reporter** | Reads balances at a remote Freezer and publishes them. It does not move the held tokens. |
| **MegaFreezer** | Combines local balances with accepted remote reports and uses the canonical share conversion when accounting for CYDx in asset terms. |

## Read a frozen balance

A remote Freezer can receive tokens before the MegaFreezer reflects them. Check the time of the latest accepted report. Each report replaces the previous total for that source. If one report shows 100 CYDx and the next shows 110, the MegaFreezer counts 110 for that source, not 210.

A share locked in bridge escrow still backs an external share, so it does not count as frozen. A share waiting for the Burner to finish is not counted as permanent custody either. To withdraw assets from the vault, use the vault’s redemption route, not the Freezer or Burner.

[CYDx](README.md) · [Freezer relay and canonical accounting](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/dvn-data-relay-v8.md)
