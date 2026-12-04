> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/boosthub/yield-looping-coming-soon.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

# Yield Looping (Coming Soon)

## The difficulties of yield looping

On a general-purpose lending market, a looped position generally has to be closely monitored, for two reasons.

* **The cost of borrowing catches up.** Borrow cost floats on utilisation, driven by whatever else is happening in that market. Once it climbs past what the collateral earns, every additional loop works against the position instead of for it.
* **Sharp price movements and depegging can cause liquidations.** Collateral values are monitored by oracle tracking every block, so a sharp price movement or sudden depegging event can liquidate users before they have an opportunity to react.

### CurveYield's Yield Looping Markets use specialized contracts in order to provide lenders and borrowers with protective benefits designed to support profitable leveraging and lending.  &#x20;

## Borrow cost is tied to what the vault earns

Borrow cost here isn't set by unrelated demand elsewhere. It's calculated as a **fraction of the vault's own yield**, and it moves mostly with how full the market is.

Generally that fraction runs somewhere around **35% to 80%** in normal operation — borrowing usually costs a minority of what the borrowed assets earn, and the position widens its own margin with every loop. Near 90% capacity it's typically toward the top of that band.

As a market fills further, the fraction climbs sharply. Steepening usually begins around **91–92%** capacity, and crossover — borrow cost passing vault yield — occurs past 94% capacity. At maximum capacity it generally reaches about **2x to 2.5x** the yield rate.

**That crossover is the design working, not breaking.** It's the pressure that pushes borrowers to unwind and pulls new lenders in with a much better return, until capacity comes back down and the fraction falls with it.

## Price moves slowly, by design

The oracle pricing your collateral is rate-limited: it can move only a set percentage per day. That limit is configured per liquid locker, with contract maximums between **0.3% and 5% daily** — **changes to it are timelocked.** It can't be widened out from under a position you already hold.

Where it's set on any given liquid locker is a balance between two sides. A tighter limit gives you more time to respond; a looser one makes lenders more comfortable supplying the capital you're borrowing. **The policy is to keep it as low as the lending side will accept** — the current value for each liquid locker is on its market page.

The consequence is time. A divergence between an sd token and its underlying can't reach your position at once. At a 1% daily limit, a 10% move takes ten days to register in full — and every one of those days is yours to add collateral, unwind a loop, or wait it out.

Nothing about your position moves faster than that.

## Keeping a looped position healthy

Check it about once a month.

That's the whole of it in normal operation. Attention is genuinely called for only after a market has run near maximum capacity for a sustained stretch — and even then, between the capacity curve and the rate-limited oracle, the window to top up or unwind runs **weeks to months**.

Set a monthly reminder and you've done the job.

## Borrowing stablecoins is a different system

You can also borrow stablecoins against a vault token. This is not the market described above and shares none of its structure.

It's ordinary collateralised borrowing. Your debt is in dollars and your collateral isn't, so if the underlying token falls far enough, the position can be liquidated. Neither the yield-linked borrow cost nor the rate-limited oracle applies here.
