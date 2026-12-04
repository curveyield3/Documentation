# Technical reference: the Omni Adapter and allocation limits

The Omni Adapter connects a vault to supported destinations. It lets a vault use more than one compatible opportunity without requiring a new adapter for every listing. It does not make arbitrary contracts callable as vault destinations.

## Confirm identity before connecting

Check the chain, exact vault asset and destination interface. A Morpho-style market can require an identifier in addition to a contract address. Preserve that identifier: one core lending contract can host multiple markets with the same loan asset.

## Set limits before moving funds

An absolute cap limits a destination to an amount of assets; a relative cap limits its share of the vault. When both apply, a proposed allocation must fit both. Check who can submit, approve or execute each change and whether any waiting period applies. Then compare the destination's recorded exposure and available exit liquidity.

## Know what your deployment supports

Fraxtal documentation records the same-asset discovery and connection flow. The Ethereum interface notes distinguish layout and discovery from full transaction support. CurveYield Chain has its own registry and configuration. Do not treat an address, adapter mode or UI button on one chain as proof of the same behavior on another.

[Marketplace UI and adapter setup](https://github.com/curveyield3/Smart-Contracts/tree/main/CurveYield%20Markets/Marketplace%20Web%20UI) · [Native Markets deployment](https://github.com/curveyield3/CurveYield-Chain/blob/main/Markets/README-v1.md)
