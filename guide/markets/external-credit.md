# External lending and strategy integrations

CurveYield uses external credit systems for different jobs. A vault might supply an asset to a lending market, hold collateral in a borrowing position, or deposit into another vault. Before using the route, find out which of those jobs the external protocol performs.

- **Morpho markets** identify separate loan-asset and collateral combinations. The CurveYield fork has its own market contracts. Seeing a market from upstream Morpho in the opportunity index does not move it into the fork.
- **f(x)/fxMINT** is a borrowing dependency of the public cyvbWBTC implementation. Recovering the collateral can depend on unwinding the associated debt.
- **Euler-style and Curve LlamaLend-style systems** appear in the integration reference. Check the actual vault or market for support on your chain; their mention in the reference does not establish an active connection.

If an external protocol pauses withdrawals or loses liquidity, a CurveYield vault that depends on it can be affected. Check what the vault actually holds instead of relying on the name of a listed integration.

[Original lending integration reference](../../docs/architecture/credit-layer.md#integrated-lending-systems) · [Katana vaults](../vaults/katana-vaults.md) · [CurveYield Markets](README.md)
