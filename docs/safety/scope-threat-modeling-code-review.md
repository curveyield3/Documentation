> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/safety/scope-threat-modeling-code-review.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

# Scope, Threat Modeling & Code Review

Every CurveYield Security engagement begins by establishing **what exact system is being reviewed, what must remain secure, and what assumptions the protocol depends on**.

Only after those boundaries are explicit do reviewers move into architecture analysis, implementation review, and economic security analysis.

This ordering matters. A technically correct function can still be unsafe when its privileges, integrations, accounting assumptions, or surrounding protocol behavior are misunderstood.

***

## Preparing an Audit Target

The strongest audit results come from codebases whose intended behavior can be compared against a stable source revision.

Projects should provide, where applicable:

* a stable source revision or immutable source package;
* architecture and contract documentation;
* deployment assumptions;
* known privileged roles;
* external dependency addresses;
* compiler settings;
* existing test information;
* intended economic behavior;
* known design tradeoffs or accepted risks;
* relevant prior security findings.

Missing documentation does not automatically prevent review. It does increase the amount of scope discovery required and may leave some assumptions as explicit audit limitations rather than established facts.

***

## Phase 0 — Engagement Bootstrap and Source Control

Before substantive security analysis begins, the audit establishes the authoritative campaign and exact material under review.

The bootstrap process identifies:

* project identity;
* source location;
* exact source revision;
* in-scope and out-of-scope components;
* chain and deployment assumptions;
* required reviewer roles;
* required technical capabilities;
* active reviewer sessions;
* applicable instruction authorization.

Source provenance is treated as a security requirement rather than administrative bookkeeping.

The objective is to prevent a common assurance failure: performing meaningful analysis against one source revision while the report or remediation process silently refers to another.

***

## Phase 1 — Scope and Provenance

The scope review maps the system that must actually be secured.

This can include:

* contracts and libraries;
* inheritance and proxy relationships;
* user-facing flows;
* asset flows;
* privileged roles;
* upgrade paths;
* trusted addresses;
* deployed integrations;
* source forks and upstream dependencies;
* material external protocols;
* explicit exclusions.

The reviewer is not limited to the top-level contract names supplied by the project.

If a vault depends on a strategy, the strategy depends on an oracle, and the oracle depends on a pool whose behavior affects safety, those relationships belong in the security model even when not every dependency is itself fully in scope.

### Outcome of this phase

The engagement should have a clear answer to:

**What exact code and dependency assumptions do later security conclusions apply to?**

***

## Phase 2 — Risk Specification

The risk specification converts intended protocol behavior into concrete security properties.

The review asks questions such as:

* What assets can be lost, frozen, minted, diluted, or misallocated?
* Which roles are trusted, and how much damage can each role cause?
* Which functions must remain permissionless?
* Which operations must never be permissionless?
* Which balances or accounting relationships must remain conserved?
* What must hold before and after deposits, withdrawals, harvests, claims, migrations, liquidations, and governance actions?
* Which price assumptions are safety-critical?
* Which external protocols are trusted to behave in a particular way?
* Which actions must remain available during stressed states?
* Which failures are acceptable, and which create loss or insolvency?

This creates the reference model used by later reviewers.

A protocol cannot be meaningfully audited without first identifying what **secure behavior** means for that protocol.

### Outcome of this phase

The engagement should have an explicit set of security goals, trust assumptions, invariants, and failure conditions that later analysis can challenge.

***

## Phase 3 — Architecture and Threat Modeling

Architecture review examines how components, trust boundaries, and privileges interact before reviewers focus on individual functions.

We analyze areas such as:

* custody and asset ownership;
* administrative authority;
* role transfer and revocation;
* upgradeability and initialization;
* external calls;
* oracle design;
* accounting boundaries;
* governance controls;
* emergency paths;
* state-machine transitions;
* migration paths;
* liveness dependencies;
* denial-of-service opportunities;
* privilege propagation across contracts;
* dependence on keepers, bridges, multisigs, pools, or third-party protocols.

The threat model considers both unprivileged attackers and failures involving trusted or semi-trusted participants.

A design can be technically correct under honest operation and still expose excessive authority, unsafe recovery paths, or economic assumptions that become dangerous under adversarial use.

### Outcome of this phase

The engagement should have a map of the major attack surfaces, trust boundaries, and systemic failure paths that implementation and simulation work must investigate.

***

## Phase 4 — Manual Implementation Review

Implementation review tests whether the source code actually enforces the intended security model.

Reviewers examine function-level behavior, state transitions, modifiers, approvals, accounting updates, external calls, configuration paths, and error behavior.

The analysis is project-specific, but the major security objectives include:

| Security objective          | Questions the reviewer asks                                                                                       |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Authorization**           | Can an untrusted caller reach privileged behavior directly or indirectly? Are role handoffs and revocations safe? |
| **Asset safety**            | Can assets be lost, trapped, double-counted, minted without backing, or sent to the wrong recipient?              |
| **State integrity**         | Can functions be called in an order that creates an invalid or unrecoverable state?                               |
| **External execution**      | Can callbacks, token behavior, approvals, or arbitrary calls create reentrancy or privilege problems?             |
| **Upgrade safety**          | Can initialization, implementation changes, storage assumptions, or migrations compromise control or accounting?  |
| **Integration correctness** | Do token ordering, decimals, return values, interfaces, and external protocol assumptions match reality?          |
| **Liveness and recovery**   | Can a user, dependency, keeper failure, or unexpected revert permanently block critical operations?               |

The implementation reviewer does not stop after checking common vulnerability classes. Project-specific logic is often where the most material defects are found.

### Typical adversarial questions

Reviewers may ask:

* What happens if the same action is repeated?
* What happens if an external call re-enters through another function?
* What happens if a balance changes without the expected function being called?
* What happens if supply reaches zero and later becomes nonzero?
* What happens if a privileged role changes midway through a lifecycle?
* What happens if a dependency reverts, returns an unexpected value, or changes state between two calls?
* What happens if a user deliberately chooses the worst possible transaction ordering?

The goal is not only to confirm intended flows but to search for valid call sequences that violate intended security properties.

***

## Phase 5 — Economic and Mathematical Review

DeFi security requires more than implementation correctness.

A contract can execute exactly as written and still expose users to loss through flawed accounting, pricing, or incentive assumptions.

Economic review covers areas such as:

* share pricing and exchange rates;
* deposits and withdrawals;
* reward distribution;
* fee calculations;
* precision and rounding;
* solvency and collateralization;
* liquidation behavior;
* yield accounting;
* oracle dependence;
* price manipulation;
* slippage assumptions;
* incentive compatibility;
* MEV and transaction ordering;
* donation and inflation attacks;
* first-depositor and zero-supply behavior;
* reward capture around entry and exit;
* accounting drift over time.

### Invariant-oriented analysis

Where possible, critical economic properties are expressed as invariants that can guide both reasoning and later simulation.

Examples include:

* total user claims must not exceed economically controlled assets;
* an unprivileged user must not increase their claim without providing corresponding value;
* share ownership and vault accounting must remain consistent;
* exiting users must not leave value that later users can capture unfairly;
* configured fee limits must remain enforceable under every reachable path;
* reward distribution must not exceed funded or earned rewards;
* liquidation or conversion paths must not create protocol bad debt under the documented assumptions.

An invariant is useful because it describes **what must remain true**, not merely which function was expected to behave correctly.

***

## Security Properties We Test

The exact test plan is protocol-specific. The following categories describe the security properties CurveYield Security commonly investigates without turning the methodology into a fixed checklist.

### Asset safety and solvency

We examine whether deposits, withdrawals, shares, rewards, fees, strategy balances, residual assets, and debt relationships remain internally consistent through normal and adversarial state transitions.

### Authorization and governance

We test whether roles, ownership, timelocks, keepers, guardians, governance, and emergency controls are limited to their intended authority and remain safe during handoffs or configuration changes.

### Numerical correctness

We review decimal normalization, fixed-point precision, rounding direction, basis-point calculations, rate conversions, accumulation formulas, and edge conditions where small arithmetic differences can become economic loss.

### Reentrancy and external execution

We examine callbacks, nested calls, token hooks, arbitrary execution, approval behavior, call ordering, and cross-function interactions that may transfer control before internal state is safe.

### Oracle and market safety

We review price freshness, manipulation resistance, liquidity assumptions, decimal handling, fallback behavior, quote timing, slippage protection, and the consequences of price movement between observation and execution.

### Upgrade and migration safety

We examine initialization, reinitialization, implementation authority, storage compatibility, configuration persistence, migration sequencing, stale approvals, and upgrade-time attack windows.

### Liveness and recovery

We look for conditions that can freeze withdrawals, block reward processing, strand assets, prevent recovery after a failed dependency, or make a critical operation depend on one unavailable actor.

### MEV and sequencing

Where transaction ordering affects security, we examine front-running, back-running, sandwich exposure, stale quote assumptions, sequencing-sensitive rewards, and state changes between quote and execution.

### Third-party integrations

We compare interface assumptions, token behavior, approvals, return values, decimals, rates, revert behavior, and migration expectations against the external systems the protocol depends on.

***

## Why Manual Review and Economic Review Are Separate

The separation is intentional.

An implementation reviewer may correctly conclude that a formula is executed exactly as designed. An economic reviewer may then conclude that the formula's design creates insolvency, unfair value transfer, or manipulation risk.

Conversely, an economic model may be sound while the implementation introduces a rounding, access-control, or state-transition defect.

Using separate review perspectives reduces the chance that one interpretation of the design becomes the only interpretation tested.

***

## What Moves Forward

At the end of these phases, the audit should have:

* an exact scope and source identity;
* an explicit risk specification;
* an architecture and threat model;
* implementation-level security observations;
* economic and accounting analysis;
* candidate findings requiring validation;
* invariants and attack paths that can be tested technically where appropriate.

The next stage turns behavior-sensitive hypotheses into reproducible build and fork-simulation evidence, then validates which candidate findings are strong enough to enter the security record.

[Continue to Build, Fork Simulation & Findings Validation →](https://docs.curveyield.com/safety/build-fork-simulation-findings-validation.md)
