# Freezer, Burner and balance reporting

| Component | What happens to the tokens |
|---|---|
| **Freezer** | Holds designated tokens permanently. The tokens remain recorded in custody. |
| **Burner** | Batches designated shares for destruction. The canonical supply changes when the burn completes in the canonical system. |
| **Reporter** | Reads balances at a remote Freezer and publishes them. It does not move the held tokens. |
| **MegaFreezer** | Combines local balances with accepted remote reports and uses the canonical share conversion when accounting for CYDx in asset terms. |

## Read a frozen balance

A report describes balances as of a particular snapshot. It replaces the previous accepted balance for that source rather than adding the same holdings again. Check when it was published. An ordinary bridge escrow balance does not count as frozen, and a burn waiting to complete is not permanent custody. Sending tokens to a Freezer or Burner is not a way to withdraw from the CYDx vault.

[CYDx](README.md) · [Freezer relay and canonical accounting](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/dvn-data-relay-v8.md)
