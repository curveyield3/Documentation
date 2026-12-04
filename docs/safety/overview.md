> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/safety/overview.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

# CurveYield Security Overview

CurveYield Security provides **evidence-backed security assessments for smart contracts and DeFi protocols**.

Our methodology combines independent specialist review, adversarial analysis, reproducible compilation, stateful fork testing, remediation verification, deterministic audit controls, and experienced human security oversight. The review process is executed by specialized AI security agents operating under a controlled multi-reviewer methodology rather than a single general-purpose model.

The trust model is deliberately conservative: **a reviewer saying that something was checked is not enough.** Security-critical conclusions must be tied to the correct source, the correct audit phase, and the evidence required by that phase before the Audit Controller can accept them.

> A security audit is a risk-reduction process, not a guarantee that software is free of vulnerabilities. Findings and conclusions apply only to the exact code, configuration, assumptions, and evidence reviewed during the engagement.

***

## What the Process Is Designed to Establish

A CurveYield Security engagement is designed to establish six things clearly.

| Assurance property           | What it means                                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Exact scope**              | The review is bound to an identifiable source revision and defined set of in-scope components.               |
| **Independent challenge**    | Security-critical areas are reviewed through separated specialist roles rather than a single reasoning path. |
| **Executable validation**    | Behavior-sensitive conclusions can be tested with reproducible compilation and stateful fork simulation.     |
| **Evidence binding**         | Technical evidence must correspond to the correct campaign, source revision, assignment, and phase.          |
| **Remediation verification** | Fixes are reviewed against the original failure mode instead of being accepted because code changed.         |
| **Controlled finalization**  | No individual reviewer can simply declare its own work sufficient to complete the audit.                     |

The result is intended to be a security assessment whose conclusions can be traced back to the work that produced them.

***

## What We Secure

CurveYield Security is designed for smart contract systems where failures can affect funds, protocol solvency, governance, accounting, or critical onchain operations.

Our review process can assess:

* Solidity smart contracts;
* DeFi protocols;
* vault and strategy systems;
* staking and reward distribution;
* token and share-accounting models;
* governance and permission systems;
* upgradeable contracts and proxy architectures;
* DEX and liquidity integrations;
* oracle-dependent systems;
* lending and collateral systems;
* third-party protocol integrations;
* fee and incentive mechanisms;
* privileged administration and emergency controls;
* deployment and configuration assumptions;
* stateful lifecycle behavior against live chain state.

The review is not limited to recognizable Solidity bug patterns. We evaluate whether the **system behaves securely as a protocol**: whether assets remain correctly accounted for, permissions remain constrained, invariants survive hostile state transitions, economic assumptions hold under stress, and integrations behave as the implementation expects.

***

## Our Audit Philosophy

### Security is a system property

Many material smart contract failures emerge from interactions rather than one obviously unsafe line of code.

Examples include:

* accounting that breaks after an unusual withdrawal sequence;
* a privileged role that bypasses an intended invariant;
* an oracle that is technically functional but economically manipulable;
* reward accounting that fails after supply reaches zero;
* a migration that leaves stale approvals or assets behind;
* an external call that becomes unsafe when composed with another contract;
* an initialization or governance sequence that creates a temporary attack window.

For that reason, CurveYield Security reviews **code, architecture, economics, permissions, lifecycle behavior, and external dependencies as one security model**.

### Evidence over assertion

Where a conclusion depends on executable behavior, we prefer reproducible evidence over unsupported narrative confidence.

Depending on the issue, evidence can include:

* exact source and commit references;
* compiler output;
* structured contract-call results;
* expected-revert results;
* local fork transactions;
* before-and-after balances;
* configuration reads;
* invariant checks;
* lifecycle assertions;
* source manifests;
* evidence artifacts tied to the audit campaign.

### Independent challenge

The first plausible answer is not automatically accepted.

Deep Assurance separates responsibilities across specialist review lanes so that architecture, implementation, economics, execution evidence, adversarial analysis, and final reporting are not collapsed into one reasoning thread.

Where clean-room independence is required, a reviewer receives the source and its own role instructions without being primed by another reviewer's proposed findings.

### Automation supports judgment; it does not replace validation

CurveYield Security is AI-driven, but raw model output is not an audit result.

Agents are assigned bounded roles. Their work is checked against phase requirements, source revisions, evidence requirements, and controller state. Technical execution is performed through a constrained Contract Automation environment. Findings are validated before they are eligible for the final report.

Experienced human security expertise remains part of the audit process, providing oversight, judgment, and additional review where human experience is valuable.

***

## The CurveYield Security Assurance Stack

The process separates methodology, security reasoning, technical execution, and process authority.

```mermaid
flowchart TD
    CLIENT[Audit Target] --> DA[Deep Assurance Methodology]
    DA --> AGENTS[Specialist Security Reviewers]
    DA --> CTRL[Audit Controller]

    AGENTS --> REVIEW[Architecture / Code / Economic Review]
    REVIEW --> EVIDENCE[(Evidence)]

    CTRL --> AUTO[Authorized Technical Execution]
    AUTO --> BUILD[Reproducible Compilation]
    AUTO --> FORK[Stateful Fork Simulation]
    BUILD --> EVIDENCE
    FORK --> EVIDENCE

    EVIDENCE --> VALIDATE[Findings Validation]
    VALIDATE --> FIX[Remediation Review]
    FIX --> REPORT[Final Security Report]
    REPORT --> CTRL
```

### Deep Assurance

Deep Assurance defines the required audit phases, reviewer roles, independence requirements, evidence obligations, remediation rules, severity handling, and publication conditions.

### Specialist security reviewers

Different reviewers focus on different failure classes so that one model is not responsible for discovering, validating, and approving every security conclusion.

### Contract Automation

Contract Automation provides controlled Solidity compilation and stateful fork simulation. Audited source is treated as untrusted input, and technical execution is separated from authority to advance the audit.

### Audit Controller

The Audit Controller is the authoritative campaign state machine. It determines whether assignments, evidence, phase transitions, remediation state, and finalization conditions satisfy the methodology.

A message, commit, simulation artifact, or report file may be evidence, but it does not become authoritative campaign state simply because it exists.

***

## Specialist Review Lanes

The mandatory audit lanes cover distinct parts of the security problem.

| Review lane                 | Primary responsibility                                                             |
| --------------------------- | ---------------------------------------------------------------------------------- |
| Scope Specification         | Exact scope, provenance, assumptions, source boundaries                            |
| Architecture & Threat       | Trust model, privilege, attack surfaces, systemic risk                             |
| Manual Implementation       | Function-level logic, state transitions, access control, integrations              |
| Economic & Accounting       | Solvency, accounting, math, incentives, prices, rewards                            |
| Build & Simulation Evidence | Reproducible compilation and stateful technical evidence                           |
| Adversarial No-Go           | Challenge assumptions and search for material attack paths                         |
| Final Report Coordination   | Consolidate accepted findings, remediation state, evidence, and final deliverables |

Some lanes are intentionally clean-room separated to reduce anchoring and correlated reasoning.

***

## The Adversarial Review Model

A security assessment must attempt to break the system, not merely confirm that normal flows appear reasonable.

Adversarial analysis can include:

* calling functions in unexpected order;
* repeating operations assumed to occur once;
* entering or exiting around reward events;
* attacking zero-supply or first-depositor states;
* exploiting rounding direction;
* manipulating price-sensitive assumptions;
* forcing stale accounting;
* combining privileged functions in unexpected ways;
* creating partial migrations;
* exploiting callbacks and external execution;
* deliberately causing dependency failures;
* front-running configuration changes;
* testing post-emergency states;
* combining individually low-risk behaviors into a material exploit path.

When a material issue depends on execution behavior, we prefer a concrete reproduction or structured simulation where technically practical.

***

## Why We Use Controlled AI Review

AI can examine large amounts of code, state, and adversarial behavior quickly. It can also introduce failure modes of its own: correlated reasoning, skipped instructions, overconfident conclusions, and tool-driven shortcuts.

Our process is designed around that reality.

The security proposition is **not**:

> Our AI says the contracts are secure.

It is:

> **Security claims must survive role separation, exact-source binding, independent challenge, evidence requirements, remediation review, and controller-enforced completion rules.**

The AI reviewers provide analytical scale. The process controls are intended to make that scale usable without treating model confidence as authority.

***

## Audit Process at a Glance

```mermaid
flowchart LR
    A[Scope & Provenance] --> B[Risk Specification]
    B --> C[Architecture & Threat Model]
    C --> D[Implementation Review]
    D --> E[Economic Review]
    E --> F[Exact Build]
    F --> G[Stateful Fork Simulation]
    G --> H[Findings Validation]
    H --> I[Remediation Review]
    I --> J[Security Outcome & Report]
```

A compile passing is not a security verdict. A simulation passing is not a security verdict. A reviewer producing a report is not a security verdict.

The assurance process is complete only when the required review topology, evidence, findings validation, remediation state, and finalization conditions have converged on one exact reviewed release.

***

## Continue through the audit lifecycle

The next page begins with engagement bootstrap, exact source provenance, risk specification, threat modeling, implementation review, and economic analysis.

[Continue to Scope, Threat Modeling & Code Review →](https://docs.curveyield.com/safety/scope-threat-modeling-code-review.md)
