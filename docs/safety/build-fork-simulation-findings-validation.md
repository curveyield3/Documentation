> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/safety/build-fork-simulation-findings-validation.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

# Build, Fork Simulation & Findings Validation

Static reasoning is essential, but some security conclusions depend on executable behavior: deployed dependencies, real protocol state, multi-step lifecycle transitions, role configuration, liquidity conditions, or exact revert behavior.

For those cases, CurveYield Security uses controlled technical execution to turn security hypotheses into reproducible evidence.

The execution environment is intentionally constrained. Audited project code is treated as untrusted input, source identity is pinned, and technical artifacts must be admitted into the audit process before they can support a finding.

***

## Phase 6 — Reproducible Compilation

We verify the audited source under explicit compiler and build parameters.

The build is tied to information such as:

* the audit campaign;
* the active assignment;
* the exact source revision;
* the authorized execution release;
* compiler version;
* optimizer settings;
* EVM target settings where applicable;
* `viaIR` configuration where applicable;
* deterministic request and artifact identities.

### What compilation establishes

A successful compile establishes that the exact reviewed source can be built under the tested settings and creates a reproducible technical record.

A failed compile is also evidence. It may expose:

* incomplete source;
* incompatible dependencies;
* incorrect compiler assumptions;
* broken configuration;
* source/release mismatch;
* implementation defects.

**Compilation is an evidence gate, not a security verdict.** A contract can compile perfectly and still be critically unsafe.

***

## Phase 7 — Stateful Fork Simulation

Many protocol risks only become clear when the system interacts with realistic chain state.

CurveYield Security can use local stateful forks to investigate behavior against existing onchain contracts and state while keeping audit mutations inside the simulation environment.

### Fork simulation can test

* deployment and initialization sequences;
* contract configuration;
* access-control behavior;
* external protocol integrations;
* deposits and withdrawals;
* claims and reward distribution;
* conversions and swaps;
* migrations and role changes;
* emergency operations;
* zero-supply and first-depositor states;
* accounting invariants;
* expected reverts;
* adversarial transaction sequences;
* behavior against real deployed dependencies.

### Structured execution

The audit runner uses a controlled workflow grammar rather than accepting arbitrary project-supplied shell commands as trusted execution.

Typical local operations can include:

* deploy a contract;
* call a function;
* make a static call;
* assert a return value;
* assert a balance or configuration value;
* expect a revert;
* modify local account balances for test setup;
* advance local time or blocks;
* snapshot local state;
* revert to a snapshot;
* replay alternative branches from the same starting state.

This makes complex state transitions testable without giving the project under review arbitrary authority over the trusted audit runner.

### Live state, local mutation

The fork can read state from configured blockchain RPC providers, but the audit's state-changing workflow operations execute against the local fork.

The purpose is to reproduce realistic protocol interactions without using the audit process to operate live public-chain assets.

***

## What Technical Evidence Can Establish

Different security claims require different evidence.

| Security question                                            | Example evidence                                                             |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| Does the exact source compile under the documented settings? | Compiler result, settings, source manifest, artifact identity                |
| Can an unauthorized account call a privileged function?      | Local fork call with expected authorization revert                           |
| Does a withdrawal conserve accounting?                       | Before/after balances, shares, assets, and relevant state variables          |
| Does a migration revoke or preserve the correct permissions? | Pre-migration and post-migration role/allowance assertions                   |
| Can a zero-supply transition corrupt rewards?                | Multi-step lifecycle reproduction across supply reaching zero and restarting |
| Does an integration behave as the source assumes?            | Calls against the real deployed dependency inside the fork                   |
| Does a proposed fix stop the original exploit path?          | Re-run of the original reproduction against the remediated source            |

Technical evidence does not replace manual review. It helps resolve questions for which execution behavior is materially relevant.

***

## Illustrative Evidence Example

The following is an **illustrative format**, not evidence from a completed CurveYield Security audit.

> **Security claim:** an unauthorized caller must not be able to replace the active strategy.\
> **Method:** stateful fork simulation.\
> **Setup:** deploy or load the target configuration, assign the intended administrator, then call the strategy-change function from an unprivileged account.\
> **Expected result:** authorization revert and no strategy state change.\
> **Evidence:** revert result plus before/after strategy address assertion.\
> **Source binding:** exact source revision and execution request identity recorded with the artifact.

A more complex finding might require a sequence rather than one call:

> **Illustrative hypothesis:** reward accounting becomes inconsistent after total supply reaches zero and later restarts.\
> **Method:** deposit → accrue rewards → fully exit → modify the relevant reward state → redeposit → compare expected and actual entitlement.\
> **Validation:** balances and accounting variables are asserted at each relevant boundary.\
> **Remediation test:** the same sequence is replayed against the proposed fix.

These examples show the evidence model. They are not presented as historical audit results.

***

## Phase 8 — Findings Validation

Potential vulnerabilities are not automatically promoted into the final security report.

Findings validation asks whether a candidate issue is:

* technically correct;
* applicable to the exact source revision;
* reachable under realistic assumptions;
* reproducible where reproduction is appropriate;
* distinct from other findings;
* supported by sufficient evidence or reasoning;
* classified at the appropriate severity;
* explained clearly enough to remediate and retest.

This stage is especially important in an AI-driven process because it prevents raw hypotheses, duplicated concerns, unsupported model output, and technically interesting but irrelevant observations from being treated as established vulnerabilities.

### Candidate issue versus validated finding

A reviewer may raise many candidate issues during analysis.

A candidate becomes part of the canonical security record only after the validation process establishes that it belongs there.

This distinction allows reviewers to explore aggressively without requiring every speculative concern to become a published finding.

***

## Evidence Admission

A technically valid artifact can still be unusable if it belongs to the wrong source, phase, or assignment.

The audit process therefore checks relationships such as:

* Does the artifact belong to the correct campaign?
* Does it correspond to the active source revision?
* Was it produced for the expected phase and assignment?
* Was the execution capability authorized for that phase?
* Does the artifact identify the expected execution environment?
* Does the finding reference the affected code or state?
* Does remediation evidence correspond to the revision containing the claimed fix?

This reduces a subtle but serious failure mode in automated systems: **correct output being attached to an incorrect security conclusion.**

***

## The Execution Trust Boundary

The audit runner treats submitted project material as untrusted input.

Project source does not receive automatic authority to:

* execute arbitrary shell commands in the trusted runner;
* run repository-supplied package scripts as privileged audit steps;
* choose arbitrary trusted RPC endpoints;
* inject private keys;
* broadcast user-supplied signed transactions to public chains;
* modify the Audit Controller;
* approve its own findings;
* declare an audit PASS.

External RPC access is fail-closed: unsupported external methods are not silently forwarded as arbitrary provider calls.

This boundary is part of the audit system's own security model. A service intended to review untrusted contracts should not require trusting those contracts as execution code.

***

## Source and Release Reproducibility

Technical evidence is only meaningful when a reviewer can identify what produced it.

Depending on the engagement, evidence can be bound to:

* source repository or source package;
* exact source commit or digest;
* project path;
* compiler version and settings;
* execution capability;
* simulation chain and fork state;
* trusted runner release;
* controller and methodology release;
* request identity;
* artifact digest.

A newer repository commit does not automatically inherit an earlier audit conclusion.

Likewise, improvements to the execution platform do not silently alter an audit campaign already bound to a validated execution release.

Exact technical profile names and the current pinned release identities are documented on [Audit Integrity & Verification](https://docs.curveyield.com/safety/audit-integrity-verification.md) so this page can remain focused on what the security process does rather than internal implementation labels.

***

## From Evidence to Security Finding

A typical evidence-backed path looks like this:

```mermaid
flowchart LR
    A[Security Hypothesis] --> B[Source-Bound Test]
    B --> C[Controlled Execution]
    C --> D[Evidence Artifact]
    D --> E[Evidence Admission]
    E --> F[Independent Findings Validation]
    F --> G[Canonical Finding]
```

Not every finding requires executable reproduction. Some authorization, architectural, mathematical, or governance defects can be established directly from source and protocol design.

The principle is narrower: **when execution evidence materially improves confidence in a security conclusion, the process should prefer reproducible evidence over unsupported assertion.**

***

## Next: remediation and security outcome

Validated findings move into remediation review. The next page explains how fixes are retested, how residual severity is determined, and what PASS, NO\_GO, and an incomplete audit process actually mean.

[Continue to Remediation, Audit Outcome & Reporting →](https://docs.curveyield.com/safety/remediation-security-verdict-reporting.md)
