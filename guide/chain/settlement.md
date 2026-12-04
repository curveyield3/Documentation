# Technical reference: execution and settlement

CurveYield Chain is an EVM-compatible optimistic L3. It runs on the Nitro stack and uses Arbitrum One as its parent. Transactions execute on the child chain. The sequencer orders transactions, and the parent-chain rollup contracts provide the settlement path.

## Separate the three checks

1. **Child execution:** Check the child-chain receipt for the contract call and resulting events.
2. **Parent posting and settlement:** Check the relevant Arbitrum One evidence for the batch or rollup action. A child receipt alone does not establish parent settlement.
3. **Cross-chain release:** For an exit, track the specific bridge message and its execution or redemption. The route's waiting and execution requirements still apply.

Gas paid by a user on the child chain and the operator's cost to post to the parent are different parts of the system. For integration, read the gas estimate from the active chain and treat any separate bridge cost as its own quote.

[Mainnet registry](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/contract-registry-v1.md) · [CurveYield Chain](README.md)
