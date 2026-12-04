# Bridging assets to and from CurveYield Chain

The native Orbit bridge connects Arbitrum One and CurveYield Chain. Check the asset and direction before sending. Different routes can use different gateways, and travel in the reverse direction need not complete on the same timetable.

## Standard and yield-bearing routes

A standard token route can hold a token on one network and issue its representation on the other. A yield-bearing asset route can add parent-chain custody and a master vault that can deploy backing into a configured strategy. The child asset then represents that route's backing according to its own rules.

Before using a yield-bearing route, check the token it accepts, the child token it delivers, and whether the parent strategy is enabled. A gateway or factory listed in the contract registry does not prove that a particular asset is connected.

## Track both sides

Keep the source transaction hash. Follow the bridge or explorers until the destination transfer or redemption completes. Check the source status and destination token before retrying a transfer that looks delayed. CYDx uses a different path for its canonical shares; see the CYDx section if those are what you intend to move.

[CurveYield Chain](README.md) · [CYDx bridge paths](../cydx/bridging-shares.md)
