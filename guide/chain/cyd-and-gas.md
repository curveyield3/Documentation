# CYD, wCYD and transaction fees

On Arbitrum One, CYD is an ERC-20 token with a capped supply. On CurveYield Chain, CYD is the native currency you spend on gas. The network determines which form your wallet holds.

## Why wCYD exists

A smart contract that expects an ERC-20 token can use wCYD, the wrapped version of native CYD on CurveYield Chain. Wrapping changes the form of the token. It does not deposit it into a strategy. Depositing wCYD into the CYDx vault is a different action and returns shares.

## Leave gas for the next transaction

A wCYD balance by itself cannot pay gas on CurveYield Chain. Before wrapping, depositing or bridging, leave enough native CYD for another transaction. When you use a bridge, read the costs and required gas assets on both networks; an app's quoted bridge fee can be separate from gas.

[CurveYield Chain](README.md) · [CYDx](../cydx/README.md)
