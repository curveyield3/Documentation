# Hidden Docs Info

This is an archival transcription of the 22 pages in the five sections marked **hidden from navigation** in the [CurveYield GitBook](https://docs.curveyield.com/). GitBook still makes these pages public. The archive preserves the source text, including older product descriptions; for the current feature set, see [Protocol Features](PROTOCOL-FEATURES.md).

- [CurveYield DEX](#hidden-curveyield-dex) (4 pages)
- [Architecture](#hidden-architecture) (6 pages)
- [Products](#hidden-products) (8 pages)
- [Economics](#hidden-economics) (1 pages)
- [Reference](#hidden-reference) (3 pages)

<a id="hidden-curveyield-dex"></a>

## CurveYield DEX

- [Why CurveYield Is Different](#hidden-curveyield-dex-why-curveyield)
- [Executive Summary](#hidden-curveyield-dex-curveyield-summary)
- [Proven Primitives, Adaptive Innovation](#hidden-curveyield-dex-proven-primitives)
- [DEX Overview](#hidden-curveyield-dex-protocol-overview)

<a id="hidden-curveyield-dex-why-curveyield"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/curveyield-dex/why-curveyield.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Why CurveYield Is Different

DeFi does not have a shortage of places to deposit capital. It has a coordination problem.

Liquidity is spread across pools, vaults, credit markets, bridges, treasuries, and reward systems that often operate as separate products. CurveYield connects those surfaces so productive assets, fees, incentives, and ownership can be routed through one DAO-controlled liquidity stack.

#### Productive liquidity

CurveYield starts with the asset and asks what useful roles it can safely support.

A single position may deepen a market, earn swap fees, hold yield-bearing assets, support a vault strategy, serve as approved collateral, contribute to stable liquidity, or become part of protocol-owned liquidity. Not every position should do every job, and each route requires its own risk controls.

#### Protocol-owned liquidity

Many protocols spend incentives to rent liquidity. CurveYield is designed to help protocols convert pool economics, treasury assets, and approved incentive programs into long-term liquidity ownership.

Protocol-owned liquidity can deepen markets, earn LP fees, support token liquidity, and build balance-sheet assets. Details are maintained in [Protocol-Owned Liquidity](https://docs.curveyield.com/products/protocol-owned-liquidity.md).

#### Yield-bearing collateral

CurveYield focuses on productive collateral: vault shares, yield-bearing LP tokens, liquid-locker assets, boosted staking derivatives, and other assets that can continue earning while supporting approved credit markets.

Borrowing against productive collateral can improve capital efficiency, but it introduces liquidation, oracle, liquidity, and strategy risk. Credit-market details are maintained in [cyUSD and Credit Systems](https://docs.curveyield.com/products/cyusd-and-credit-systems.md).

#### DAO-controlled infrastructure

CurveYield is designed so production control routes through DAO-governed infrastructure rather than private operator wallets after deployment and configuration are complete.

DAO-controlled ownership matters because fee routes, vault permissions, bridge settings, treasury assets, incentives, and risk parameters determine where system value flows. Governance and automation details are maintained in [Governance and Automation](https://docs.curveyield.com/architecture/governance-and-automation.md).

#### Proven primitives

CurveYield does not try to rewrite every DeFi primitive from scratch. The protocol uses mature open-source architectures where they fit and adds CurveYield-specific coordination around fee routing, treasury ownership, yield-bearing collateral, compounding, cross-chain accounting, and DAO-controlled value distribution.

The objective is not to replace leading DeFi primitives. It is to make compatible primitives work together more coherently. Reference primitives and adaptation posture are maintained in [Proven Primitives, Adaptive Innovation](https://docs.curveyield.com/curveyield-dex/proven-primitives.md).

#### Operating standard

CurveYield uses automation, simulations, monitoring, and AI-assisted tooling to reduce operating overhead. Production decisions still depend on public source code, contract verification, testing, live monitoring, governance review, and documented risk controls.

The protocol does not promise fixed returns, token price appreciation, or risk-free yield. Its core claim is narrower and stronger: coordinated liquidity infrastructure can route real DeFi activity more efficiently than isolated products.

<a id="hidden-curveyield-dex-curveyield-summary"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/curveyield-dex/curveyield-summary.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Executive Summary

CurveYield is DAO-controlled liquidity infrastructure combining AMMs, vaults, credit markets, and protocol-owned liquidity.

The protocol is built around a simple thesis: liquidity becomes more valuable when it can support trading, earn yield, serve as collateral, deepen markets, and accumulate under DAO-controlled ownership without fragmenting across separate systems.

#### Core product areas

| Area                                                                                               | Role                                                                                                                                   |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| [CurveYield DEX](https://docs.curveyield.com/products/curveyield-dex.md)                           | Balancer V3-style pool infrastructure with CurveYield-specific fee routing, pool creation, settlement, and permanent liquidity systems |
| [Yield Vaults](https://docs.curveyield.com/products/yield-vaults.md)                               | Tokenized strategies that package staking, reward harvesting, compounding, and keeper execution into user-facing vault shares          |
| [cyUSD and Credit Systems](https://docs.curveyield.com/products/cyusd-and-credit-systems.md)       | Stable liquidity and productive-collateral markets released on a market-by-market basis                                                |
| [Protocol-Owned Liquidity](https://docs.curveyield.com/products/protocol-owned-liquidity.md)       | DAO-owned and partner-owned liquidity positions designed to reduce dependence on temporary incentives                                  |
| [Cross-Chain Layer](https://docs.curveyield.com/architecture/cross-chain-layer.md)                 | Bridge and rate-publishing infrastructure for yield-bearing vault assets                                                               |
| [Governance and Automation](https://docs.curveyield.com/architecture/governance-and-automation.md) | DAO ownership, keeper execution, monitoring, and bounded automation                                                                    |

#### Current public status

Live products, deployed contracts, and pending systems are tracked in [Product Status](https://docs.curveyield.com/reference/product-status.md) and [Contracts](https://docs.curveyield.com/reference/contracts.md). Users should treat those pages as the source of truth for public deployments.

#### Why it matters

* Capital can do more than one job when pools, vaults, credit markets, and treasury routes are designed together.
* Protocols can build owned liquidity instead of relying only on temporary emissions.
* Revenue can be routed through DAO-controlled infrastructure instead of leaking across isolated products.

CurveYield does not promise fixed returns. It coordinates real DeFi revenue sources and documents the risks, dependencies, and deployment status for each product line.

#### Reference links

* [Product Status](https://docs.curveyield.com/reference/product-status.md)
* [Contracts](https://docs.curveyield.com/reference/contracts.md)
* [Risks](https://docs.curveyield.com/reference/risks.md)
* [CurveYield DEX](https://docs.curveyield.com/products/curveyield-dex.md)

<a id="hidden-curveyield-dex-proven-primitives"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/curveyield-dex/proven-primitives.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Proven Primitives, Adaptive Innovation

CurveYield's architecture is intentionally reference-based where mature DeFi infrastructure already exists.

That does not mean blind copying. It means CurveYield avoids unnecessary rewrites of mature DeFi infrastructure and focuses innovation on the coordination layer around those primitives.

#### Why this matters

AMM math, vault accounting, bridge messaging, lending-market design, reward distribution, and DAO governance are all complex systems. Rewriting them from scratch creates unnecessary risk when strong open-source foundations already exist.

CurveYield takes a different path:

1. Use proven primitives where they fit.
2. Keep core logic close to the upstream design when safety depends on it.
3. Add CurveYield-specific contracts around those systems for fee routing, treasury ownership, yield-bearing collateral, automated compounding, cross-chain accounting, and DAO-controlled value distribution.

#### Reference primitives

| Primitive                                 | Reference protocol or pattern | CurveYield use                                                             | Modification level                                                                                                            |
| ----------------------------------------- | ----------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Balancer V3-style pools                   | Balancer                      | Flexible weighted, stable-style, and multi-token liquidity                 | Core pool behavior intended to remain close to upstream; CurveYield adds factory, fee, routing, and settlement infrastructure |
| Curve-style liquidity mechanics           | Curve                         | Peg support, stable liquidity, and lending-market references               | Used where Curve-style pools or market patterns fit the asset                                                                 |
| Yearn V3-style vaults                     | Yearn                         | ERC4626 vault shares, strategy reporting, profit accounting, and migration | Strategy-specific custom logic around proven vault accounting                                                                 |
| IPOR Fusion-style vault routes            | IPOR                          | Controlled strategy execution, balance accounting, and route permissions   | Route-specific modules and governance-managed substrates                                                                      |
| StakeDAO / Convex-style boost aggregation | StakeDAO and Convex           | BoostHub and boosted sd-token vault designs                                | Adapted to CurveYield vault, pool, and future collateral flows                                                                |
| Frax / LayerZero V2 bridge pattern        | Frax and LayerZero            | Cross-chain vault asset movement with rate publishing                      | Fee-enabled wrappers and CurveYield-owned configuration around the bridge path                                                |
| LlamaLend-style markets                   | Curve                         | Isolated credit-market design and soft-liquidation references              | Used where market-specific risk controls support the collateral                                                               |
| Aragon / Safe governance                  | Aragon and Safe               | DAO ownership, proposal execution, and cross-chain control paths           | CurveYield-specific ownership routing and operational procedure                                                               |

#### Where CurveYield innovates

CurveYield's contribution is not claiming to have invented every primitive in isolation.

The edge is integration. CurveYield combines strong AMM, vault, lending, bridge, reward, and governance primitives, then coordinates how revenue moves through pools, vaults, credit markets, cross-chain assets, partner programs, treasury strategies, and permanent liquidity.

That is the core innovation: not another isolated primitive, but a system that makes existing primitives reinforce one another.

#### Risk posture

Using mature systems can reduce unnecessary reinvention, but it does not remove risk. Every adapted system creates integration risk, permission risk, dependency risk, oracle risk, and upgrade risk.

CurveYield's standard is to keep proven core logic intact where possible, isolate custom behavior in external modules, make ownership and fee routing transparent, and route production control through DAO-governed infrastructure.

<a id="hidden-curveyield-dex-protocol-overview"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/curveyield-dex/protocol-overview.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### DEX Overview

CurveYield 2.0 is organized as modular liquidity infrastructure. Each layer can operate independently, but the system is designed so compatible layers reinforce one another.

#### Five-layer model

| Layer                        | Function                                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Liquidity Layer              | CurveYield DEX pools, pool creation, routing, settlement, creator fees, partner fees, and permanent liquidity |
| Vault Layer                  | Tokenized strategies that automate staking, reward collection, compounding, and strategy accounting           |
| Credit Layer                 | Lending and borrowing markets for approved productive collateral                                              |
| Cross-Chain Layer            | Vault-asset bridging and rate publishing across supported EVM chains                                          |
| Governance and Revenue Layer | DAO ownership, treasury routing, incentives, automation, and risk-parameter control                           |

#### System flow

```
Users / Protocols / DAO
        |
        v
CurveYield DEX  <---->  Vault Layer  <---->  Credit Layer
        |                    |                  |
        v                    v                  v
Fee Settlement       Yield Strategies      Lending Markets
        |                    |                  |
        v                    v                  v
Permanent POL       Keepers / BoostHub     cyUSD / Borrow Liquidity
        |                    |                  |
        +----------> DAO Treasury <---------+
                         |
                         v
              Cross-Chain Governance
              Cross-Chain Vault Assets
```

#### Product interaction

CurveYield does not require every product to use every layer. A pool can exist without a credit market. A vault can operate before it becomes collateral. A bridge route can support selected vault assets. A partner integration can use only the pieces it needs.

The system becomes more powerful when compatible layers are connected: vault shares can become pool assets, pool assets can become collateral, fees can build permanent liquidity, and DAO-owned positions can support deeper markets.

#### User groups

| Group               | Main use                                                                                                                     |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Users               | Access pools, vault shares, credit positions, and reward streams without manually operating every strategy step              |
| Liquidity providers | Provide liquidity to pools that may include incentives, yield-bearing assets, creator economics, or protocol-owned liquidity |
| Partner protocols   | Launch pools, build owned liquidity, route treasury assets, and connect productive assets into CurveYield infrastructure     |
| DAO participants    | Govern fees, treasuries, risk parameters, ownership paths, incentives, and product deployment priorities                     |

#### How to read these docs

The [Executive Summary](https://docs.curveyield.com/curveyield-dex/curveyield-summary.md) gives the shortest overview. Product pages explain specific systems. [Product Status](https://docs.curveyield.com/reference/product-status.md), [Contracts](https://docs.curveyield.com/reference/contracts.md), and [Risks](https://docs.curveyield.com/reference/risks.md) are the source-of-truth reference pages for deployment status, public addresses, and risk disclosure.

<a id="hidden-architecture"></a>

## Architecture

- [System Architecture](#hidden-architecture-system-architecture)
- [Liquidity Layer](#hidden-architecture-liquidity-layer)
- [Vault Layer](#hidden-architecture-vault-layer)
- [Credit Layer](#hidden-architecture-credit-layer)
- [Cross-Chain Layer](#hidden-architecture-cross-chain-layer)
- [Governance and Automation](#hidden-architecture-governance-and-automation)

<a id="hidden-architecture-system-architecture"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/architecture/system-architecture.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### System Architecture

CurveYield 2.0 is built as modular liquidity infrastructure.

The system uses proven DeFi primitives as foundations and adds CurveYield-specific coordination around economics, ownership, automation, and cross-chain accounting.

#### Core architecture

```
Users / Protocols / DAO
        |
        v
CurveYield DEX  <---->  Vault Layer  <---->  Credit Layer
        |                    |                  |
        v                    v                  v
Fee Settlement       Yield Strategies      Lending Markets
        |                    |                  |
        v                    v                  v
Permanent POL       BoostHub / Keepers     cyUSD / Borrow Liquidity
        |                    |                  |
        +----------> DAO Treasury <---------+
                         |
                         v
              Cross-Chain Governance
              Cross-Chain Vault Assets
```

#### Liquidity Layer

The liquidity layer is the market surface of CurveYield.

CurveYield DEX is designed around unmodified Balancer V3-style pool contracts and adds CurveYield support contracts for pool creation, fee policy, settlement, creator fees, partner fees, routing, and permanent protocol-owned liquidity. Public contract references will be updated as each CurveYield-owned deployment is finalized.

#### Vault Layer

The vault layer turns complex strategies into simpler user-facing shares.

Yearn V3-style vaults provide standard ERC4626 accounting and strategy migration. IPOR Fusion-style vaults provide controlled route execution through fuses, balance fuses, price feeds, substrates, and governance-managed permissions.

#### Credit Layer

The credit layer increases capital efficiency by allowing approved productive collateral to support borrowing markets.

Collateral can include vault shares, yield-bearing LP tokens, liquid locker tokens, and other productive positions where pricing, liquidity, and liquidation assumptions are strong enough.

#### Cross-Chain Layer

The cross-chain layer extends CurveYield vault assets across supported EVM chains.

The bridge design uses a Frax-style LayerZero V2 OFT/adapter model and adds rate publishing so remote chains can understand vault PPS and underlying value without duplicating every pricing route locally.

#### Governance and Automation Layer

CurveYield is designed for DAO-controlled ownership with automation handling routine execution.

Governance controls system parameters, treasuries, fee routing, risk settings, incentive policies, and ownership paths. Keepers handle bounded operations such as harvesting, compounding, fee settlement, reward mode selection, rate publication, and gas top-ups.

#### Revenue flow

CurveYield can route value from pools, vaults, credit markets, bridge activity, partner programs, treasury positions, and approved automation. The canonical economic model is maintained in [Revenue and Tokenomics](https://docs.curveyield.com/economics/revenue-and-tokenomics.md).

#### Design principle

CurveYield does not need every product to use every layer. The architecture is modular. A pool can exist without a credit market. A vault can exist before it becomes collateral. A bridge route can support selected vault assets. A partner integration can use only the pieces it needs.

The advantage appears when compatible layers are connected and the same liquidity becomes useful across trading, yield, credit, treasury, and governance surfaces.

<a id="hidden-architecture-liquidity-layer"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/architecture/liquidity-layer.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Liquidity Layer

The Liquidity Layer is CurveYield DEX.

CurveYield DEX is designed around unmodified Balancer V3-style pool contracts, with CurveYield-specific factory, fee, routing, and settlement infrastructure. CurveYield's innovation is the economic layer around those pools: fee routing, creator economics, partner revenue, permanent protocol-owned liquidity, settlement automation, yield-bearing asset support, and DAO-controlled incentives.

#### AMM foundation

CurveYield uses Balancer-style infrastructure for flexible pool design:

* weighted pools;
* stable-style pools;
* multi-token liquidity;
* pool shares / BPT-style accounting;
* swap routing;
* pool creation through CurveYield wrappers.

Keeping core AMM behavior close to mature Balancer V3-style infrastructure preserves proven pool mechanics while allowing CurveYield to innovate around value routing and liquidity ownership.

#### CurveYield economic layer

CurveYield adds support contracts for:

* pool fee policy;
* admin/protocol fee routing;
* creator fee routing;
* partner frontend economics;
* permanent protocol-owned liquidity;
* fee settlement;
* routing and pool discovery;
* DAO-owned liquidity accumulation.

#### Fee model

CurveYield pool fees are documented in [CurveYield DEX](https://docs.curveyield.com/products/curveyield-dex.md). All fee percentages in CurveYield pool policy refer to generated swap-fee revenue, not the full swap amount.

#### Permanent protocol-owned liquidity

CurveYield pools can route value into long-term DAO-owned liquidity positions. The canonical explanation is maintained in [Protocol-Owned Liquidity](https://docs.curveyield.com/products/protocol-owned-liquidity.md).

#### Yield-bearing pool assets

CurveYield is designed to support productive assets inside pools: vault shares, liquid locker tokens, boosted staking derivatives, yield-bearing stable assets, and other approved rate-aware assets.

Rate-aware assets require correct pricing. Stable-style pools can use rate providers where appropriate. Weighted pools generally use direct token weighting and do not rely on rate-provider behavior in the basic CurveYield pool design.

#### Incentive support

Approved protocol pools may qualify for DAO-funded incentive policies. Current policy details and caps are maintained in [CurveYield DEX](https://docs.curveyield.com/products/curveyield-dex.md) and [Revenue and Tokenomics](https://docs.curveyield.com/economics/revenue-and-tokenomics.md).

#### Arbitrage-aware execution

AMMs require arbitrage to keep prices efficient. In many systems, all arbitrage value leaves with external bots.

CurveYield's design direction includes hooks, routing logic, and protocol-aligned automation that can improve execution, rebalance markets, and retain some value for LPs, the DAO, or permanent liquidity where deployed. This is a design objective and depends on pool design, competition, gas costs, liquidity depth, oracle behavior, and execution quality.

<a id="hidden-architecture-vault-layer"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/architecture/vault-layer.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Vault Layer

The Vault Layer turns complex DeFi strategies into simpler deposit tokens.

Users deposit an asset into a CurveYield vault and receive vault shares. The vault and strategy system handles staking, reward claiming, compounding, route management, fee accounting, and automation.

CurveYield uses two vault framework families.

#### Vault family status

| Vault family                 | Purpose                                                                                                    | Public status   |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------- | --------------- |
| StakeDAO BoostHub vaults     | Boosted liquid-locker vault strategies for `sdCRV`, `sdFXN`, and `sdSPECTRA`                               | Live / Deployed |
| QuickSwap Merkl strat vaults | Reward-harvesting vaults for QuickSwap strat products such as `cystratUSD`, `cystratETH`, and `cystratBTC` | Live / Deployed |
| Convex `cvxCRV` vault        | Auto-compounding `cycvxCRV` vault                                                                          | Live / Deployed |
| IPOR Fusion route vaults     | Controlled route execution for specialized collateral and strategy paths                                   | Route-specific  |

#### Yearn V3-style ERC4626 vaults

Yearn V3-style vaults provide a standard user-facing vault layer:

* ERC4626-compatible share accounting;
* strategy allocation;
* profit reporting;
* profit unlock smoothing;
* strategy migration without replacing the vault token;
* automated reward harvesting and compounding.

This framework is used for vaults where simple ERC4626 accounting and strategy migration are the right fit.

#### IPOR Fusion-style vaults

IPOR Fusion-style vaults are used for controlled route systems where every external position needs explicit execution, accounting, pricing, and permission paths.

An IPOR-style vault route includes:

* a user-facing PlasmaVault-style vault;
* execution fuses for protocol actions;
* balance fuses for accounting;
* price oracle middleware;
* market substrates / allowlists;
* withdrawal routes;
* reward claim managers;
* keeper automation.

This model keeps user deposits inside structured vault accounting while strategy-specific behavior is isolated behind approved route modules.

#### StakeDAO BoostHub vault family

The first major boosted vault family is built around CurveYield StakeDAO BoostHub.

Supported designs include:

* `cysdCRV`;
* `cysdFXN`;
* `cysdSPECTRA`.

These vaults deposit StakeDAO liquid-locker assets into CurveYield strategies, route through BoostHub, stake into the relevant StakeDAO gauges, apply delegated `vlSDT` boost where available, harvest rewards through keeper-controlled flows, compound rewards, and report yield through standard vault accounting.

#### Other vault families

CurveYield vault work also includes or explores:

* Base reward-harvesting vault designs such as `cystratUSD`, `cystratETH`, and `cystratBTC`;
* Convex `cvxCRV` auto-compounding with reward-mode optimization;
* IPOR Fusion route vaults for specialized collateral and leverage strategies;
* yield-bearing BTC, ETH, stablecoin, RWA, and partner-asset strategies where risk review supports them.

#### Vault economics

CurveYield vault fees can include deposit fees, withdrawal fees, management fees, performance fees, or strategy-specific route fees. Exact fee design is documented per vault rather than generalized across all vaults.

Fees may be used to offset entry/exit costs, fund keepers, route value to the treasury, support vault PPS, or compensate the DAO for strategy management.

#### Vault risk reference

A vault share is not a fixed-yield product. It is a claim on an automated strategy whose value depends on the assets and routes used by that strategy.

System-wide and vault-specific risk categories are maintained in [Risks](https://docs.curveyield.com/reference/risks.md). Product pages only list risks that are unique to a vault family.

<a id="hidden-architecture-credit-layer"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/architecture/credit-layer.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Credit Layer

The CurveYield Credit Layer increases capital efficiency by supporting lending and borrowing markets for productive collateral.

The core opportunity is yield-bearing collateral. Many DeFi lending systems accept assets primarily based on price and liquidity. CurveYield focuses on assets that may also produce income while serving as collateral: vault shares, yield-bearing LP tokens, liquid locker tokens, boosted staking derivatives, yield-bearing stable assets, and other productive positions.

A user may hold a productive asset, borrow against it, and redeploy borrowed liquidity into another approved route. Conservative use can improve liquidity and capital usage. Aggressive use can create higher capital-efficiency opportunities while magnifying liquidation, oracle, slippage, and borrow-rate risk.

#### Design goals

The Credit Layer is designed to:

* let users access liquidity without fully exiting productive positions;
* create lending interest revenue for depositors, cyUSD liquidity systems, or approved treasury routes;
* support yield-bearing LP tokens and vault shares as collateral where pricing is robust;
* let the CurveYield treasury deploy stable liquidity into lending markets where risk policy allows;
* support strategy routes that combine vault yield, LP yield, borrowing, compounding, and incentive capture;
* give partner protocols a path to lending markets around their productive assets.

#### Integrated lending systems

CurveYield can use different lending systems for different assets and risk models.

Potential and developed integrations include:

* **Euler-style markets** for isolated lending routes and collateral-specific borrowing;
* **Morpho-style markets** for isolated collateral/loan pairs and strategy-specific borrow liquidity;
* **f(x)/fxMINT-style systems** where minting, leverage, or yield-bearing stable assets fit the collateral model;
* **LlamaLend-style markets** where isolated market design and soft-liquidation mechanics are appropriate;
* **CurveYield cyUSD markets** where CurveYield supplies stablecoin liquidity, earns lending interest, and manages peg/liquidity infrastructure through approved risk controls.

Each market is evaluated independently based on collateral type, borrow asset, oracle route, LTV, liquidation model, liquidity source, withdrawal path, and public status.

#### Yield-bearing collateral

Yield-bearing collateral introduces accounting requirements that simple collateral does not.

Important collateral details include:

* underlying asset;
* yield source;
* accrual method: price-per-share, rebasing balance, reward claims, or external accounting;
* pricing route;
* liquidation liquidity;
* vault, gauge, bridge, pool, or external strategy dependencies;
* withdrawal delays, penalties, or liquidity constraints;
* cross-chain rate update dependencies.

Examples of collateral categories CurveYield may support include:

* ERC4626 vault shares;
* IPOR PlasmaVault shares;
* CurveYield pool BPT;
* Curve or Balancer-style LP tokens;
* StakeDAO and Convex liquid locker assets;
* yield-bearing BTC or ETH wrappers;
* yield-bearing stablecoin wrappers;
* partner protocol vault or LP positions.

#### Capital efficiency

The Credit Layer can create higher capital-efficiency opportunities when productive collateral, borrow liquidity, incentives, and compounding all align. These returns are not created from nothing. They may come from a combination of:

* base yield of the collateral;
* LP fees;
* borrowed liquidity redeployed into another productive route;
* reward emissions from external protocols;
* arbitrage or rebalance value;
* lending incentives;
* fee rebates or reimbursements;
* recursive exposure within approved LTV limits.

Borrowing against productive collateral can magnify losses. Credit-market risks are maintained in [Risks](https://docs.curveyield.com/reference/risks.md).

#### cyUSD support system

cyUSD is the CurveYield USD system. Its role in the Credit Layer is to provide or coordinate stable liquidity for approved borrowing markets and earn interest from those markets when risk parameters allow.

The cyUSD system may include:

* collateralized borrowing;
* peg support infrastructure;
* Curve-style or LlamaLend-style market designs where appropriate;
* peg keepers and liquidity support;
* liquidation protection or soft-liquidation-inspired protections where possible;
* vault and staking integrations;
* treasury-managed liquidity deployment.

cyUSD borrowing, peg keepers, liquidation protection, and cyUSD lending markets are released market by market and should be checked against the public product-status and contract-reference pages before use.

#### Market transparency

Public credit markets should be described with:

| Field               | Description                                                                                                    |
| ------------------- | -------------------------------------------------------------------------------------------------------------- |
| Status              | Live, Built / Testing, Designed / Pending, Research, or Suspended                                              |
| Collateral asset    | Chain, yield source, underlying asset, and address when public                                                 |
| Borrow asset        | Source of liquidity and interest-rate model                                                                    |
| Oracle route        | PPS source, rate provider, primary/fallback oracle, and stale-rate handling                                    |
| LTV and liquidation | Maximum LTV, liquidation threshold, liquidation model, and caps                                                |
| Strategy use        | Manual borrowing, vault-managed borrowing, or both                                                             |
| Risk reference      | Link to the relevant product page and the central [Risks](https://docs.curveyield.com/reference/risks.md) page |

<a id="hidden-architecture-cross-chain-layer"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/architecture/cross-chain-layer.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Cross-Chain Layer

CurveYield 2.0 uses a Frax-style LayerZero V2 OFT/adapter bridge design for yield-bearing vault assets.

CurveYield did not fork LayerZero core contracts. The bridge architecture follows the Frax LayerZero V2 pattern because it fits multi-token OFT bridging and remote messaging for vault assets better than a narrow single-token bridge path.

#### Bridge model

The bridge model uses:

* **Origin chain vault token:** an adapter-style contract for the original vault token;
* **Remote chain representation:** an OFT-style token on the destination chain;
* **Deployment pattern:** one adapter/OFT pair per supported vault token;
* **Endpoint:** LayerZero V2 Endpoint on Ethereum/Base at `0x1a44076050125825900e736c501f859c50fE728c`;
* **Ethereum EID:** `30101`;
* **Base EID:** `30184`.

CurveYield wrapper contracts add fee logic and ownership/configuration controls without rewriting the underlying Frax/LayerZero design.

#### Bridge fees

The bridge fee model has three parts:

1. LayerZero V2 native messaging fee from `quoteSend`.
2. Extra owner-configurable native ETH fee.
3. Owner-configurable token-denominated basis-point fee.

Prepared default values:

| Fee                  | Default            | Hard cap          |
| -------------------- | ------------------ | ----------------- |
| Extra native ETH fee | `0.001 ETH`        | `0.0025 ETH`      |
| Token fee            | `15 bps` / `0.15%` | `50 bps` / `0.5%` |

The fee recipient is configurable and belongs in DAO-approved treasury infrastructure for production routes.

#### Security configuration

CurveYield's prepared LayerZero V2 ULN configuration uses a 3-of-4 DVN threshold.

Selected DVNs:

* LayerZero Labs;
* Google Cloud;
* Polyhedra zkBridge;
* Nethermind.

This means messages require agreement from three of the four selected verification networks. The selected DVNs use different operators and validation approaches, which reduces reliance on a single provider or a single security domain. Exact pathway configuration should be checked against public deployment references before using any live bridge route.

#### Rate publishing for yield-bearing assets

CurveYield vault assets are not flat ERC20s. Their value depends on vault PPS and underlying asset pricing.

The bridge design includes a cross-chain oracle messaging layer:

1. The origin-chain oracle reads live vault PPS and underlying asset value.
2. The origin-chain publisher sends rate snapshots through LayerZero.
3. The remote-chain oracle stores the latest received value.
4. Remote-chain contracts can consume origin-chain PPS/value without reproducing every pricing route locally.

This allows remote chains to understand the value of bridged vault assets such as `cysdCRV`, `cysdFXN`, `cycvxCRV`, and `cysdSPECTRA` without duplicating every Ethereum or Base pricing dependency.

#### Initial vault scope

Prepared bridge scope includes:

| Vault         | Planned origin direction                      |
| ------------- | --------------------------------------------- |
| `cysdCRV`     | Ethereum-origin, bridged to Base              |
| `cysdFXN`     | Ethereum-origin, bridged to Base              |
| `cycvxCRV`    | Ethereum-origin, bridged to Base              |
| `cysdSPECTRA` | Base-origin, bridged to Ethereum if activated |

#### Current status

The Frax-style LayerZero V2 bridge architecture, fee-enabled wrappers, oracle messaging design, Ethereum/Base pathway configuration, and 3-of-4 DVN configuration have been prepared.

The final public bridge deployment for renamed CurveYield vault assets is marked **Designed / Pending** unless the relevant adapter/OFT pair, pathway configuration, ownership path, fee recipient, and rate oracle are listed in the public contract references.

<a id="hidden-architecture-governance-and-automation"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/architecture/governance-and-automation.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Governance and Automation

CurveYield 2.0 is designed to be controlled by the CurveYield DAO, with automation handling routine strategy, reward, bridge, and fee operations.

The governance goal is true DAO control, not symbolic governance. CurveYield is designed so DAO-controlled infrastructure owns the system rather than a founder wallet, deployer wallet, or private core-team multisig retaining final override authority.

#### DAO ownership model

CurveYield's production ownership model routes control through:

1. CurveYield DAO governance through Aragon.
2. Cross-chain messaging for supported remote chains.
3. DAO-controlled Safe multisigs or governance executors on each chain.
4. Contracts and treasuries owned by those DAO-controlled addresses.

The DAO control path covers:

* pool factory wrapper parameters;
* fee policy registries;
* settlement contracts;
* permanent liquidity vaults;
* treasury recipients;
* vault managers and strategy permissions;
* credit market parameters where CurveYield controls them;
* bridge ownership and fee recipients;
* cross-chain control systems;
* incentive programs and reward streams;
* tokenomics and revenue-routing settings;
* emergency or pause roles where those roles exist.

The DAO / owner target for the Phase 1 Base pool infrastructure is:

`0x7142b1Cc5F91A736A62e77581F406338328F05bC`

#### No founder override

CurveYield's governance standard is that production contracts and treasuries are controlled by DAO-governed infrastructure, and the founder does not retain unilateral owner overrides after production ownership transfers are complete.

Public contract references list ownership information where it is available.

#### Aragon DAO and cross-chain control

CurveYield is moving toward an Aragon DAO-controlled model where DAO decisions can control contracts and treasuries across supported chains.

The intended model is not a symbolic vote followed by manual team execution. The intended model is onchain governance capable of controlling the addresses that own contracts, treasuries, fee routes, and risk parameters.

Public governance pages list final Aragon, Safe, executor, and cross-chain control addresses as they become part of the public deployment set.

#### Automation model

CurveYield is automation-first. Automation reduces manual operations, lowers overhead, improves consistency, and keeps more protocol value inside the ecosystem.

Keepers perform bounded operations such as:

* allocating idle vault deposits when thresholds are met;
* harvesting rewards;
* claiming Merkl distributions;
* switching reward modes when the expected improvement exceeds the configured threshold;
* compounding reward tokens into the vault's underlying asset;
* settling pool fees;
* topping up approved keeper gas balances within caps;
* publishing vault rates across chains;
* monitoring route health and withdrawal assumptions.

Automation does not replace governance. Keepers operate inside permissions, caps, and routes approved by governance or DAO-authorized managers.

#### Operating standard

CurveYield uses automation, simulations, monitoring, and AI-assisted tooling to reduce operating overhead. Production decisions still require public source code, contract verification, testing, live monitoring, permission caps, incident response planning, and governance review for major changes.

#### Superfluid reward streaming

CurveYield has been developing Superfluid-style automated reward streaming incentives.

Reward streaming can make incentives more precise than manual reward campaigns. It may be used for LPs, vault participants, strategic liquidity, or partner programs where approved by governance.

Public stream details are listed when a stream is active for a supported product, including supported token, chain, funding source, stream controller, and governance permissions.

<a id="hidden-products"></a>

## Products

- [CurveYield DEX](#hidden-products-curveyield-dex)
- [CurveYield Pools](#hidden-products-curveyield-pools)
- [StakeDAO BoostHub](#hidden-products-stakedao-boosthub)
- [Yield Vaults](#hidden-products-yield-vaults)
- [Protocol-Owned Liquidity](#hidden-products-protocol-owned-liquidity)
- [Partner Liquidity Services](#hidden-products-partner-liquidity-services)
- [cyUSD and Credit Systems](#hidden-products-cyusd-and-credit-systems)
- [Product Archive](#hidden-products-product-archive)

<a id="hidden-products-curveyield-dex"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/products/curveyield-dex.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### CurveYield DEX

CurveYield's Balancer V3-style decentralized exchange and liquidity layer

CurveYield DEX is a Balancer V3-style liquidity layer with CurveYield-specific economics built around it.

CurveYield DEX is designed around unmodified Balancer V3-style pool contracts, with CurveYield-specific factory, fee, routing, and settlement infrastructure. Public contract references will be updated as each CurveYield-owned deployment is finalized.

The DEX has two main layers:

| Layer                     | Purpose                                                                                                                                                       |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AMM layer                 | Weighted pools, stable-style pools, multi-token liquidity, swap execution, pool shares, and routing                                                           |
| CurveYield economic layer | Admin fee policy, creator fee routing, partner revenue, permanent protocol-owned liquidity, incentives, settlement automation, and DAO-directed value capture |

#### Problems CurveYield DEX solves

Most DEX liquidity is temporary. A protocol launches a pool, pays incentives, attracts liquidity during the campaign, and can lose much of that liquidity when incentives decline.

CurveYield DEX gives protocols tools to convert pool economics into long-term or permanent protocol-owned liquidity. Swap fees, creator fees, DAO incentives, and treasury-owned LP positions can be routed in ways that deepen markets while also building durable balance-sheet assets.

The goal is not simply to create another place to swap tokens. The goal is to make liquidity programs more efficient, more durable, and more aligned between traders, LPs, protocols, frontends, and the CurveYield DAO.

#### Supported pool types

CurveYield DEX is designed around two primary pool families.

| Pool type               | Use case                                                                            |
| ----------------------- | ----------------------------------------------------------------------------------- |
| Weighted pools          | Arbitrary token weights for assets that are not tightly correlated                  |
| StableSurge-style pools | Stable, correlated, or rate-aware assets; optional rate providers where appropriate |

Both directions are designed for up to 8-token pools where the underlying pool family supports that structure.

Rate-aware assets require correct accounting. A vault share, rebasing asset, or remote-chain vault token needs a pricing path that reflects its actual value.

#### Admin fees

All percentages in this section refer to generated swap-fee revenue, not the full swap amount.

CurveYield LP swap admin fees start at **20%** of pool-generated swap fees. For qualifying protocol-owned-liquidity pools, the admin fee can be reduced as low as **5%**.

If a swap generates $100 in LP swap fees and the applicable admin fee is 20%, then $20 is routed through the admin/protocol-side fee lane.

#### Creator fee splits

CurveYield expands on Balancer-style creator fee capabilities by allowing creator-side LP fees to be split across supported destinations.

For approved protocol pools, the total creator-side allocation can be as high as **60% of generated swap-fee revenue**, subject to CurveYield policy, pool configuration, and governance limits. Standard pools may have lower limits, and the elevated creator-fee policy is not a universal entitlement for every pool.

Creator fee, permanent liquidity fee, and creator payout logic are handled through generated creator fee splitters and the CurveYield settlement router. Valid creator payout tokens are the pool tokens or the pool BPT.

#### Permanent protocol-owned liquidity

CurveYield DEX includes a permanent protocol-owned liquidity system.

Protocols can route pool economics into a permanent liquidity vault. Instead of paying incentives that disappear when the campaign ends, a protocol can use CurveYield to gradually convert trading activity, pool fees, and incentive programs into long-term LP ownership.

Permanent liquidity can be managed over time. Liquidity can be shifted from one pool to another when market conditions change, and outdated tokens can be replaced when a protocol migrates, upgrades, or changes its liquidity strategy.

Exits may exist only where governance permits and may include an exit fee, which discourages short-term use while preserving flexibility for legitimate treasury, migration, or risk-management needs.

#### Approved protocol pool emission support

CurveYield may allocate crvYIELD emissions to qualifying approved protocol pools at no cost to the partner protocol.

This is a DAO-funded incentive policy, not a permanent entitlement. It applies only to approved protocol pools and depends on DAO budget, governance approval, campaign limits, pool quality, and future policy changes.

A protocol pool qualifies for consideration by satisfying at least one of the following conditions:

* using CurveYield's permanent protocol-owned liquidity feature; or
* including `crvUSD` or `cyUSD` as at least **5%** of the pool.

#### Partner frontends

Protocols are invited to build frontends on top of CurveYield DEX.

For approved partner frontends, up to **20% of generated swap-fee revenue** may be allocated to the frontend or integration partner for pools generated through that frontend, subject to CurveYield policy and pool configuration.

This gives protocols, aggregators, communities, and application builders a direct economic reason to drive liquidity into CurveYield pools.

#### Bribe efficiency support

CurveYield may operate a DAO-funded bribe efficiency support policy for approved protocol pools.

Under this policy, approved bribe campaigns for crvYIELD emissions on CurveYield pools may receive a minimum **105% capital-efficiency support target**, up to a maximum campaign size of **$10,000 per epoch per protocol**. In this context, 105% means the DAO may target at least $1.05 of crvYIELD emission value for every $1.00 of approved partner bribe value, subject to the cap and governance limits.

For example, a $1,000 approved campaign would target $1,050 of emission support if funding, market pricing, and governance conditions allow.

This support is designed to make approved incentive campaigns more efficient for partner protocols during the early growth phase of the DEX. It is not permanent and does not apply to every pool.

#### Yield-bearing assets in CurveYield pools

CurveYield is designed to support pools built around productive assets, not only idle tokens.

The protocol has built bridge and oracle infrastructure intended to make yield-bearing assets usable in CurveYield pools across supported chains. This includes liquid-locker tokens, vault tokens, wrapped yield positions, and other productive collateral that may already earn external yield before being placed into a pool.

Some target assets may show high APYs during certain market conditions. Those figures are not fixed returns. APYs change, incentives change, asset prices move, borrowing demand changes, and strategy risk varies by asset and chain.

#### User interface

The CurveYield DEX interface is designed for:

* pool discovery;
* swaps;
* pool creation;
* deposits and withdrawals;
* pool analytics;
* contract references;
* supported vault and bridge routes where enabled.

Governance-only controls, pause controls, and advanced protocol configuration remain outside the normal user flow.

#### What makes CurveYield DEX different

CurveYield keeps core AMM behavior close to proven Balancer V3-style pool mechanics, then builds a liquidity economy around them. The DEX combines flexible pools, fee routing, creator economics, permanent protocol-owned liquidity, yield-bearing assets, partner frontends, incentive support, and DAO-controlled settlement into one system.

For traders, the DEX is a source of liquidity. For LPs, it is a venue for earning pool fees, incentives, and potentially underlying asset yield. For protocols, it is a way to turn liquidity programs into long-term treasury infrastructure. For the CurveYield DAO, it is a fee-generating and liquidity-accumulating foundation that can support the rest of the ecosystem.

<a id="hidden-products-curveyield-pools"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/products/curveyield-pools.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### CurveYield Pools

CurveYield Pools are the individual liquidity markets created through CurveYield DEX.

They use Balancer V3-style pool infrastructure and CurveYield-specific economics for fee routing, creator revenue, partner revenue, permanent liquidity, yield-bearing asset support, and incentive policies.

#### Pool types

CurveYield supports two primary pool directions.

##### Weighted pools

Weighted pools support arbitrary token weights and can include up to 8 tokens. They are useful for assets that are not tightly correlated.

##### StableSurge-style pools

StableSurge-style pools support correlated or rate-aware assets and can include up to 8 tokens. These pools can use rate providers where appropriate for ERC4626 vault shares and other yield-bearing assets.

#### Pool economics

CurveYield pool economics are documented in [CurveYield DEX](https://docs.curveyield.com/products/curveyield-dex.md). All fee percentages in CurveYield pool policy refer to generated swap-fee revenue, not the full swap amount.

#### Approved protocol pools

Approved protocol pools receive access to policy benefits that are not available to every pool.

These may include reduced admin fees, expanded creator-fee routing, DAO-funded incentive support, bribe-efficiency support, or partner frontend fee allocation.

These programs are governance-controlled growth policies. They are designed to reward pools that strengthen CurveYield through permanent liquidity, crvUSD/cyUSD support, partner integration, or strategic ecosystem value.

#### Pool creation

Pool creators select the pool type, tokens, weights or amplification-style settings where applicable, swap fee, creator payout destination, and valid payout token.

Valid creator payout tokens are the pool tokens or the pool BPT. Governance-only settings remain outside the normal public pool creation flow.

#### Productive pools

A CurveYield pool can hold assets that are already productive before swap fees are counted.

Examples include:

* CurveYield vault shares;
* StakeDAO BoostHub vault shares;
* liquid-locker tokens;
* yield-bearing stable assets;
* wrapped yield positions;
* partner vault assets;
* yield-bearing LP tokens.

This allows pool liquidity to earn from more than swap fees when the asset design, rate provider, oracle route, and liquidity profile support it.

#### How pools fit the system

CurveYield pools can become:

* trading venues;
* yield-bearing liquidity positions;
* DAO-owned permanent liquidity;
* partner treasury assets;
* future collateral for lending markets;
* rate-aware assets bridged across chains;
* revenue sources for LPs, creators, partners, and the DAO.

The product goal is simple: pool liquidity should be able to connect into the rest of the protocol where risk controls, accounting, and governance policy support it.

<a id="hidden-products-stakedao-boosthub"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/products/stakedao-boosthub.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### StakeDAO BoostHub

CurveYield StakeDAO BoostHub is a Convex-style boost aggregation layer for StakeDAO liquid-locker assets.

It is designed to help CurveYield vaults route deposits into StakeDAO gauges, apply delegated `vlSDT` boost where available, harvest rewards through approved strategy and keeper flows, compound rewards, and report yield through standard vault accounting.

The BoostHub vaults share the same core risk profile. Each vault depends on the relevant StakeDAO liquid-locker token, StakeDAO gauge behavior, delegated boost availability, reward-token prices, keeper execution, swap liquidity, and vault harvest settings. The main differences are the underlying asset, network, liquidity depth, and reward conversion route.

CurveYield is independently built and is not an official StakeDAO product unless approved or integrated through StakeDAO's own governance, contributors, or platform process.

#### Why BoostHub exists

StakeDAO liquid-locker assets can generate rewards, but maximizing those rewards usually requires staking, boost delegation, gauge accounting, reward claiming, swaps, compounding, and monitoring.

CurveYield packages that complexity into boosted sd-token vaults. Users deposit into a vault, receive CurveYield vault shares, and the strategy routes the underlying asset through BoostHub.

The goal is not to claim that boost aggregation is new. The goal is to integrate a Convex-style boost layer into the broader CurveYield system: boosted vaults, productive pool assets, yield-bearing collateral markets, protocol-owned liquidity, cross-chain rate publishing, and DAO-governed revenue routing.

#### Supported boosted sd-token vaults

| Vault         | Intended underlying exposure | Status          |
| ------------- | ---------------------------- | --------------- |
| `cysdCRV`     | `sdCRV`                      | Live / Deployed |
| `cysdFXN`     | `sdFXN`                      | Live / Deployed |
| `cysdSPECTRA` | `sdSPECTRA`                  | Live / Deployed |

#### Deposit flow

The intended flow is:

1. User deposits the underlying StakeDAO liquid-locker asset into a CurveYield vault.
2. The vault allocates assets to a CurveYield strategy.
3. The strategy routes deposits through BoostHub.
4. BoostHub stakes into the relevant StakeDAO gauge.
5. Delegated `vlSDT` boost is applied where available.
6. Rewards are claimed through strategy or keeper flows.
7. Rewards are compounded or routed according to the vault strategy.
8. Yield is recorded through vault accounting and reflected in vault shares over time.

#### Boost mechanics

BoostHub supports multiple lockers and pool configurations. The system is designed around delegated boost, gauge checkpointing, reward claiming, and owner-configured pool settings.

Boost can improve reward capture, but it does not create a fixed APR. The realized return depends on gauge rewards, boost availability, reward-token prices, liquidity, swap execution, keeper performance, and the vault's strategy settings.

#### Rewards and compounding

Rewards are claimed by approved strategy or keeper flows. After rewards are claimed, the strategy can convert them into the vault's underlying asset, compound into the boosted position, route value through fee logic, or report profit through the user-facing vault.

This design keeps reward claiming predictable and prevents random users from controlling vault harvest timing.

#### Why BoostHub matters to CurveYield DEX

BoostHub vault shares can become productive assets for CurveYield pools where rate providers, liquidity, and risk controls support them.

That means a CurveYield pool can hold assets that already produce yield before swap fees are counted. The same capital may earn underlying strategy yield while also supporting liquidity, trading volume, and fee generation.

#### How StakeDAO can benefit

If CurveYield and StakeDAO align on licensing, integration, or platform support, the relationship can create additional utility for StakeDAO systems:

* additional demand for StakeDAO liquid-locker assets;
* additional vault routes that highlight StakeDAO boost mechanics;
* future pools that may direct liquidity, incentives, or treasury activity toward StakeDAO-linked assets;
* potential votemarket participation if StakeDAO accepts CurveYield onto its platform;
* clearer public attribution for StakeDAO's role in the underlying boost architecture.

Any official integration, listing, or licensing relationship depends on StakeDAO approval and should be documented separately.

#### Credit-market potential

Boosted sd-token vault shares can become candidates for yield-bearing collateral markets where pricing and liquidation paths are robust.

A future credit market for a BoostHub vault share would need asset-specific collateral rules, borrow caps, oracle routes, liquidation assumptions, withdrawal assumptions, and governance approval.

#### Governance and controls

BoostHub configuration is controlled by CurveYield governance or DAO-authorized operators.

Important controls include:

* supported lockers;
* supported StakeDAO gauges;
* depositor allowlists where used;
* boost delegation;
* reward claiming permissions;
* keeper permissions;
* fee settings;
* emergency or pause controls where implemented.

The production control standard is DAO-governed ownership rather than founder or deployer-wallet override.

#### Current status

The boosted sd-token vault family is marked **Live / Deployed**. Current public addresses and deployment status are maintained in [Contracts](https://docs.curveyield.com/reference/contracts.md) and [Product Status](https://docs.curveyield.com/reference/product-status.md).

<a id="hidden-products-yield-vaults"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/products/yield-vaults.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Yield Vaults

CurveYield Yield Vaults package specialized DeFi strategies into simpler deposit tokens.

A user deposits a supported asset, receives vault shares, and the vault strategy handles staking, reward claiming, compounding, route management, fee logic, and automation.

#### Vault framework families

CurveYield uses two vault framework families.

##### Yearn V3-style vaults

Yearn V3-style vaults provide ERC4626 share accounting, strategy allocation, profit reporting, profit unlock smoothing, and strategy migration without forcing users into a new vault token.

This model is used where ERC4626 share accounting and strategy migration are the right fit.

##### IPOR Fusion-style vaults

IPOR Fusion-style vaults are used where strategies require more controlled execution. External positions are handled through execution fuses, balance fuses, price feeds, market substrates, reward fuses, and governance-managed permissions.

This model is useful for routes that combine lending, borrowing, swaps, rewards, collateral management, and explicit withdrawal paths.

#### Major vault families

##### StakeDAO boosted vaults

CurveYield's first major boosted vault family includes:

* `cysdCRV`;
* `cysdFXN`;
* `cysdSPECTRA`.

These vaults route deposits through CurveYield StakeDAO BoostHub, stake into the relevant StakeDAO gauges, apply delegated `vlSDT` boost where available, and compound rewards through keeper-controlled flows.

##### QuickSwap Merkl strat vaults

CurveYield has deployed Base vaults for QuickSwap StratEx yield-bearing products.

In current production use, these vaults focus on QuickSwap StratEx concentrated-liquidity strategies built around correlated assets. Examples include ETH-like pairs such as `cbETH` / `WETH` or `cbETH` / `wstETH`, and BTC-like pairs such as `tBTC` / `cbBTC`.

QuickSwap StratEx positions can earn external incentive rewards outside the underlying yield-bearing position. Rewards can be subsidized by QUICK rewards and QuickSwap revenue or incentive programs. CurveYield vaults package that flow into a simpler compounding product: the vault holds the QuickSwap strat yield-bearing asset, harvests external rewards through keeper-controlled routes, converts rewards into more target exposure, and compounds value back into the vault.

* `cystratUSD`;
* `cystratETH`;
* `cystratBTC`.

The result is a vault share designed to represent auto-compounded USD, ETH, or BTC exposure rather than a position where users need to manually claim, swap, and redeposit rewards. Strat vault APRs are variable and depend on reward rates, liquidity conditions, incentive availability, and keeper execution. Users should check the live vault dapp for current rates.

| Vault        | Network | Product role                                                            |
| ------------ | ------- | ----------------------------------------------------------------------- |
| `cystratUSD` | Base    | QuickSwap strat USD vault that compounds rewards into more USD exposure |
| `cystratETH` | Base    | QuickSwap strat ETH vault that compounds rewards into more ETH exposure |
| `cystratBTC` | Base    | QuickSwap strat BTC vault that compounds rewards into more BTC exposure |

The strat vaults share the same core risk profile. Each vault depends on QuickSwap StratEx accounting, concentrated-liquidity range behavior, external reward availability, keeper execution, swap liquidity, route configuration, and vault harvest settings. Because the active strategies use highly correlated ETH-like, BTC-like, or stable-like assets, the strategy design targets relatively low pair-risk while still pursuing high incentive-driven yields. They do not guarantee a fixed return.

##### Convex cvxCRV vault

CurveYield has deployed a `cycvxCRV` auto-compounding vault for `cvxCRV` exposure. The vault compounds rewards into more vault value according to its configured strategy and keeper flow.

##### IPOR Fusion route vaults

CurveYield also uses IPOR Fusion-style routes for specialized yield-bearing collateral, leverage, and withdrawal designs.

#### Vault shares as productive assets

CurveYield vault shares can become more than passive receipts.

Where risk controls support it, vault shares may be used as:

* pool assets in CurveYield DEX;
* collateral in lending markets;
* treasury assets;
* bridged vault assets;
* partner liquidity infrastructure;
* components of protocol-owned liquidity.

This is a major reason CurveYield focuses on ERC4626-style accounting and rate-provider compatibility.

#### Risk reference

Vault shares do not guarantee a fixed return. The central risk reference is [Risks](https://docs.curveyield.com/reference/risks.md); vault-family pages describe only risks unique to that family.

<a id="hidden-products-protocol-owned-liquidity"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/products/protocol-owned-liquidity.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Protocol-Owned Liquidity

Protocol-owned liquidity, or POL, is liquidity owned by a protocol treasury rather than rented from short-term external LPs.

CurveYield treats POL as one of the central pieces of the system. The goal is to convert part of the value generated by pools, incentives, fees, and treasury activity into long-term liquidity ownership.

#### Why POL matters

Many protocols spend tokens to attract liquidity. When rewards decline, liquidity often leaves.

POL changes the economics. A protocol that owns liquidity can:

* deepen its own markets;
* earn LP fees;
* reduce dependence on external incentives;
* support treasury revenue;
* improve market stability;
* create collateral or backing for future products;
* build long-term balance-sheet assets.

#### CurveYield permanent liquidity

CurveYield DEX includes a permanent liquidity system for accumulating DAO-owned pool positions.

Pool economics can route value into a permanent liquidity vault. The vault can hold BPT or other approved liquidity positions on behalf of the DAO. Permanent liquidity can be managed over time, shifted between pools, and adapted when token sets or market structures change.

An exit path can exist where governance permits. Exits may include an exit fee that discourages short-term use while preserving flexibility for treasury migration, risk management, or protocol upgrades.

#### Yield-bearing POL

CurveYield's POL model can include more than simple LP ownership.

A POL position can be composed of assets that already produce yield, such as vault shares, liquid locker assets, yield-bearing stable assets, or boosted sd-token vault shares. That means a protocol-owned liquidity position can potentially earn from:

* swap fees;
* underlying asset yield;
* vault compounding;
* incentive support;
* creator or partner fee routing;
* future lending-market utility;
* treasury ownership;
* cross-chain liquidity expansion.

This is the concept of **yield-bearing protocol-owned liquidity**.

#### Treasury utilization

CurveYield is designed to help treasuries become productive without treating every treasury asset as suitable for deployment.

Many protocols hold assets in a treasury while still renting liquidity with emissions. This creates two problems:

1. Treasury assets may sit idle or earn only basic yield.
2. Liquidity incentives may create temporary TVL without building lasting protocol-owned assets.

CurveYield gives protocols infrastructure to combine treasury management with liquidity formation. A protocol can use CurveYield to:

* create a pool for its token or strategic assets;
* route part of pool economics to treasury-owned liquidity;
* use yield-bearing assets inside the pool where appropriate;
* earn LP fees from owned liquidity;
* receive creator or partner fee allocations;
* build vault strategies around productive treasury assets;
* open lending markets around approved productive collateral;
* use cross-chain infrastructure to expand liquidity;
* reduce long-term dependence on emissions.

This does not turn treasury assets into guaranteed yield. It creates a framework for putting suitable assets to work under governance-defined risk limits.

#### Treasury risk model

Some treasury assets belong in conservative reserves. Some may be appropriate for vaults, pools, lending markets, or cross-chain liquidity. The central risk reference is [Risks](https://docs.curveyield.com/reference/risks.md).

#### POL for partner protocols

Partner protocols can use CurveYield to convert liquidity programs into long-term treasury infrastructure.

A partner can deploy a pool, route part of pool economics into permanent liquidity, use productive assets where appropriate, receive creator or partner fee allocations, qualify for approved incentive support, and build a treasury-owned LP base over time.

This turns liquidity from a recurring expense into a strategic asset.

#### CurveYield treasury flywheel

CurveYield POL supports the broader treasury flywheel:

1. Pools generate fees.
2. Fee settlement routes value to the DAO, creators, partners, and permanent liquidity.
3. Permanent liquidity deepens CurveYield markets.
4. Deeper markets improve swaps, vault routing, and future collateral liquidity.
5. Treasury-owned positions earn fees and may support additional products.
6. More revenue can be routed back into liquidity, incentives, safety buffers, and DAO-controlled growth.

#### Ownership standard

A position is CurveYield POL when it is held by the CurveYield DAO, a DAO-controlled Safe, a DAO-controlled treasury contract, or another explicitly governance-controlled address.

Positions held by a deployer wallet, founder wallet, private operating wallet, or partner address are not CurveYield DAO-owned POL unless that relationship is clearly documented.

<a id="hidden-products-partner-liquidity-services"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/products/partner-liquidity-services.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Partner Liquidity Services

CurveYield provides liquidity infrastructure for partner protocols that want more than a standard token pool.

A partner can use CurveYield to create pools, build protocol-owned liquidity, route creator fees, launch partner frontends, deploy treasury assets into productive positions, and connect vault shares or LP positions into future lending markets.

For onboarding support, email `curveyield.dao@ethermail.io`.

#### Problems CurveYield solves

Partner protocols often face the same liquidity problems:

* emissions rent liquidity but do not build lasting depth;
* treasury assets remain underused;
* LP incentives are expensive and temporary;
* liquidity fragments across chains;
* partner tokens have limited productive utility;
* vault shares and LP tokens are difficult to use as collateral;
* frontends send users to external venues without capturing economics;
* protocol revenue is routed through systems the partner does not control.

CurveYield gives partners a way to build liquidity infrastructure that can become treasury-owned, yield-bearing, cross-chain, and revenue-generating.

#### Partner onboarding flow

| Step                            | Purpose                                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 1. Identify asset and pool goal | Decide whether the partner needs token liquidity, stable liquidity, treasury POL, vault liquidity, or a future collateral route |
| 2. Select pool structure        | Choose weighted or stable-style pool design, token list, weights or amplification settings, and rate providers where needed     |
| 3. Configure economics          | Set creator revenue, permanent liquidity allocation, preferred payout token, and any approved partner frontend fee              |
| 4. Review risk                  | Check liquidity depth, oracle assumptions, token volatility, ownership path, and withdrawal assumptions                         |
| 5. Deploy and seed              | Create the pool, seed initial liquidity, and confirm contract references                                                        |
| 6. Settlement and incentives    | Activate fee settlement, emissions where approved, bribe support where approved, and partner reporting                          |

#### Partner pool benefits

Supported pool economics can include creator fee routing, partner frontend fees, permanent liquidity allocation, DAO-funded incentive support where approved, bribe-efficiency support where approved, and yield-bearing pool assets where the accounting path is supported. Detailed fee rules are maintained in [CurveYield DEX](https://docs.curveyield.com/products/curveyield-dex.md).

#### Treasury utilization

A partner can route treasury assets into productive liquidity positions. These positions may earn LP fees, hold yield-bearing assets, support lending markets, and route fee revenue back to the partner treasury.

This is the partner version of CurveYield's POL thesis: liquidity programs can become long-term treasury infrastructure.

#### Partner frontends

Approved partner frontends may integrate directly with CurveYield pools.

Approved partner frontends can receive a share of generated swap-fee revenue for pools generated through that frontend, subject to CurveYield policy and pool configuration.

This gives partners a reason to drive users and liquidity into CurveYield instead of building isolated liquidity products from scratch.

#### Partner vaults and credit markets

A partner can work with CurveYield to create vault strategies around productive assets or open lending markets around approved collateral.

Partner vault or credit integrations are custom deployments. Each route depends on asset quality, liquidity, oracle design, withdrawal assumptions, keeper flows, risk limits, and DAO approval.

#### Cross-chain expansion

CurveYield's cross-chain bridge and rate-publishing architecture is designed to support vault assets across chains. Partner vault assets may become eligible for cross-chain deployment where bridge routes, oracle updates, and liquidity depth are supported.

<a id="hidden-products-cyusd-and-credit-systems"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/products/cyusd-and-credit-systems.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### cyUSD and Credit Systems

CurveYield 2.0 expands the credit thesis beyond the old scrvUSD/crvUSD product set.

The new focus is yield-bearing collateral: vault shares, yield-bearing LP tokens, liquid locker assets, boosted staking derivatives, and other productive positions that can support borrowing markets when pricing and liquidation paths are robust.

#### Current public status

| Component             | Role                                                    | Status label                                                  |
| --------------------- | ------------------------------------------------------- | ------------------------------------------------------------- |
| `cyUSD` token         | CurveYield USD stable liquidity and credit-system token | Live / Deployed where listed in contracts                     |
| cyUSD staking / vault | Staking and compounding route for cyUSD rewards         | Built / Testing until listed as public product infrastructure |
| cyUSD peg keeper      | Peg support for selected liquidity pools                | Market-specific; check contract references                    |
| Credit markets        | Borrowing against approved productive collateral        | Released market by market                                     |

Always check [Product Status](https://docs.curveyield.com/reference/product-status.md) and [Contracts](https://docs.curveyield.com/reference/contracts.md) before treating any component as active public infrastructure.

#### cyUSD role

cyUSD is the CurveYield USD system.

Its role is to provide or coordinate stable liquidity for approved borrowing markets and earn lending interest from those markets when risk parameters allow.

The cyUSD design space includes:

* collateralized borrowing;
* peg support infrastructure;
* lending-market liquidity;
* peg keepers;
* liquidation protection or soft-liquidation-inspired mechanisms;
* vault and staking integrations;
* treasury-managed stable liquidity.

#### Yield-bearing collateral markets

CurveYield credit markets are designed for productive collateral.

A user or vault may hold a yield-bearing asset, borrow against it, and keep the underlying position productive. The borrowed asset can provide liquidity, support hedging, fund another productive route, or increase exposure.

This creates capital-efficiency potential, but it can magnify both gains and losses. The central risk reference is [Risks](https://docs.curveyield.com/reference/risks.md).

#### Integrated systems

CurveYield can integrate several credit frameworks:

##### Euler-style markets

Euler-style markets can support isolated lending routes and collateral-specific borrowing.

##### Morpho-style markets

Morpho-style infrastructure can support isolated collateral/loan pairs and strategy-specific borrow liquidity.

##### f(x)/fxMINT-style systems

f(x)/fxMINT-style systems may be useful where minting, leverage, or yield-bearing stable assets fit the strategy design.

##### LlamaLend-style markets

LlamaLend-style isolated markets and soft-liquidation concepts can fit assets where controlled liquidation behavior is important.

##### CurveYield cyUSD markets

CurveYield cyUSD markets can supply stable liquidity, collect lending interest, support peg infrastructure, and connect borrowing markets back into CurveYield treasury and revenue systems.

#### Market design fields

Each public credit market is described with:

| Field        | Description                                                                 |
| ------------ | --------------------------------------------------------------------------- |
| Collateral   | Asset, chain, vault/pool dependency, and yield source                       |
| Borrow asset | Asset, liquidity source, and interest-rate model                            |
| Oracle       | PPS source, rate provider, primary/fallback oracle, and stale-rate behavior |
| Risk limits  | LTV, liquidation threshold, borrow caps, and route limits                   |
| Liquidation  | Hard liquidation, soft liquidation, or external protection route            |
| Revenue      | Lending interest, fees, treasury participation, and user yield source       |
| Status       | Live, Built / Testing, Designed / Pending, Research, or Suspended           |

#### Why this matters

Credit markets allow CurveYield to turn productive assets into more useful capital.

A vault share or LP token does not have to be an idle receipt. It can become collateral, support stablecoin liquidity, increase strategy flexibility, and generate lending interest where risk controls support it.

<a id="hidden-products-product-archive"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/products/product-archive.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Product Archive

CurveYield 2.0 replaces the prior public documentation direction.

The previous docs focused on a narrow set of scrvUSD lending and crvUSD vault products. Interest in that product set was limited, and the CurveYield 2.0 documentation no longer promotes those products as active public offerings.

#### Suspended documentation areas

The following legacy areas are removed from active CurveYield 2.0 product docs:

* old CurveYield Lending scrvUSD overview;
* `cy-scrvUSD` / `cylscrvUSD` lending pages;
* old `aCRV`, `yvyCRV`, `asdCRV`, and `yvCurve-yYB-f` collateral-market pages;
* old `cylscrvUSD` Curve oracle stable pool page;
* old crvUSD IPOR vault public product pages;
* old contract references that only support suspended products.

#### Current status

The products mentioned in the old docs are **Suspended** unless CurveYield governance explicitly revives them.

Suspended means:

* they are not part of the current public CurveYield 2.0 product narrative;
* users are not directed to deposit into them through the new docs;
* contract references are not presented as active public products;
* future governance can still decide to revive, migrate, or replace them.

#### Replacement direction

CurveYield 2.0 focuses on:

* CurveYield DEX;
* Balancer V3-style pool infrastructure;
* protocol-owned liquidity;
* treasury utilization;
* StakeDAO BoostHub;
* boosted sd-token vaults;
* Yearn V3 and IPOR Fusion-style vaults;
* Frax-style LayerZero V2 bridge and rate publishing;
* yield-bearing collateral lending markets;
* Euler, Morpho, f(x)/fxMINT-style, and LlamaLend-style credit integrations where approved;
* Superfluid reward streaming;
* Aragon DAO cross-chain governance;
* cyUSD, peg keeper, liquidation protection, gauge, and emission systems as they move from design to public launch.

<a id="hidden-economics"></a>

## Economics

- [Revenue and Tokenomics](#hidden-economics-revenue-and-tokenomics)

<a id="hidden-economics-revenue-and-tokenomics"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/economics/revenue-and-tokenomics.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Revenue and Tokenomics

CurveYield's economic model is built around broad-spectrum DeFi value capture.

The protocol is designed to reduce reliance on perpetual emissions by routing real activity into users, LPs, vaults, partner protocols, DAO-owned liquidity, and treasury-controlled assets.

#### Revenue sources

CurveYield can generate revenue from:

* LP swap fees;
* pool admin fees;
* creator fee lanes;
* partner frontend fee lanes;
* permanent protocol-owned liquidity;
* vault management or performance fees where enabled;
* lending interest from credit markets;
* cyUSD liquidity and borrowing systems where launched;
* bridge fees;
* arbitrage or rebalance value where protocol-aligned automation is deployed;
* reward harvesting and compounding;
* treasury yield;
* approved RWA or yield-bearing asset routes;
* partner treasury utilization programs.

No single lane is guaranteed. The strength of the model comes from connecting multiple real revenue surfaces rather than relying on one emissions schedule.

#### DEX economics

CurveYield DEX economics include protocol/admin fee routing, creator fee lanes, partner frontend fees, permanent liquidity allocation, and DAO-governed incentive policies. Detailed DEX fee rules are maintained in [CurveYield DEX](https://docs.curveyield.com/products/curveyield-dex.md).

#### Incentive policies

CurveYield may use crvYIELD emissions to bootstrap strategic liquidity. Current DEX incentive policies are maintained in [CurveYield DEX](https://docs.curveyield.com/products/curveyield-dex.md).

These are governance-controlled growth policies. They are not permanent entitlements and can be modified, capped, paused, or discontinued by governance.

#### Treasury accumulation

CurveYield is designed to accumulate a productive treasury through:

* protocol/admin fees;
* permanent liquidity allocations;
* vault fees;
* bridge fees;
* lending interest;
* partner integrations;
* treasury-owned LP positions;
* yield-bearing assets;
* approved strategic investments.

The treasury can support liquidity, incentives, safety buffers, keeper funding, protocol operations, partner programs, and long-term ecosystem growth.

#### Token layer

Current CurveYield 2.0 branding uses:

| Token      | Name                        | Intended role                                       |
| ---------- | --------------------------- | --------------------------------------------------- |
| `crvYIELD` | CurveYield Dividend Token   | Revenue-aligned ecosystem token and emissions asset |
| `cyUSD`    | CurveYield USD              | Stable liquidity and credit-system token            |
| `cyGOV`    | CurveYield Governance Token | Governance token for DAO control paths              |

CurveYield does not promise token price appreciation, fixed income, dividends, or guaranteed distributions. Any future revenue-routing, buyback, burn, staking, or distribution mechanism is documented only when approved and implemented onchain.

Token mechanics, supply caps, mint/burn rights, staking rights, revenue routing, and governance rights are documented in final token-specific pages when those mechanics are live and governance-approved.

#### Tokenomics principles

CurveYield tokenomics are designed around five principles:

1. Emissions are targeted bootstrapping tools, not the permanent foundation of yield.
2. Real revenue from pools, vaults, lending, bridges, partners, and treasury assets is more durable than speculative inflation.
3. Protocol-owned liquidity can convert emissions and fees into long-term balance-sheet assets.
4. DAO governance controls how revenue, incentives, treasury assets, and risk parameters are routed.
5. Token value accrual is strongest when tied to system usage, treasury growth, and durable liquidity rather than uncontrolled issuance.

#### Lean operations and value retention

CurveYield's lean operating model is part of the economics.

By building on proven open-source codebases and using automation-heavy operations, CurveYield aims to keep more revenue inside the protocol ecosystem rather than spending it on a large fixed-cost organization.

That retained value can support users, LPs, treasury growth, DAO-owned liquidity, incentives, risk buffers, audits, reviews, infrastructure, and partner programs.

<a id="hidden-reference"></a>

## Reference

- [Contracts](#hidden-reference-contracts)
- [Product Status](#hidden-reference-product-status)
- [Risks](#hidden-reference-risks)

<a id="hidden-reference-contracts"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/reference/contracts.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Contracts

Last updated: May 31, 2026.

This page lists public CurveYield 2.0 contract references.

Addresses marked **Pending** are intentionally omitted until the related product is part of the public deployment set. Verification status should be checked on the linked explorer page before interacting with any contract.

#### Base DEX Contracts

The following Base DEX support contracts are public references. CurveYield DEX is designed around unmodified Balancer V3-style pool contracts, with CurveYield-specific factory, fee, routing, and settlement infrastructure. Public contract references will be updated as each CurveYield-owned deployment is finalized.

| Component                  | Address                                      | Explorer                                                                            | Notes                                                                               |
| -------------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| DAO / Owner Target         | `0x7142b1Cc5F91A736A62e77581F406338328F05bC` | [BaseScan](https://basescan.org/address/0x7142b1Cc5F91A736A62e77581F406338328F05bC) | DAO-controlled owner target for Phase 1 Base pool infrastructure                    |
| PoolFeePolicyRegistry      | `0x3b7e824d8Bd6CAF1d7470095f7f9f55B34E0f2A4` | [BaseScan](https://basescan.org/address/0x3b7e824d8Bd6CAF1d7470095f7f9f55B34E0f2A4) | Stores per-pool fee policy, caps, creator settings, and registered pool metadata    |
| AdminFeeSplitter           | `0x82e3f95dC11A09d84ae493A3A6963fDfA7feFFC3` | [BaseScan](https://basescan.org/address/0x82e3f95dC11A09d84ae493A3A6963fDfA7feFFC3) | Receives and routes protocol-side/admin fee accounting                              |
| FeeSettlementRouter        | `0x0a39F68bDb8f34b16f61f7259e29B36EAF0C6Cdb` | [BaseScan](https://basescan.org/address/0x0a39F68bDb8f34b16f61f7259e29B36EAF0C6Cdb) | Handles fee collection, payout conversion support, BPT payout handling, and routing |
| FeeSettlementKeeper        | `0x4Df7BD10d81A90e55EAD3E263Dfa52070bc549aD` | [BaseScan](https://basescan.org/address/0x4Df7BD10d81A90e55EAD3E263Dfa52070bc549aD) | Keeper-facing helper for collecting and settling pool fees                          |
| CrvYieldPoolFactoryWrapper | `0xB5e7551553F9191f24283411ceF1fFB870eda2a6` | [BaseScan](https://basescan.org/address/0xB5e7551553F9191f24283411ceF1fFB870eda2a6) | User-facing pool creation wrapper                                                   |
| PermanentLiquidityVaultV2  | `0xFc3168e20A8D429D8b719e134a4AC443df6DaBe6` | [BaseScan](https://basescan.org/address/0xFc3168e20A8D429D8b719e134a4AC443df6DaBe6) | Holds DAO-owned permanent liquidity                                                 |
| RouteRegistry              | `0xc01f70B8fCF4c6066feD4aa1Fcfa02DE4fAd006c` | [BaseScan](https://basescan.org/address/0xc01f70B8fCF4c6066feD4aa1Fcfa02DE4fAd006c) | Supports routing and pool discovery infrastructure                                  |
| BalancerV3SwapAdapter      | `0xcE4790e98539931D6608832794Cf63a6C45d9dba` | [BaseScan](https://basescan.org/address/0xcE4790e98539931D6608832794Cf63a6C45d9dba) | Swap adapter for Balancer V3-style routing                                          |

#### Pool creation state

Phase 1 post-fix state:

```
CrvYieldPoolFactoryWrapper.owner() = DAO
poolCreationFeeReceiver = DAO
poolCreationFee = 0.00011 ETH
```

Fix transaction:

[0xc99cbc06983d7a831a3b6ba23d1fdc785ac40d6f83b89dfd17ed0ed01a2e866b](https://basescan.org/tx/0xc99cbc06983d7a831a3b6ba23d1fdc785ac40d6f83b89dfd17ed0ed01a2e866b)

#### Token Layer

| Token      | Name                        | Intended max supply | Public address                                                                                                          |
| ---------- | --------------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `crvYIELD` | CurveYield Dividend Token   | `10,000,000,000`    | [`0xE3f476F62e7aF9f85eA1A2b28aE7321e9077791D`](https://basescan.org/address/0xE3f476F62e7aF9f85eA1A2b28aE7321e9077791D) |
| `cyUSD`    | CurveYield USD              | No fixed cap        | [`0x60798C83f91DB73fA3648eA8a9BB84a0b0e2Aaee`](https://basescan.org/address/0x60798C83f91DB73fA3648eA8a9BB84a0b0e2Aaee) |
| `cyGOV`    | CurveYield Governance Token | `1,000,000,000,000` | [`0x684C9b7EAb8E99d3D98081b9ac9Dda7bFa319507`](https://basescan.org/address/0x684C9b7EAb8E99d3D98081b9ac9Dda7bFa319507) |

#### StakeDAO BoostHub and Boosted sd-Token Vaults

| Component           | Network  | Public address                                                                                                          |
| ------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------- |
| `cysdCRV` vault     | Ethereum | [`0x6d32F880ce6FCF2bC5b9bde4E28EA5b8558548B2`](https://etherscan.io/address/0x6d32F880ce6FCF2bC5b9bde4E28EA5b8558548B2) |
| `cysdFXN` vault     | Ethereum | [`0xFA161FC53E0e287c9e6792f73fDa4Efd6e25E342`](https://etherscan.io/address/0xFA161FC53E0e287c9e6792f73fDa4Efd6e25E342) |
| `cysdSPECTRA` vault | Base     | [`0xC6ffBd6449C479fd132EF4A6823378b0e183bB6b`](https://basescan.org/address/0xC6ffBd6449C479fd132EF4A6823378b0e183bB6b) |

#### QuickSwap Merkl Strat Vaults

| Component          | Network | Public address                                                                                                          |
| ------------------ | ------- | ----------------------------------------------------------------------------------------------------------------------- |
| `cystratUSD` vault | Base    | [`0xB63EF9bC0D4099a750721f5E90e7b56486E25eeB`](https://basescan.org/address/0xB63EF9bC0D4099a750721f5E90e7b56486E25eeB) |
| `cystratETH` vault | Base    | [`0x9BfB757B7376121cf6042bF05c5a3037ADd6cd80`](https://basescan.org/address/0x9BfB757B7376121cf6042bF05c5a3037ADd6cd80) |
| `cystratBTC` vault | Base    | [`0xaeD6Bb527279a00D57dB23Be490ba2e8628c8017`](https://basescan.org/address/0xaeD6Bb527279a00D57dB23Be490ba2e8628c8017) |

#### Convex Vaults

| Component        | Network  | Public address                                                                                                          |
| ---------------- | -------- | ----------------------------------------------------------------------------------------------------------------------- |
| `cycvxCRV` vault | Ethereum | [`0x14e9db5f02b08699a816D740B558c2A15DD72064`](https://etherscan.io/address/0x14e9db5f02b08699a816D740B558c2A15DD72064) |

#### Cross-Chain Endpoints

| Item                                   | Value                                        |
| -------------------------------------- | -------------------------------------------- |
| LayerZero V2 Endpoint on Ethereum/Base | `0x1a44076050125825900e736c501f859c50fE728c` |
| Ethereum EID                           | `30101`                                      |
| Base EID                               | `30184`                                      |

#### Treasury / Keeper Funding

Base treasury address used for one keeper-funding setup:

[0x7BeD9b2070e51dD3A701997fC9D9Af76EA7c0641](https://basescan.org/address/0x7BeD9b2070e51dD3A701997fC9D9Af76EA7c0641)

#### Suspended Legacy Contracts

Legacy scrvUSD lending and old crvUSD product contracts are not listed as active CurveYield 2.0 products.

<a id="hidden-reference-product-status"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/reference/product-status.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Product Status

Last updated: May 31, 2026.

This page is the source of truth for public CurveYield 2.0 product status. Contract addresses are maintained separately in [Contracts](https://docs.curveyield.com/reference/contracts.md).

#### Status labels

| Label                        | Meaning                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------- |
| Live / Deployed              | Public deployment or product surface listed as active                            |
| Built / Testing              | Implementation exists and is being prepared for public production use            |
| Finalizing Public Deployment | Implementation exists, but final public contract references may still be updated |
| Policy                       | Governance-controlled economic or operational policy                             |
| Planned                      | Designed or intended, but not public production infrastructure                   |
| Suspended                    | Legacy product or route no longer promoted as active                             |

#### Status table

| Area                                    | Status                       | One-sentence description                                                                                     |
| --------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------ |
| CurveYield DEX pool infrastructure      | Finalizing Public Deployment | Base support contracts are published while CurveYield-owned pool infrastructure references are finalized.    |
| Pool creation and swap dapp             | Built / Testing              | Public interface for swaps, pool discovery, pool creation, deposits, withdrawals, and pool analytics.        |
| Permanent liquidity                     | Live / Deployed              | `PermanentLiquidityVaultV2` holds DAO-owned long-term liquidity positions.                                   |
| Approved protocol pool emission support | Policy                       | DAO-funded growth policy for approved pools using permanent POL or meaningful `crvUSD` / `cyUSD` support.    |
| Bribe efficiency support                | Policy                       | Approved protocol pools may qualify for capped bribe-efficiency support under DAO policy.                    |
| Partner frontend fee policy             | Policy                       | Approved partner frontends may receive generated swap-fee revenue for pools created through those frontends. |
| Hook and arbitrage-aware automation     | Planned                      | Future pool automation for market health and protocol-aligned value capture.                                 |
| StakeDAO BoostHub vaults                | Live / Deployed              | Boosted sd-token vault routes are active for supported StakeDAO liquid-locker assets.                        |
| QuickSwap Merkl strat vaults            | Live / Deployed              | `cystratUSD`, `cystratETH`, and `cystratBTC` auto-compound QuickSwap strat rewards.                          |
| Convex cvxCRV vault                     | Live / Deployed              | `cycvxCRV` auto-compounds `cvxCRV` exposure.                                                                 |
| IPOR Fusion route vaults                | Mixed                        | Route-specific vault infrastructure for controlled strategy execution.                                       |
| cyUSD token and support stack           | Mixed                        | cyUSD token, staking, peg, and lending components are released market by market.                             |
| Yield-bearing collateral markets        | Planned                      | Collateral may include vault shares, boosted sd-token vaults, and yield-bearing LP tokens.                   |
| Cross-chain bridge and rate oracle      | Planned                      | Frax-style LayerZero V2 bridge and origin-chain rate publishing are prepared for selected vault assets.      |
| Aragon DAO cross-chain control          | Built / Testing              | DAO-controlled cross-chain governance infrastructure.                                                        |
| Superfluid reward streaming             | Built / Testing              | Automated incentive streaming infrastructure.                                                                |
| Gauges and emissions                    | Planned                      | Gauge and emissions infrastructure planned for CurveYield pool incentives.                                   |
| Legacy scrvUSD / old crvUSD docs        | Suspended                    | Legacy routes are removed from active CurveYield 2.0 documentation.                                          |

#### Notes

Product pages explain how each system works. This page only records public status. Users should confirm both this page and [Contracts](https://docs.curveyield.com/reference/contracts.md) before treating any system as active public infrastructure.

<a id="hidden-reference-risks"></a>

> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/reference/risks.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

### Risks

Last updated: May 31, 2026.

CurveYield combines AMMs, vaults, credit markets, bridges, keepers, external protocols, and DAO-controlled treasury systems. Composability can improve capital efficiency, but it also increases dependency risk.

This documentation is not an audit. Users and integrators must review product status, contract references, ownership paths, and any external audit or review materials before using a CurveYield system.

#### Smart contract risk

CurveYield uses custom contracts, adapted open-source infrastructure, external protocols, vault strategies, bridge contracts, keepers, and governance systems. A bug or incorrect integration in any component can cause loss.

#### Vault and strategy risk

Vaults can depend on staking, lending, LP positions, reward claiming, swaps, external incentives, and keeper execution. Losses may occur from bad debt, failed withdrawals, slippage, reward shortfalls, liquidation events, or incorrect route assumptions.

#### BoostHub risk

BoostHub-backed vaults depend on StakeDAO gauges, delegated `vlSDT` boost availability, reward-token prices, keeper reliability, swap routes for compounding, vault accounting, and withdrawal liquidity. Boost can improve reward capture, but it does not guarantee a fixed APR.

#### Oracle and rate risk

Yield-bearing assets require accurate pricing. Vault PPS, underlying exchange rates, Curve pool rates, Chainlink feeds, cross-chain rate messages, and remote oracle freshness can all affect accounting, swaps, deposits, withdrawals, and collateral values.

#### Liquidity risk

Some strategies exit through pools with finite liquidity. Thin liquidity can increase slippage, slow withdrawals, or make instant exits uneconomic.

#### Credit and leverage risk

Borrowing against productive collateral can magnify gains and losses. Risks include liquidation, borrow-rate spikes, stale PPS data, thin liquidation liquidity, unwind slippage, correlated collateral losses, and failed keeper execution.

#### Bridge risk

Cross-chain vault assets depend on LayerZero V2 messaging, endpoint configuration, DVNs, remote contracts, adapter/OFT behavior, and rate publishing. Bridge failures or stale rates may affect remote-chain users.

#### Keeper risk

Reward claiming, compounding, fee settlement, gas top-ups, route maintenance, and rate publishing can depend on keepers. Keeper outages can reduce yield, delay operations, or leave positions idle.

#### Governance risk

DAO-controlled parameters include fees, routes, treasuries, ownership, bridge configuration, strategy permissions, incentives, and emergency roles. Governance compromise or mistakes can affect funds.

#### Fork and dependency risk

CurveYield uses proven open-source protocol infrastructure where possible. This reduces unnecessary reinvention, but it does not eliminate integration risk, permission risk, dependency risk, oracle risk, license risk, or divergence from upstream assumptions.

#### External protocol risk

CurveYield integrates with external systems such as Balancer-style pools, Curve, StakeDAO, Convex, Yearn, IPOR Fusion, Morpho, Euler, Aave, Pendle, Merkl, QuickSwap, Sushi, LayerZero, Superfluid, and Aragon. External failures, upgrades, governance changes, or incentive changes may affect CurveYield products.

#### Product status risk

Some modules are live, some are built/testing, and some are planned. [Product Status](https://docs.curveyield.com/reference/product-status.md) distinguishes public products from future architecture.

#### Operational risk

Automation and AI-assisted tooling can reduce overhead, but they do not replace audits, simulations, live monitoring, incident response, keeper monitoring, public risk disclosure, and governance review.

#### Policy and incentive risk

DAO-funded growth programs, emission support, bribe-efficiency support, admin-fee discounts, and partner frontend fee allocations are governance policies. They may be modified, paused, capped, or discontinued.
