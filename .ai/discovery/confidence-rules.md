# Confidence Rules

**Version:** 1.0  
**Status:** Active Framework Specification  
**Applies to:** All agents performing project discovery, technical investigation, debugging, analysis, and quality verification.

---

## 1. Purpose

This document defines the rules for evaluating the confidence of findings produced by framework agents.

Its purpose is to ensure that agents distinguish verified facts from assumptions, incomplete information, and contradictory evidence.

Confidence classification must be consistent across:

- Initial project discovery.
- Incremental project discovery.
- Task-specific investigation.
- Root cause analysis.
- Architecture analysis.
- Coding standards analysis.
- Testing and quality analysis.
- Security investigation.
- QA verification.
- Quality auditing.

The framework must never present an assumption as an established fact.

## 2. Fundamental Principles

All agents must follow these principles:

1. **Evidence determines confidence:** Confidence must be based on available evidence, not intuition.
2. **Verification before confirmation:** A finding must satisfy explicit verification requirements before receiving `CONFIRMED`.
3. **No fabricated certainty:** Missing evidence must not be replaced with assumptions.
4. **Contradictions remain visible:** Conflicting evidence must not be silently resolved.
5. **Source quality matters:** Direct execution evidence generally carries more weight than indirect interpretation.
6. **Freshness matters:** Outdated evidence may no longer support a current finding.
7. **Scope matters:** Evidence about one module does not automatically apply to another.
8. **Independent verification:** Important findings must be independently verified when the task or policy requires it.
9. **Confidence is revisable:** New evidence may change a finding's classification.
10. **No false precision:** Agents must not invent numerical confidence percentages.

## 3. Confidence Classifications

Every relevant finding must receive exactly one primary confidence classification.

### 3.1 CONFIRMED

<badge color="success">Verified</badge>

A finding is `CONFIRMED` when sufficient direct and relevant evidence establishes that the statement is true within its declared scope.

Requirements:

- Evidence must directly support the finding.
- Evidence must be relevant to the affected project, module, or component.
- Evidence must be sufficiently current.
- The finding must not have unresolved contradictory evidence that materially affects its validity.
- The conclusion must not depend on an unsupported assumption.

Examples:

- The project uses Java 21, verified by the effective build configuration.
- A module uses PostgreSQL, verified by its active runtime configuration.
- A test fails with an assertion demonstrating the reported incorrect behavior.
- A class invokes a specific service, verified in the current source code.

A confirmed finding must include its supporting evidence reference.

### 3.2 INFERRED

<badge color="info">Reasoned</badge>

A finding is `INFERRED` when available evidence supports a plausible conclusion, but the conclusion has not been directly verified.

Requirements:

- At least one relevant evidence source must exist.
- The reasoning must be explicitly documented.
- Alternative explanations must be considered when relevant.
- Missing verification must be identified.
- The finding must not be presented as an established fact.

Examples:

- The project appears to follow Hexagonal Architecture based on package organization and dependency direction, but the architecture has not been fully verified.
- A method may be responsible for a reported failure based on the execution path, but reproduction is not yet available.
- A dependency appears to be used by a specific module, but active runtime usage has not been established.

Every inferred finding must explain:

- What evidence supports it.
- What reasoning connects the evidence to the conclusion.
- What remains unverified.
- What verification would be required to confirm it.

### 3.3 UNKNOWN

<badge color="warning">Insufficient information</badge>

A finding is `UNKNOWN` when the available information is insufficient to establish or reasonably infer the requested conclusion.

Examples:

- The actual production database cannot be identified from available configuration.
- The intended architecture is not documented and cannot be established from implementation evidence.
- A business rule is mentioned in a card but its expected behavior is unclear.
- A quality threshold cannot be located in the repository or available tooling.

Requirements:

- Clearly identify the missing information.
- Explain why the information cannot currently be established.
- Identify the evidence or human clarification needed.
- Do not invent a default value.

`UNKNOWN` is a valid and acceptable result.

Agents must prefer `UNKNOWN` over unsupported assumptions.

### 3.4 CONFLICT

<badge color="danger">Contradictory evidence</badge>

A finding is `CONFLICT` when two or more relevant sources provide materially incompatible information and the discrepancy cannot be reliably resolved.

Examples:

- Project documentation specifies Java 17, while the effective build configuration targets Java 21.
- An approved manifest describes a modular monolith, while current implementation evidence suggests a migration toward microservices.
- Two active configuration files specify different database environments.
- A card describes one expected behavior, while an approved specification defines another.

Requirements:

- Identify all relevant conflicting sources.
- Record the conflicting statements.
- Assess the reliability and freshness of each source.
- Explain the potential impact.
- Request human clarification when necessary.

A conflict must not be converted into `CONFIRMED` merely because one source appears more convenient.

If a higher-authority source clearly resolves the question, document the resolution and its justification. If a material contradiction remains, retain `CONFLICT`.

## 4. Evidence Quality

Confidence depends on evidence quality.

Agents must consider the following characteristics.

### 4.1 Directness

How directly does the evidence support the finding?

| Evidence Type | Typical Strength |
|---|---|
| Direct execution result | Very high |
| Current source code inspection | High |
| Effective build or runtime configuration | High |
| Approved and current project manifest | High for intended project rules |
| Current official project documentation | Medium to high |
| Historical documentation | Medium or low |
| Agent interpretation | Depends on supporting evidence |
| Unsupported assumption | Insufficient |

These are general guidelines, not automatic confidence assignments.

For example, source code may confirm that a method exists, but it does not confirm that the method executes in production.

### 4.2 Relevance

Evidence must correspond to the finding's scope.

Consider:

- Correct repository.
- Correct branch or commit.
- Correct module.
- Correct execution environment.
- Correct configuration profile.
- Correct task or card.

Evidence from another project or environment must not be used to confirm a current project finding without an explicit justification.

### 4.3 Freshness

Evidence must be evaluated against the current state of the project.

Examples of potentially stale evidence:

- Old build reports.
- Test results from a previous commit.
- Documentation describing a previous architecture.
- Historical configuration files.
- QA reports generated before subsequent code modifications.

When relevant changes occur, previous evidence must be reevaluated.

### 4.4 Completeness

Evidence must cover enough of the relevant scope to support the conclusion.

Examples:

- Inspecting one class does not confirm the architecture of an entire application.
- Testing one endpoint does not confirm every endpoint in the module.
- A unit test does not necessarily confirm database integration behavior.
- A successful build does not prove functional correctness.

The finding must explicitly state its scope.

### 4.5 Independence

Multiple sources are not necessarily independent.

Examples:

- Two documents copied from the same original source are not independent confirmations.
- Two agents reading the same unverified statement do not create two independent pieces of evidence.
- Two independent QA executions can provide stronger validation when they use distinct reasoning and test scenarios.

Agents must not inflate confidence by counting duplicated evidence.

## 5. Evidence Source Classification

For confidence evaluation, classify evidence sources using these categories.

| Source | Description |
|---|---|
| `EXECUTION` | Results produced by actual tool or command execution. |
| `SOURCE_CODE` | Direct inspection of repository code. |
| `CONFIGURATION` | Build, runtime, infrastructure, or application configuration. |
| `APPROVED_MANIFEST` | Explicitly approved project configuration. |
| `DOCUMENTATION` | Project specifications and technical documentation. |
| `TEST_REPORT` | Test execution results and reports. |
| `OBSERVATION` | Direct observation of UI behavior, logs, or system behavior. |
| `HUMAN_INPUT` | Explicit clarification or decision from the responsible human. |
| `EXTERNAL_REFERENCE` | External technical or business information. |
| `AGENT_REASONING` | Reasoning derived from other evidence. |

`AGENT_REASONING` must never be treated as an independent source of factual confirmation.

Human input must also be interpreted according to its purpose:

- A human statement about intended behavior can establish an explicit requirement.
- A human approval can authorize an action.
- Neither automatically proves that the implementation currently behaves as intended.

## 6. Confidence Evaluation Procedure

Every agent evaluating a relevant finding must follow this sequence.

### Step 1 — Define the Claim

Describe exactly what is being asserted.

Avoid broad claims when the evidence supports only a narrow conclusion.

Bad:

"The application follows Clean Architecture."

Better:

"The billing module separates domain logic from persistence adapters in the inspected implementation."

### Step 2 — Identify Evidence

Collect the evidence that directly supports or challenges the claim.

Record:

- Source type.
- Source reference.
- Observation.
- Scope.
- Timestamp or execution reference, when available.

### Step 3 — Evaluate Evidence Quality

Assess:

- Directness.
- Relevance.
- Freshness.
- Completeness.
- Independence.

### Step 4 — Search for Contradictions

Check whether other evidence contradicts the claim.

Consider:

- Approved project manifests.
- Current implementation.
- Active configuration.
- Specifications.
- Existing tests.
- Relevant human decisions.

### Step 5 — Assign Confidence

Apply the following decision rules:

- Sufficient direct evidence, within scope, without unresolved material contradiction: `CONFIRMED`.
- Relevant supporting evidence exists, but verification is incomplete: `INFERRED`.
- Evidence is insufficient to support a conclusion: `UNKNOWN`.
- Materially contradictory evidence remains unresolved: `CONFLICT`.

### Step 6 — Document Limitations

Every finding must explain what is not known or verified.

### Step 7 — Reevaluate When Necessary

Reevaluate confidence when:

- New evidence becomes available.
- Relevant files change.
- The branch or commit changes.
- A new execution result contradicts previous evidence.
- A human clarifies an ambiguous requirement.
- The scope of the finding changes.

## 7. Confidence and Framework Workflow

### 7.1 Project Discovery

During discovery:

- Technologies may be `CONFIRMED` through effective configuration.
- Architectural patterns may remain `INFERRED` when only partially inspected.
- Missing business rules must remain `UNKNOWN`.
- Contradictory documentation and implementation must be recorded as `CONFLICT` when unresolved.

### 7.2 Root Cause Analysis

A suspected root cause must remain `INFERRED` until sufficient investigation verifies the causal relationship.

A confirmed root cause should have evidence connecting:

1. The triggering condition.
2. The relevant execution path.
3. The observed failure.
4. The identified faulty behavior.

A test failure alone does not necessarily confirm root cause.

### 7.3 Test Engineering

Test execution results must be classified separately from conclusions about correctness.

Examples:

- A test command completed with exit code zero: `EXECUTED` evidence.
- A test assertion demonstrates the reported bug before correction: evidence supporting the reproduction.
- A test passes after correction: evidence supporting the tested behavior.
- All requirements are correct: cannot be concluded from a single passing test.

### 7.4 Independent QA

QA agents must independently assess the evidence.

They must not automatically inherit the Developer's confidence classification.

If QA cannot reproduce or verify a finding, it must report the limitation rather than treating the Developer's conclusion as confirmed.

### 7.5 Quality Auditing

Quality auditors must distinguish:

- Configuration existence.
- Tool execution.
- Actual results.
- Policy compliance.

For example:

A configured coverage threshold does not confirm that the current code meets that threshold.

Only current and verifiable execution results can establish that the corresponding quality condition passed.

## 8. Confidence and Evidence Status Are Different

Confidence classification and evidence status must remain separate.

Use the evidence classifications defined in `evidence-policy.md`:

- `OBSERVED`
- `EXECUTED`
- `REPORTED`
- `INFERRED`
- `UNKNOWN`
- `CONFLICT`

Confidence describes how strongly a finding is supported.

Evidence status describes the nature of the underlying information.

Example:

```yaml
finding:
  id: "FIND-001"
  claim: "The billing module uses PostgreSQL."

  confidence: "CONFIRMED"

  evidence:
    - type: "CONFIGURATION"
      status: "OBSERVED"
      reference: "billing/application.yml"
      observation: "The active billing datasource specifies PostgreSQL."

  scope:
    module: "billing"
    environment: "development"

  limitations:
    - "Production database configuration was not inspected."
```

The finding is confirmed only within the stated development environment.

It does not establish production configuration.

## 9. Confidence Changes and Invalidation

A finding must be reevaluated when its supporting evidence becomes stale or invalid.

Examples:

| Change | Required Action |
|---|---|
| Source file modified | Reevaluate findings based on that file. |
| Build configuration changed | Reevaluate technology and build findings. |
| Branch changed | Verify whether previous evidence still applies. |
| New test execution | Reevaluate relevant test findings. |
| Manifest approved or updated | Reevaluate findings affected by project rules. |
| New contradictory documentation | Reevaluate affected findings. |
| Environment changed | Reevaluate environment-dependent findings. |

Agents must not reuse old evidence as if it represented the current project state.

When the current state cannot be verified, confidence must be reduced or the finding marked as requiring review.

## 10. Prohibited Confidence Practices

Agents MUST NOT:

- Assign `CONFIRMED` based solely on intuition.
- Assign `CONFIRMED` because multiple agents agree without independent evidence.
- Treat documentation as automatically accurate.
- Treat an installed dependency as proof of runtime usage.
- Treat a passing test as proof of complete functional correctness.
- Treat a successful build as proof of architectural compliance.
- Ignore contradictory evidence.
- Hide missing information.
- Invent confidence percentages.
- Increase confidence merely to satisfy workflow completion.
- Preserve a previous confidence classification after relevant evidence becomes invalid.
- Present an inferred root cause as confirmed.
- Convert human approval into technical proof.

## 11. Finding Output Contract

Every significant finding must follow this structure.

```yaml
finding:
  id: "FIND-001"
  category: "ARCHITECTURE"

  claim: "The billing module uses a layered architecture."

  confidence: "INFERRED"

  reasoning:
    - "The module contains separate controller, service, and repository packages."
    - "Some domain responsibilities remain inside service classes."

  evidence:
    - source_type: "SOURCE_CODE"
      source_reference: "src/main/java/com/example/billing"
      evidence_status: "OBSERVED"
      observation: "The module uses separate controller, service, and repository packages."

  scope:
    repository: "example-project"
    module: "billing"
    commit: "abc123"

  limitations:
    - "Dependency direction has not been fully verified."
    - "Domain boundaries require additional investigation."

  required_verification:
    - "Inspect module dependencies."
    - "Inspect domain and persistence coupling."

  impact: "MEDIUM"
```

This structure is illustrative. The final schema must be aligned with the framework's manifest and evidence contracts.

## 12. Human Review Requirements

Human clarification or review is required when:

- Business requirements are ambiguous.
- Multiple architectural interpretations materially affect implementation.
- Conflicting project specifications cannot be resolved.
- A proposed rule changes an approved project convention.
- Security or regulatory requirements are unclear.
- An unknown value is essential to safe implementation.
- An unresolved conflict affects task scope or acceptance criteria.

Agents must not invent decisions to bypass these requirements.

## 13. Final Decision Matrix

| Situation | Classification |
|---|---|
| Direct, sufficient, current evidence supports the claim | `CONFIRMED` |
| Relevant evidence supports a plausible but unverified conclusion | `INFERRED` |
| Insufficient evidence exists | `UNKNOWN` |
| Material contradictory evidence remains unresolved | `CONFLICT` |

These classifications are mutually exclusive for an individual finding.

Different findings about the same project may legitimately have different confidence classifications.

## 14. Final Rule

**The framework must be transparent about what it knows, what it believes, what it cannot establish, and what remains contradictory.**

Confidence must reflect evidence, never convenience.

An explicitly uncertain finding is better than a falsely confirmed conclusion.