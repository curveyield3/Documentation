# Technical reference: checking permissions

Start with a chain ID, a contract address and the action you want to understand. Identify whether the action is controlled by an owner, a role, a Safe, a timelock or a cross-chain receiver. An address authorized to harvest rewards need not be authorized to change the strategy.

## Follow authority to the contract that acts

1. **Identify the entry point.** If you interact with a proxy, check the implementation and the contract or role that can upgrade it.
2. **Read the permission for that action.** Check the owner or role assignment at the deployed address. For a Safe, inspect its approval threshold and any enabled modules relevant to execution.
3. **Check timing and the destination.** If a timelock or interchain message is required, find the queued action and the final execution record. A vote or source-chain approval is not the destination transaction.
4. **Read the resulting configuration.** After execution, verify the setting at the product contract. A successful governance transaction can complete one step without changing the product yet.

[Governance](README.md) · [Mainnet registry](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/contract-registry-v1.md)
