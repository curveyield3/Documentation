# Deployment and risk reference

**Documentation snapshot: December 4, 2026.**

A repository describes code. A deployment record tells you where that code was installed. The app and chain can tell you whether a particular route is available now. Use all three when the difference affects what you receive or whether you can withdraw.

## Find the right record

| System | What the documentation establishes | What to check before use |
|---|---|---|
| [BoostHub](boosthub/README.md) | Public references list supported boosted sdToken vaults. Protected looping has a separate design. | Exact asset, active route, reward handling and withdrawals. |
| [Yield Vaults](vaults/README.md) | Public references identify cycvxCRV and core cyavKAT. The Katana cyvbWBTC source describes a vbWBTC route with borrowing. | Vault version, deposit token, strategy positions and enabled exits. |
| [DEX](dex/README.md) | Original Base references and a separate native DEX registry. | Network, pool address and type, available liquidity, quote and hook. |
| [Markets](markets/README.md) | Fraxtal implementation and native chain contracts are documented. Discovery and setup screens can be present without execution support. | Network, market ID, exact asset, enabled model, adapter and limits. |
| [Chain](chain/README.md) | Mainnet 7333 has a contract registry. Perps is a blueprint. | Chain ID, contract address, bridge delivery and finality. |
| [CYDx](cydx/README.md) | Canonical and Arbitrum contracts are listed. Other pathways have their own implementation and qualification records. | Direction, share representation, redemption path, fee and destination delivery. |
| [Governance](governance/README.md) | Native Safe infrastructure is recorded. Other control paths depend on the contract and chain. | Current owner or role, thresholds and any delay. |
| [Security](../docs/safety.md) | The public docs describe the audit process. Individual reports identify the scope and version reviewed. | Match the report to the exact code and deployment you are evaluating. |

## Four questions to ask before approving a transaction

1. **Which chain and contract receive the approval?** Compare the exact address with the deployment reference for the route.
2. **What will the contract take and what will it return?** Check the token, amount and quote. Gas, a pool fee and a vault exit fee can be separate costs.
3. **What happens if you leave now?** Find the exit, check its available liquidity, and check whether you need to wait or cross another chain.
4. **What can change after you deposit?** Read the route's borrowing rates, oracle, adapter, bridge and administrative permissions where applicable.

[Public risk explanations](../docs/reference/risks.md) · [Native contract registry](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/contract-registry-v1.md) · [Documentation home](README.md)
