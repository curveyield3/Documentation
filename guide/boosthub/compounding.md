# Compounding and supported vault shares

With a compounding vault, the strategy collects its rewards and reinvests them. You hold a vault share while that happens. You do not need to claim a reward token and make a new deposit yourself.

| You deposit | Vault share identified in the public register |
|---|---|
| sdCRV | cysdCRV |
| sdFXN | cysdFXN |
| sdSPECTRA | cysdSPECTRA |

A boost changes how much the locker earns. Compounding changes what the vault does with the rewards it collects. The return depends on both the rewards available and what the strategy recovers when it converts them back into the deposit asset. A quoted APR is an annualized rate; APY estimates the effect of reinvesting. Neither tells you what your particular deposit will earn.

## Before switching from a locker

Check whether you are holding the exact sdToken the vault accepts and whether the app offers an exit on that network. The value of your share is measured in the vault's deposit asset. An increase in that value does not prevent the deposit asset itself from falling in price.

[BoostHub](README.md) · [Contract references](../../docs/reference/contracts.md#stakedao-boosthub-and-boosted-sd-token-vaults)
