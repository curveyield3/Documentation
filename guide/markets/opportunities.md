# Find and connect opportunities

The opportunity index lists places where a curator may be able to put vault deposits to work. It is useful once your vault has a network and deposit asset. A listing shows a candidate; your vault's positions show where it has actually allocated funds.

## Read a listing

Compare the chain, exact asset address, and identity of the destination. For a lending market, compare the collateral and liquidation rules as well as the supply rate. Reported rates change with borrowing demand and can omit transaction or withdrawal costs.

## Connect a destination

Choose the opportunity and check the connection details. The vault must support the destination's interface and deposit token. Set the permitted allocation and complete any approval or delay the vault requires. Connecting the destination makes it eligible for allocation; funds stay where they are until an authorized allocation moves them.

## When a listing can’t be connected

First check the vault’s network and deposit token address. If those match the listing but the app still does not offer a connection, check whether allocation is enabled for that destination on that deployment. The index can show an opportunity before the vault has an adapter that can deposit into it. If the connection is pending, check whether a cap change is waiting for approval or a timelock rather than trying to connect it again.

[Build a vault](build-a-vault.md) · [Technical adapter reference](omni-adapter.md) · [CurveYield Markets](README.md)
