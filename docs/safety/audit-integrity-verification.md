> For the complete documentation index, see [llms.txt](https://docs.curveyield.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://docs.curveyield.com/safety/audit-integrity-verification.md). Agents can also search and read this documentation through its [MCP server](https://docs.curveyield.com/~gitbook/mcp).

# Audit Integrity & Verification

CurveYield Security is designed around a simple trust principle: **important security conclusions should not depend on trusting an AI agent's confidence, memory, or self-reported compliance.**

The Deep Assurance process separates security reasoning from process authority. Specialist AI reviewers analyze the protocol, experienced human security experts provide oversight and judgment, Contract Automation produces controlled technical evidence, and the Audit Controller determines whether the required work is admissible and whether an engagement may advance.

This page explains the controls behind that model and the limits of what those controls prove.

***

## Trust the Process, Then Verify the Evidence

The audit system is intentionally structured so that no single reviewer can establish the final security state by assertion alone.

A security conclusion can pass through several distinct controls:

1. the target source is identified and revision-bound;
2. the relevant reviewer receives a defined role and phase;
3. that reviewer is authorized for the applicable instruction set;
4. analysis or technical evidence is submitted against the active source revision;
5. evidence is validated for the correct campaign, assignment, and phase;
6. candidate findings are independently challenged and normalized;
7. remediation is reviewed against the original failure mode;
8. the final residual-risk state is derived from accepted findings;
9. the controller verifies that the mandatory assurance topology is complete before finalization.

This does not make any single model infallible. It reduces the amount of trust placed in any one model by requiring important conclusions to survive a controlled process.

***

## What Is Bound and Why It Matters

| Security object     | What the process binds                                                | Why it matters                                                               |
| ------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Audit target        | Repository/package, path, source revision                             | Prevents evidence from silently referring to different code                  |
| Reviewer work       | Actor, session, role, phase, assignment                               | Prevents one worker from implicitly acting as every reviewer                 |
| Instructions        | Exact release and applicable instruction files                        | Prevents stale or incomplete operating rules from being silently reused      |
| Technical execution | Source revision, execution profile, compiler/simulation parameters    | Makes build and simulation evidence attributable                             |
| Findings            | Canonical finding identity, affected source, validation state         | Prevents raw hypotheses from becoming final findings by repetition           |
| Remediation         | Fix revision and original finding                                     | Makes it possible to determine whether the actual failure mode was addressed |
| Finalization        | Accepted lanes, gates, evidence, residual severity, publication state | Prevents an incomplete audit from being represented as complete              |

The goal is **traceability from security claim back to the exact material and process that produced it**.

***

## AI Reviewer Governance

CurveYield Security uses specialized AI reviewers, but model output does not automatically become authoritative audit state.

### Role-bound work

Reviewers operate under defined responsibilities such as:

* scope and provenance;
* architecture and threat modeling;
* implementation review;
* economic and accounting review;
* build and simulation evidence;
* adversarial challenge;
* final report coordination.

A reviewer is not assumed to have universal authority simply because it can access the repository or generate a document.

### Phase-bound authority

Authorization is scoped to the active audit phase. Moving to a different phase can require a new authorization bound to the instructions that apply there.

This is intended to prevent an earlier permission from becoming an open-ended license to perform later work under stale rules.

### Assignment ownership

Substantive work is tied to explicit assignments with an expected role, source revision, evidence class, and review state.

Assignments can be rejected, returned for rework, superseded, or replaced rather than being accepted merely because a worker produced output.

***

## Instruction Authorization

One failure mode of autonomous agents is proceeding after only partially reading or incorrectly reconstructing their operating instructions.

Deep Assurance therefore uses a controller-enforced instruction authorization mechanism before substantive work is accepted for a protected role and phase.

The authorization is bound to information including:

* actor identity;
* session identity;
* role;
* audit phase;
* exact instruction release;
* exact applicable instruction files;
* expected file digests;
* required rule acknowledgements.

### Full-byte instruction witnesses

The current Deep Assurance release does not accept a proof constructed only from a catalog of file names and hashes.

The authorization must be derived from the complete bytes of the applicable instruction files, and those bytes must match the expected digests before the proof is accepted.

This provides evidence that the reviewer possessed the exact instruction material required for that authorization scope.

It does **not** claim to prove the private semantic understanding of an AI model. The mechanism is an execution-authorization control, not a claim that software can read a model's mind.

That distinction is deliberate: CurveYield Security should only claim what the control can mechanically establish.

***

## Clean-Room and Independent Challenge Controls

Multi-agent review only provides meaningful diversity if every reviewer is not simply repeating the first reviewer's conclusions.

Deep Assurance uses separated review lanes and, where required, clean-room review.

A clean-room reviewer can receive:

* the target source;
* the relevant role instructions;
* necessary architectural facts;

without being preloaded with another reviewer's proposed findings.

The purpose is to reduce correlated reasoning and anchoring. Independent review does not guarantee disagreement, but it makes agreement more meaningful because it is less likely to be a consequence of shared prompting.

An additional adversarial lane is responsible for challenging assumptions and searching for material reasons the system should not receive a favorable outcome.

***

## Controller Authority

The Audit Controller is the authoritative state machine for the Deep Assurance campaign.

Direct side effects do not automatically advance the campaign.

For example, the existence of any of the following does not by itself satisfy a mandatory audit gate:

* a chat message;
* a GitHub commit;
* a Markdown report;
* a simulation artifact;
* a finding file;
* a generated PDF.

Those objects may be evidence, but the corresponding controller transition must still be valid and accepted.

This distinction matters because an autonomous reviewer may have access to tools outside the controller. The process is designed so that using another tool does not silently grant the reviewer authority to mark its own work complete.

***

## Evidence Admission

A technical artifact is useful only if it can be attributed to the correct audit target and purpose.

The evidence process checks relationships such as:

* does this artifact belong to the active campaign?
* does it correspond to the expected source revision?
* was it produced for the correct assignment and phase?
* was the execution profile authorized for that phase?
* does the result identify the expected execution environment?
* does the finding cite or otherwise identify the affected source?
* does remediation evidence correspond to the revision containing the claimed fix?

This helps prevent a subtle but serious automated-audit failure: **valid technical output being attached to the wrong source, finding, or security conclusion.**

***

## Source and Release Reproducibility

A security conclusion is meaningful only for the code and assumptions that were actually reviewed.

CurveYield Security therefore treats source and release identity as part of the assurance model.

Depending on the engagement, reproducibility data can include:

* source repository or uploaded source package;
* exact source commit or package digest;
* project path;
* included and excluded components;
* compiler version and relevant build settings;
* execution profile;
* simulation chain and fork state;
* Contract Automation release;
* Audit Controller release;
* Deep Assurance instruction release;
* evidence artifact digests;
* final report artifact identity.

A later repository commit does not automatically inherit the conclusions of an earlier review.

Likewise, a newer internal runner or controller does not silently become part of the assurance basis of an already-bound audit campaign.

***

## Contract Automation Trust Boundary

Contract Automation is intentionally narrower than a general CI runner.

Audited source is treated as **untrusted input**.

Project material does not receive automatic authority to:

* execute arbitrary shell commands in the trusted runner;
* run repository-supplied package scripts as privileged audit steps;
* choose arbitrary trusted RPC endpoints;
* inject private keys;
* broadcast user-supplied signed transactions to public chains;
* change controller state;
* approve its own findings;
* declare an audit PASS.

State-changing audit workflows execute against the controlled local simulation environment rather than being used as a mechanism for operating public-chain assets.

This boundary allows reviewers to investigate realistic protocol behavior without treating the project under review as trusted execution code.

***

## Technical Execution Profiles

The primary documentation uses plain-language terms such as **Reproducible Compilation** and **Stateful Fork Simulation** because those describe the security function a client cares about.

For reproducibility, the current Deep Assurance release binds those functions to the following technical profiles:

| Capability                        | Current authorized profile  |
| --------------------------------- | --------------------------- |
| Reproducible Solidity compilation | `github-native-compile-v1`  |
| Stateful fork simulation          | `github-native-simulate-v1` |

These identifiers are implementation references. They are not security verdicts and are not intended to replace the broader methodology.

***

## Verification Chain

The assurance model can be viewed as a chain of attribution:

```mermaid
flowchart LR
    A[Exact Source] --> B[Authorized Reviewer]
    B --> C[Analysis / Technical Evidence]
    C --> D[Evidence Admission]
    D --> E[Finding Validation]
    E --> F[Remediation Review]
    F --> G[Residual Risk]
    G --> H[Final Report]
    H --> I[Controller Finalization]
```

A break in a mandatory part of that chain should not be repaired by simply asserting that the missing step was probably satisfied.

Where a mandatory process requirement cannot be completed after the required recovery procedures, the engagement remains incomplete rather than receiving a manufactured security verdict.

***

## Organizational Independence

There are two different meanings of independence in security work, and they should not be conflated.

### Reviewer independence

Deep Assurance uses separated reviewer roles and clean-room controls to reduce correlated reasoning within an engagement.

This is **procedural independence between review lanes**.

### Organizational independence

If CurveYield Security reviews contracts developed by CurveYield itself, that work is an **internal security assessment performed using the CurveYield Security methodology**. It should not be described as an independent third-party audit.

When CurveYield Security reviews a system developed by an unrelated external organization, the organizational relationship is different and can be described accordingly.

Being explicit about this distinction is part of the trust model.

***

## How Engagement Evidence Should Be Presented

Engagement-specific verification material should identify the exact audit target and the evidence supporting the published security record.

A verification record can identify facts such as:

* exact audited source revision;
* exact final remediation revision;
* applicable methodology and controller release;
* report digest;
* unresolved finding counts by severity;
* relevant evidence identities;
* deployment identity where the engagement explicitly covered a deployment.

CurveYield Security should not publish placeholder records, synthetic success statistics, or example engagements in a form that could be mistaken for real audit history.

***

## What These Controls Do Not Prove

No process control proves that software contains no vulnerabilities.

The controls on this page are designed to improve:

* reviewer accountability;
* source attribution;
* evidence reproducibility;
* independence of analysis;
* resistance to skipped process steps;
* remediation traceability;
* integrity of finalization.

They do not eliminate:

* unknown vulnerability classes;
* model reasoning errors;
* incomplete threat assumptions;
* flaws in third-party dependencies;
* untested chain states;
* future code changes;
* deployment changes after review;
* risks outside the defined audit scope.

A CurveYield Security audit is therefore a structured risk-reduction process, not a guarantee of absolute safety.

***

## Current Technical Reference

The methodology documented in this section currently uses the following Deep Assurance baseline:

| Component                      | Release identity                           |
| ------------------------------ | ------------------------------------------ |
| Deep Assurance skill release   | `ai-auditor-deep-assurance-v6@16.14.0`     |
| Skill package version          | `16.14.0`                                  |
| Process                        | `deep-assurance-v6`                        |
| Audit Controller repository    | `CurveYield/audit-controller`              |
| Pinned Audit Controller commit | `48b031f06c7d7ed3573b42e371e123299722b451` |
| Reproducible compile profile   | `github-native-compile-v1`                 |
| Stateful simulation profile    | `github-native-simulate-v1`                |

The Contract Automation platform can evolve independently of this methodology. A newer runner, RPC router, engine, or interface does not automatically become authoritative for an existing Deep Assurance release. A future methodology release must deliberately validate and repin any newer execution baseline before it becomes part of the audit authority.

***

## The CurveYield Security Trust Standard

The intended trust proposition is not **"our AI says the contracts are secure."**

It is:

**security claims must be tied to an exact target, produced under controlled reviewer authority, challenged by independent roles, supported by admissible evidence where evidence is required, reviewed after remediation, and accepted by a controller that the individual reviewer does not control.**

That is the standard the rest of the CurveYield Security methodology is designed to enforce.
