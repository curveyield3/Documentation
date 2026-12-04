> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/safety/remediation-security-verdict-reporting.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

# Remediation, Audit Outcome & Reporting

A CurveYield Security engagement does not end when a vulnerability is discovered.

Validated findings must be triaged, proposed fixes must be reviewed against the original failure mode, residual risk must be established, and the final report must correspond to one exact reviewed release.

The process also keeps two concepts separate:

* **security findings**, which describe risk in the target system; and
* **audit-process failure**, which means the required assurance process could not be completed.

A vulnerable target can still be successfully audited if the vulnerability is correctly discovered and reported. An incomplete audit process, by contrast, does not receive a manufactured security verdict.

***

## Phase 9 — Remediation Review

A fix is not considered sufficient merely because the vulnerable line changed.

Remediation review asks whether the change:

* addresses the root cause;
* closes the original exploit or failure path;
* introduces a new bypass;
* changes accounting elsewhere;
* creates a new privilege path;
* breaks an integration assumption;
* changes storage or upgrade behavior;
* introduces a regression;
* leaves a partial variant of the original issue reachable.

Where execution behavior matters, targeted compilation or simulation can be repeated against the remediated source.

### Remediation state

The final security record distinguishes between findings that are:

* fixed and verified;
* acknowledged but unresolved;
* risk-accepted where that classification is valid;
* determined not to be an issue after validation;
* still under review.

The important question is not simply **"was code changed?"** It is **"what material security risk remains in the final reviewed source?"**

***

## Retesting the Original Failure Mode

When a finding has a reproducible failure path, the strongest remediation check is usually to replay that path against the proposed fix.

For example, a remediation review may:

1. reproduce the original issue against the affected revision;
2. identify the security property that failed;
3. inspect the proposed code change;
4. rerun the original sequence against the remediated revision;
5. add nearby adversarial variants where the fix may be bypassable;
6. confirm that unrelated critical behavior still functions as intended.

This helps distinguish a true fix from a patch that only blocks one surface expression of the bug.

***

## Phase 10 — Final Security Review and Reporting

The final phase consolidates the accepted work from every mandatory review lane into one security record.

The final report is not a transcript of raw AI output. It is the normalized result of the engagement after findings validation and remediation review.

The report is designed to identify:

* engagement scope;
* exact reviewed source revision;
* architecture and trust assumptions;
* methodology;
* validated findings;
* severity classifications;
* technical impact;
* affected components;
* remediation guidance;
* remediation status;
* residual risk;
* supporting evidence where appropriate;
* material limitations;
* final security outcome.

The Audit Controller verifies the mandatory completion conditions before the engagement can be treated as finalized.

Experienced human security review is also part of finalization, providing judgment and oversight alongside the controller-enforced completion checks.

***

## Finding Severity

CurveYield Security uses five security-finding severities.

| Severity          | Meaning                                                                                                                                        |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Critical**      | A realistic path to catastrophic loss, irreversible compromise, or failure of a core protocol security property.                               |
| **High**          | A significant vulnerability that can materially threaten funds, solvency, protocol integrity, privileged control, or critical user operations. |
| **Medium**        | A meaningful security weakness with constrained reachability, additional preconditions, or narrower impact.                                    |
| **Low**           | A limited-impact security or hardening issue that should be corrected but does not normally create immediate material compromise.              |
| **Informational** | A defensive-engineering, maintainability, clarity, or documentation observation without direct material security impact.                       |

Severity is determined from the realistic impact and exploit conditions in the reviewed system rather than from a vulnerability name alone.

Factors can include:

* affected assets;
* required privilege;
* realistic exploitability;
* economic preconditions;
* user interaction requirements;
* recovery possibilities;
* effect on protocol integrity or solvency.

***

## Security Outcome

The current Deep Assurance policy derives the final security outcome from the **residual findings after remediation review**, not from how many issues were discovered during the audit.

Finding serious vulnerabilities is not evidence that an audit failed. Discovering them is part of the purpose of the review.

### PASS — No unresolved High or Critical findings

A finalized engagement can receive `PASS` when:

* all mandatory phases and assignments have successfully completed;
* no mandatory process phase is in `FAIL`;
* remediation review is complete;
* no unresolved High or Critical finding remains;
* publication and delivery requirements are satisfied.

A PASS does **not** mean "zero findings" or "guaranteed safe."

A PASS report may still contain:

* historical findings that were fixed and verified;
* unresolved Medium findings;
* unresolved Low findings;
* Informational observations;
* documented assumptions and limitations.

For user-facing presentation, CurveYield Security should pair PASS with the residual finding counts rather than displaying a context-free green badge.

For example:

> **PASS — No unresolved High or Critical findings**\
> Residual findings: 0 Critical · 0 High · 2 Medium · 3 Low

That format is illustrative. Actual counts must come from the engagement's final accepted finding set.

### NO\_GO — Unresolved High or Critical risk remains

A finalized engagement receives `NO_GO` when at least one validated High or Critical security finding remains unresolved after remediation review.

`NO_GO` is a security verdict about the final reviewed state.

It is not the same as an audit-process failure.

### Incomplete process — No security verdict

If a mandatory audit phase cannot be completed, the controller does not convert that failure into PASS or NO\_GO.

The engagement remains incomplete because the required assurance process did not successfully conclude.

This distinction prevents missing evidence from being mistaken for evidence of safety or insecurity.

***

## Process Failure and Recovery

A process phase can fail because CurveYield Security cannot establish the evidence required to complete it.

Examples can include:

* required source cannot be obtained through the required procedure;
* required technical execution cannot be completed;
* evidence cannot be validated;
* a mandatory capability is unavailable;
* a required recovery procedure was attempted and could not succeed.

A process `FAIL` means:

**CurveYield Security does not have sufficient admissible evidence to complete the required audit methodology.**

Before a mandatory phase is allowed to fail, Deep Assurance requires the applicable recovery procedures to be attempted and recorded.

This prevents the first tool error, temporary integration problem, or reviewer inconvenience from becoming an excuse to silently skip required security work.

***

## Reporting Standard for Findings

A material finding should provide enough information for a developer to understand the failure and for a later reviewer to evaluate the remediation.

A complete finding normally includes:

* title;
* severity;
* affected component;
* technical description;
* violated security property;
* impact;
* exploit or failure conditions;
* relevant assumptions;
* evidence or reproduction where appropriate;
* remediation recommendation;
* final remediation state.

Raw tool output is not treated as a finished finding.

Likewise, a speculative model concern is not published as a validated vulnerability merely because it sounds plausible.

***

## What a Final Report Is Designed to Let a Reader Answer

A good security report should make the important questions easy to answer:

* What exact code was reviewed?
* What was excluded from scope?
* Which trust assumptions does the system depend on?
* What material attack paths were identified?
* Which findings were technically validated?
* Which findings were fixed?
* Which risks remain?
* What is the highest unresolved severity?
* What limitations apply to the conclusions?
* Is the final outcome PASS, NO\_GO, or incomplete with no verdict?

The report should prioritize those answers over exposing internal workflow complexity that does not help the reader assess risk.

***

## Engagement Deliverables

When an engagement reaches successful finalization, the process is designed to produce a security package that can include:

### Final security report

The client-facing record of scope, methodology, findings, remediation state, residual risk, outcome, and limitations.

### Remediation review

A clear record of how proposed fixes affected the validated findings and whether behavior-sensitive fixes were retested.

### Supporting technical evidence

Where appropriate, build and simulation artifacts supporting material conclusions.

### Exact release identity

A binding between the report and the specific source revision reviewed so that later code changes are not silently covered by an older conclusion.

These are methodology-defined deliverables. Engagement records should identify the exact reviewed release and evidence to which the deliverables correspond.

***

## Audit Limitations

No security audit can establish that a system contains no vulnerabilities.

Conclusions remain subject to the boundaries of the engagement, including:

* the exact source provided;
* the components included in scope;
* deployment assumptions;
* the behavior of external dependencies;
* chain state tested;
* protocol configuration reviewed;
* evidence available during the engagement;
* code changes made after the reviewed release;
* unknown vulnerabilities in dependencies or infrastructure outside scope.

Security review should therefore be one layer in a broader program that can also include:

* internal testing;
* invariant and fuzz testing;
* secure deployment procedures;
* monitoring;
* access-control hardening;
* multisig, timelock, or governance controls;
* incident-response planning;
* bug bounties;
* review of material upgrades.

***

## Next: how the audit process itself is secured

The final page explains how CurveYield Security controls AI reviewer authority, clean-room independence, evidence admission, exact release binding, Contract Automation, and the Audit Controller.

[Continue to Audit Integrity & Verification →](https://docs.curveyield.com/safety/audit-integrity-verification.md)
