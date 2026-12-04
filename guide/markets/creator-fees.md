# Market creator fees

A supported market can record a creator and a payout recipient. When the lending market accrues fees, its fee splitter accounts for the creator's portion separately from CurveYield's portion. The payout recipient can be a different address from the account that creates the market.

## What a creator should check

Review three things at creation: the market fee, the share of that fee assigned to the creator, and the address entitled to receive it. The market fee and the creator's share of that fee are different figures. A listed market with no activity may accrue nothing. These fees are accounted for by the lending contracts and do not depend on a trade taking place on CurveYield DEX.

[Create a market](create-a-market.md) · [Fee splitter and owner contract sources](https://github.com/curveyield3/Smart-Contracts/tree/main/Markets/Custom%20Deployed%20Market%20Contracts/fraxtal)
