# Deposits, rewards and share value

The CYDx vault takes wCYD. It issues shares based on the vault's conversion at the time of deposit. When you redeem, the conversion can have changed. Do not assume one CYDx is always worth one CYD.

## How rewards reach a share

When the vault receives rewards, its contracts can release them into share accounting over a configured period. A balance moving into the vault does not mean the full reward is available to each share immediately. A redemption quote also reflects the applicable route conditions and fees.

## When CYDx is on another chain

Only the canonical vault determines the asset/share conversion. A remote token represents shares, not a second allocation of backing assets. A local market price can differ from the canonical conversion, and an integration can show a published rate that has not yet caught up. Check the chain and the source of the displayed rate before using it.

[CYDx](README.md) · [Reward unlocking and share accounting](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/dvn-data-relay-v8.md)
