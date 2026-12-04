# Reading the explorer and contract registry

The [CurveYield explorer](https://scan.curveyield.org/) lets you check transactions, contracts and blocks. The RPC is the address your wallet or application uses to read the chain and send signed transactions. If two apps disagree, check their chain IDs before comparing results.

## What you can verify

- **Transaction status:** Open the hash and read the result and relevant token transfers. A successful call to a bridge on the source chain does not show that the destination has delivered the asset.
- **Contract identity:** Compare the address with the registry for that chain and feature. A displayed token name or logo is not enough to identify it.
- **Source verification:** A verified contract lets you inspect the published code. For an upgradeable contract, check the implementation the proxy currently uses. Verification does not certify the contract as safe or establish that an audit covered the current version.

[Mainnet registry](https://github.com/curveyield3/CurveYield-Chain/blob/main/docs/contract-registry-v1.md) · [Explorer source](https://github.com/curveyield3/CurveYield-Chain/tree/main/scan) · [CurveYield Chain](README.md)
