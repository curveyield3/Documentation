# Build a vault without code

An Omni vault can put one deposit token to work in several places. For example, a curator can connect a vault that accepts frxUSD to more than one compatible frxUSD lending market on the same chain. The depositors hold a share of the curator's vault while the curator manages the allocation.

## Set up the vault

1. **Pick the network and deposit asset.** Use the address as well as the symbol; two tokens called USDC can be different assets.
2. **Set the roles and fees.** The setup shows the roles supported by the selected factory. Decide who can set strategy policy and who can move funds within it. Check what fee is charged, what it is charged on, and who receives it.
3. **Create the vault and connect its adapter.** Complete the setup steps shown for the network. Creating a vault gives it an address and share token; it does not put capital into a strategy.
4. **Connect and cap destinations.** Choose compatible opportunities and approve how much the vault may allocate. An allocation is a separate action.

## Plan for exits before allocating

A destination can be profitable on paper and still have too little liquid capital to pay a large exit. Decide how much the vault should keep ready to withdraw and which positions it can unwind first. If others deposit, the vault's withdrawal capacity depends on these choices.

[Find and connect opportunities](opportunities.md) · [CurveYield Markets](README.md)
