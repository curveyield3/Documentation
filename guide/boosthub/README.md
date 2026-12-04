# BoostHub

BoostHub lets depositors in supported Stake DAO liquid lockers earn boosted locker rewards without locking SDT themselves. You deposit the supported sdToken. BoostHub applies its shared boosting power while your deposit is in the locker.

## How it works

1. You deposit a supported Stake DAO liquid-locker token, such as sdCRV.
2. BoostHub routes the deposit into the corresponding locker and applies its vlBoost balance.
3. The locker earns rewards at the boost available to that route. On compounding routes, the vault harvests rewards and reinvests them in the strategy.

The same vlBoost balance can count toward more than one supported locker. Adding a deposit to one locker does not use up part of the boost balance for the others. The boost a depositor receives still depends on the route and the locker. See [the original BoostHub explanation](../../docs/boosthub.md#one-balance-every-locker) for why sharing one balance matters.

## What you can use today

The public contract list identifies boosted vaults for sdCRV, sdFXN and sdSPECTRA. Check the exact chain, deposit token and exit in the app before approving a deposit. The vault symbol describes the share you receive, not the token you start with.

This section covers the shared boost and compounding where configured. It does not treat retired features or planned rewards named in older documentation as part of today's return.

## In this section

- [Compounding and supported vault shares](compounding.md)
- [Yield looping: what the protections do](yield-looping.md)

[Open BoostHub](https://boosthub.curveyield.com/) · [BoostHub contract references](../../docs/reference/contracts.md#stakedao-boosthub-and-boosted-sd-token-vaults) · [Other yield vaults](../vaults/README.md)
