> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/boosthub/five-ways-boosthub-increases-yield.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

# Five Ways BoostHub Increases Yield

vlBoost is one of five mechanisms BoostHub uses to increase the yield on sdToken deposits.

* **vlBoost** — user deposits are backed by BoostHub's vlBoost balance, multiplying the locker rewards they earn.
* **Yield Enhancing Tokens** — some of BoostHub's protocol revenue is converted into permanent liquid locker deposits that distribute additional rewards to BoostHub depositors.
* **Compounding** — vaults contracts compound staking yield automatically, which converts liquid locker staking APR into a higher APY.
* **Yield Looping** — Boosthub vault tokens work as collateral in CurveYields Yield Looping Markets, enabling users to borrow against and leverage their Liquid Locker positions. &#x20;
* **cyGOV Incentives** — CurveYield's Governance token cyGOV is distributed as extra rewards to Boosthub depositors.&#x20;

### Yield Enhancing Tokens

Some of BoostHub's protocol revenue is converted into liquid locker deposits that stay in the pool and keep earning. What they earn goes to BoostHub depositors, on top of what their own deposits earn.\
\
YET earnings stack on top of the boost multiplier. Because they are added to gauge rewards rather than drawn from them, they are not bounded by the gauge's own ceiling — which can potentially increase BoostHub staking yields above the maximum rate Stake DAO lockers provide.

### Compounding

Staked rewards sit in a user's wallet until they act on them. BoostHub's Compounding Vaults reinvest them instead — every reward is converted back into more of the sdToken deposited, so the position grows and the larger position earns more.

That is the difference between an APR and an APY, and it keeps working for as long as the position is held.

### Yield Looping (Coming Soon)

Vault deposits are accepted as collateral in CurveYield lending and borrowing markets. Users can borrow stablecoins or the underlying token that the liquid locker is built on (such as CRV,FXN,FXS) against their position. This gives users the option to leverage their position  and increase their yield. \
\
CurveYields Yield Looping markets are programmed to provide Boosthub leverage loopers with increased yield as long as market borrowing capacity is underneath 94% utilization. When above 94% utilization, the cost to borrow will typically exceed yield generated, resulting in negative yield until market utilization decreases to under 94%.&#x20;

### cyGOV Incentives (Coming Soon

CurveYield Protocol smart contracts and Treasury are owned by an Aragon DAO governed by cyGOV stakers. \
\
cyGOV stakers also receive a share of CurveYield Protocol and Treasury revenue that increases over time. \
\
Boosthub depositers can stake their compounding vault tokens to earn cyGOV rewards.&#x20;
