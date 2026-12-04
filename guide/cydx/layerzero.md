# Technical reference: LayerZero, verification and rates

Configured interchain routes use LayerZero V2. Token adapters or remote token contracts handle token balances. Separate application messages can carry a freezer snapshot or a rate. A successful token transfer does not tell you whether a rate or balance report is current.

## Verification and execution

A decentralized verifier network (DVN) checks the source message according to the route's configuration. An executor delivers it to the destination application under the applicable options. These are separate responsibilities. Check the source and destination applications, permitted counterparts, verification settings and delivery state for the exact direction you use.

## Published balances and published rates

A freezer snapshot tells the destination what a particular remote Freezer held. A rate publication tells an integration how much underlying asset a canonical share represented at the time of publication. Neither adds backing to the vault. A source figure, a relay receipt and an accepted destination value answer different questions; check the destination state before using a reported number.

[CYDx](README.md) · [LayerZero implementation reference](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/layerzero-bridge-v1.md) · [Balance reporting](freezer-and-burner.md)
