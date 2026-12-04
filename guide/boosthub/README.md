# BoostHub

If you hold a supported Stake DAO liquid-locker token such as sdCRV, BoostHub can increase the rewards it earns without asking you to lock SDT yourself. A liquid-locker token gives you exposure to a locked position while the token itself can still be transferred. BoostHub shares the boost delegated from locked SDT across supported lockers.

## How it works

1. You deposit a supported Stake DAO liquid-locker token, such as sdCRV.
2. BoostHub routes your deposit to the corresponding locker and applies its shared boost balance, called **vlBoost**.
3. The locker earns rewards at the boost available to that route. On compounding routes, the vault harvests rewards and reinvests them in the strategy.

The same vlBoost balance can count toward more than one supported locker. Adding a deposit to one locker does not use up part of the boost balance for the others. The boost a depositor receives still depends on the route and the locker. See [the original BoostHub explanation](../../docs/boosthub.md#one-balance-every-locker) for why sharing one balance matters.

## What you can use today

The public contract list identifies boosted vaults for sdCRV, sdFXN and sdSPECTRA. In the app, check the network, the deposit token and how you can withdraw. For example, sdCRV is the deposit token and cysdCRV is the vault share.

This section covers the shared boost and compounding where configured. It does not treat retired features or planned rewards named in older documentation as part of today's return.

## In this section

- [Compounding and supported vault shares](compounding.md)
- [Yield looping: what the protections do](yield-looping.md)

[Open BoostHub](https://boosthub.curveyield.com/) · [BoostHub contract references](../../docs/reference/contracts.md#stakedao-boosthub-and-boosted-sd-token-vaults) · [Other yield vaults](../vaults/README.md)
