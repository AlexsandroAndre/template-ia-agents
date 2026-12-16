# Discovery Checklist

**Version:** 1.0  
**Status:** Active Framework Specification  
**Applies to:** All projects integrated with the Development Agent Framework  
**Related Protocol:** `.ai/discovery/discovery-protocol.md`

---

## 1. Purpose

This checklist provides an operational verification mechanism for the project discovery process.

It ensures that agents systematically inspect the project, collect evidence, identify uncertainties, and prepare project configuration proposals without skipping essential areas.

The checklist must be used together with the Discovery Protocol.

It does not replace the protocol or authorize changes to the project.

## 2. Checklist Usage Rules

### 2.1 Completion Status

Every applicable checklist item must receive one of the following statuses:

| Status | Meaning |
|---|---|
| `PENDING` | Not yet investigated. |
| `COMPLETED` | Investigated and supported by evidence. |
| `NOT_APPLICABLE` | Not relevant to this project, with justification. |
| `BLOCKED` | Cannot be investigated due to an external limitation. |
| `NEEDS_REVIEW` | Requires human clarification or decision. |

An item must never be marked `COMPLETED` merely because an agent assumes that the expected condition exists.

### 2.2 Evidence Requirements

For each completed item, record:

- Finding or checklist item identifier.
- Observed information.
- Evidence source.
- File path, command, or other reference.
- Confidence classification.
- Relevant observations.

Use the confidence classifications:

- `CONFIRMED`
- `INFERRED`
- `UNKNOWN`
- `CONFLICT`

### 2.3 Mandatory Rules

1. Do not skip applicable sections.
2. Do not invent missing information.
3. Do not treat dependency declarations as proof of actual usage.
4. Do not infer architecture solely from technology choices.
5. Do not modify project files during discovery.
6. Preserve existing developer changes.
7. Report blocked activities explicitly.
8. Require human approval before activating project manifests.

---

## 3. Discovery Checklist

### Section A — Repository Reconnaissance

**Objective:** Understand the repository structure and current state.

- [ ] A01 — Identify the repository root.
- [ ] A02 — Identify the main application directories.
- [ ] A03 — Identify application modules and subprojects.
- [ ] A04 — Locate build and dependency management files.
- [ ] A05 — Locate application configuration files.
- [ ] A06 — Locate existing project documentation.
- [ ] A07 — Locate existing AI instructions and agent configuration files.
- [ ] A08 — Locate test directories and test resources.
- [ ] A09 — Locate CI/CD configuration.
- [ ] A10 — Locate infrastructure and deployment definitions.
- [ ] A11 — Locate database schemas and migration files.
- [ ] A12 — Identify relevant integration and API documentation.
- [ ] A13 — Inspect Git branch and current commit.
- [ ] A14 — Inspect Git working tree status.
- [ ] A15 — Identify existing modified and untracked files.

**Required output:**

- Repository structure summary.
- Module inventory.
- Git baseline information.
- Existing changes that must be preserved.
- Relevant documentation inventory.

**Validation:**

- [ ] Repository structure is documented.
- [ ] Existing developer changes are identified.
- [ ] No files were modified during reconnaissance.

### Section B — Technology Identification

**Objective:** Identify the actual technologies used by the project.

- [ ] B01 — Identify programming languages.
- [ ] B02 — Identify language versions.
- [ ] B03 — Identify application frameworks.
- [ ] B04 — Identify framework versions.
- [ ] B05 — Identify build tools.
- [ ] B06 — Identify dependency management mechanisms.
- [ ] B07 — Identify databases.
- [ ] B08 — Identify messaging and event-processing technologies.
- [ ] B09 — Identify cloud providers and infrastructure services.
- [ ] B10 — Identify external APIs and integrations.
- [ ] B11 — Identify frontend technologies, when applicable.
- [ ] B12 — Identify containerization technologies.
- [ ] B13 — Identify deployment technologies.
- [ ] B14 — Identify observability and logging technologies.
- [ ] B15 — Identify relevant third-party libraries.

**For every identified technology, record:**

- Name.
- Version, when verifiable.
- Where it is used.
- Evidence source.
- Confidence classification.

**Validation:**

- [ ] Technology inventory is documented.
- [ ] Versions are supported by evidence.
- [ ] Declared but unused dependencies are distinguished from active usage.
- [ ] Unknown versions are explicitly identified.

### Section C — Architecture Discovery

**Objective:** Understand the actual architecture and structural organization.

- [ ] C01 — Identify the architectural style, if determinable.
- [ ] C02 — Identify application boundaries.
- [ ] C03 — Identify module boundaries.
- [ ] C04 — Identify domain organization.
- [ ] C05 — Identify application and business logic responsibilities.
- [ ] C06 — Identify infrastructure responsibilities.
- [ ] C07 — Identify dependency direction between modules.
- [ ] C08 — Identify external integration boundaries.
- [ ] C09 — Identify communication mechanisms between components.
- [ ] C10 — Identify data access organization.
- [ ] C11 — Identify transaction boundaries.
- [ ] C12 — Identify domain events or messaging patterns.
- [ ] C13 — Identify shared components and libraries.
- [ ] C14 — Identify architectural exceptions and legacy areas.
- [ ] C15 — Identify potential architectural inconsistencies.

**Architecture patterns to investigate when relevant:**

- Monolithic architecture.
- Modular monolith.
- Microservices.
- Layered architecture.
- Hexagonal architecture.
- Clean Architecture.
- Domain-Driven Design.
- Event-driven architecture.
- CQRS.
- Other project-specific patterns.

**Validation:**

- [ ] Architectural classification is supported by evidence.
- [ ] Inferred characteristics are distinguished from confirmed characteristics.
- [ ] Dependency direction is documented where relevant.
- [ ] Architectural inconsistencies are recorded.
- [ ] No architecture has been imposed based solely on technology.

### Section D — Coding Standards Discovery

**Objective:** Identify the coding conventions already used by the project.

- [ ] D01 — Identify naming conventions.
- [ ] D02 — Identify package and directory organization.
- [ ] D03 — Identify class organization and responsibilities.
- [ ] D04 — Identify method organization and responsibilities.
- [ ] D05 — Identify dependency injection conventions.
- [ ] D06 — Identify error handling conventions.
- [ ] D07 — Identify exception handling conventions.
- [ ] D08 — Identify logging conventions.
- [ ] D09 — Identify DTO and entity conventions.
- [ ] D10 — Identify API naming and versioning conventions.
- [ ] D11 — Identify validation conventions.
- [ ] D12 — Identify configuration management conventions.
- [ ] D13 — Identify documentation practices.
- [ ] D14 — Identify code formatting rules.
- [ ] D15 — Identify existing code quality conventions.

**Classification requirements:**

For each convention, determine whether it is:

- Consistently followed.
- Partially followed.
- Legacy.
- Inconsistent.
- Unknown.

**Validation:**

- [ ] Existing conventions are documented.
- [ ] Inconsistencies are recorded.
- [ ] Existing project practices are not confused with recommended improvements.
- [ ] Proposed rules are traceable to evidence or explicit human decisions.

### Section E — Testing Discovery

**Objective:** Understand the project's testing strategy and infrastructure.

- [ ] E01 — Identify unit testing frameworks.
- [ ] E02 — Identify integration testing frameworks.
- [ ] E03 — Identify end-to-end testing tools.
- [ ] E04 — Identify test directory organization.
- [ ] E05 — Identify test naming conventions.
- [ ] E06 — Identify mocking and test isolation strategies.
- [ ] E07 — Identify test data management.
- [ ] E08 — Identify database testing strategies.
- [ ] E09 — Identify external service testing strategies.
- [ ] E10 — Identify test execution commands.
- [ ] E11 — Identify coverage tools.
- [ ] E12 — Identify existing coverage thresholds.
- [ ] E13 — Identify CI test execution.
- [ ] E14 — Identify flaky or non-deterministic tests, when evidence is available.
- [ ] E15 — Identify tests requiring external infrastructure.

**Validation:**

- [ ] Testing frameworks are documented.
- [ ] Test execution commands are documented.
- [ ] Coverage configuration is identified.
- [ ] Existing thresholds are recorded without modification.
- [ ] Known testing limitations are documented.

### Section F — Quality and Security Discovery

**Objective:** Identify existing quality controls and security practices.

- [ ] F01 — Identify static code analysis tools.
- [ ] F02 — Identify SonarQube or SonarCloud configuration, when present.
- [ ] F03 — Identify code coverage quality gates.
- [ ] F04 — Identify duplication detection.
- [ ] F05 — Identify build validation requirements.
- [ ] F06 — Identify dependency vulnerability scanning.
- [ ] F07 — Identify secret detection mechanisms.
- [ ] F08 — Identify SAST tools.
- [ ] F09 — Identify DAST tools, when applicable.
- [ ] F10 — Identify authentication and authorization mechanisms.
- [ ] F11 — Identify sensitive data handling practices.
- [ ] F12 — Identify security-related CI/CD checks.
- [ ] F13 — Identify existing security policies.
- [ ] F14 — Identify quality gate thresholds.
- [ ] F15 — Identify documented security limitations.

**Validation:**

- [ ] Quality tools are documented.
- [ ] Actual thresholds are recorded.
- [ ] Configured and enforced controls are distinguished.
- [ ] Security gaps are recorded as findings, not silently corrected.
- [ ] No security control has been assumed without evidence.

### Section G — Business Context Discovery

**Objective:** Understand the project's business purpose and domain.

- [ ] G01 — Identify the project's main purpose.
- [ ] G02 — Identify its primary business capabilities.
- [ ] G03 — Identify important business workflows.
- [ ] G04 — Identify domain terminology.
- [ ] G05 — Identify important business entities.
- [ ] G06 — Identify critical business rules.
- [ ] G07 — Identify financial rules, when applicable.
- [ ] G08 — Identify external business integrations.
- [ ] G09 — Identify regulatory constraints, when documented.
- [ ] G10 — Identify relevant non-functional requirements.
- [ ] G11 — Identify critical business operations.
- [ ] G12 — Identify documented business limitations.
- [ ] G13 — Identify missing or ambiguous business requirements.

**Validation:**

- [ ] Business context is supported by available documentation or evidence.
- [ ] Inferred business rules are explicitly classified.
- [ ] Missing information is recorded.
- [ ] No business requirement has been invented.

### Section H — Evidence Consolidation

**Objective:** Ensure that findings are traceable and trustworthy.

- [ ] H01 — Assign an identifier to each relevant finding.
- [ ] H02 — Assign a discovery category.
- [ ] H03 — Record the finding description.
- [ ] H04 — Record its evidence source.
- [ ] H05 — Record its evidence reference.
- [ ] H06 — Assign a confidence classification.
- [ ] H07 — Identify conflicting evidence.
- [ ] H08 — Identify missing evidence.
- [ ] H09 — Identify outdated or potentially stale evidence.
- [ ] H10 — Record relevant limitations.
- [ ] H11 — Check that findings do not contradict one another without explanation.
- [ ] H12 — Ensure all important conclusions are traceable.

**Validation:**

- [ ] Confirmed findings have supporting evidence.
- [ ] Inferences are explicitly identified.
- [ ] Unknown information remains unknown.
- [ ] Conflicts are documented.
- [ ] No evidence has been fabricated.

### Section I — Manifest Proposal Preparation

**Objective:** Translate discovery findings into project-specific configuration proposals.

- [ ] I01 — Prepare `project-manifest.yaml`.
- [ ] I02 — Prepare `architecture-manifest.yaml`.
- [ ] I03 — Prepare `coding-standards.yaml`.
- [ ] I04 — Prepare `testing-manifest.yaml`.
- [ ] I05 — Prepare `quality-manifest.yaml`.
- [ ] I06 — Prepare `security-manifest.yaml`.
- [ ] I07 — Prepare `business-context.md`.
- [ ] I08 — Link proposed rules to their supporting findings.
- [ ] I09 — Preserve unknown values as pending or unknown.
- [ ] I10 — Identify assumptions requiring human decisions.
- [ ] I11 — Identify conflicts requiring resolution.
- [ ] I12 — Check consistency between proposed manifests.
- [ ] I13 — Validate proposals against their JSON schemas, when available.

**Validation:**

- [ ] All applicable proposals are prepared.
- [ ] Missing information is explicitly documented.
- [ ] Proposed rules have traceable justification.
- [ ] No proposal is treated as active before approval.
- [ ] Manifest consistency has been checked.

### Section J — Human Review and Approval

**Objective:** Obtain explicit approval for the proposed project baseline.

- [ ] J01 — Prepare the discovery summary.
- [ ] J02 — Present confirmed findings.
- [ ] J03 — Present inferred findings.
- [ ] J04 — Present unknown information.
- [ ] J05 — Present conflicting findings.
- [ ] J06 — Present architectural proposals.
- [ ] J07 — Present coding standards proposals.
- [ ] J08 — Present testing proposals.
- [ ] J09 — Present quality proposals.
- [ ] J10 — Present security proposals.
- [ ] J11 — Present business context and open questions.
- [ ] J12 — Identify decisions requiring human input.
- [ ] J13 — Obtain explicit approval or rejection for proposals.
- [ ] J14 — Record approval decisions.
- [ ] J15 — Record rejected or deferred proposals.

**Validation:**

- [ ] The responsible human reviewed the proposals.
- [ ] Approval decisions are explicit.
- [ ] Rejected proposals are not activated.
- [ ] Pending decisions remain visible.
- [ ] No agent has approved its own proposals.

### Section K — Baseline Activation

**Objective:** Establish the approved project configuration.

- [ ] K01 — Validate approved manifests against their schemas.
- [ ] K02 — Verify cross-manifest consistency.
- [ ] K03 — Verify required fields.
- [ ] K04 — Verify approval status.
- [ ] K05 — Record the approved baseline version.
- [ ] K06 — Record the approval reference.
- [ ] K07 — Establish the baseline as the project's active configuration.
- [ ] K08 — Ensure agents can access the approved configuration.
- [ ] K09 — Preserve the previous baseline when updating an existing project.
- [ ] K10 — Record outstanding limitations and deferred decisions.

**Validation:**

- [ ] All activated manifests have approval.
- [ ] Schema validation passed.
- [ ] Cross-manifest consistency passed.
- [ ] Baseline version is recorded.
- [ ] Unapproved configurations remain inactive.

---

## 4. Discovery Summary Template

The orchestrator must maintain a summary of checklist execution.

Example:

```yaml
discovery_checklist:
  project_id: "example-project"
  discovery_mode: "INITIAL"
  started_at: null
  completed_at: null

  sections:
    repository_reconnaissance:
      status: "COMPLETED"
      completed_items: 15
      pending_items: 0
      blocked_items: 0
      not_applicable_items: 0

    technology_identification:
      status: "COMPLETED"

    architecture_discovery:
      status: "COMPLETED"

    coding_standards:
      status: "COMPLETED"

    testing_discovery:
      status: "COMPLETED"

    quality_security:
      status: "COMPLETED"

    business_context:
      status: "NEEDS_REVIEW"

    evidence_consolidation:
      status: "COMPLETED"

    manifest_proposals:
      status: "PENDING"

    human_review:
      status: "PENDING"

    baseline_activation:
      status: "PENDING"

  findings:
    confirmed: 0
    inferred: 0
    unknown: 0
    conflicts: 0

  approval:
    required: true
    status: "PENDING"

  final_status: "IN_PROGRESS"
```

The example is illustrative. Actual values must reflect the executed checklist.

## 5. Section Completion Rules

A section can be marked `COMPLETED` only when:

1. All applicable items have been investigated.
2. Required evidence has been collected.
3. Findings have been recorded.
4. Unknowns and conflicts have been identified.
5. No applicable item remains silently unresolved.

A section can be marked `BLOCKED` when an external limitation prevents its completion.

A section can be marked `NEEDS_REVIEW` when a human decision is required.

`NOT_APPLICABLE` must always include a justification.

## 6. Overall Discovery Completion Rules

The discovery process can be considered operationally complete when:

- Sections A through H have been completed or have explicitly documented exceptions.
- Section I has produced proposals or documented why a proposal cannot be prepared.
- The discovery report is available.
- All findings have traceable evidence.
- All unresolved items are visible.

However, the project baseline must remain `PENDING_APPROVAL` until Section J has been completed.

Baseline activation requires Section K to be completed.

Discovery completion and baseline approval are separate states.

## 7. Prohibited Checklist Shortcuts

Agents MUST NOT:

- Mark an entire section complete without checking its applicable items.
- Convert unknown findings into assumptions.
- Skip evidence collection.
- Treat documentation as automatically accurate.
- Treat existing code as automatically compliant.
- Assume all modules use identical conventions.
- Infer quality thresholds from industry recommendations.
- Activate manifests because discovery was completed.
- Change application code to make discovery easier.
- Modify approved manifests during a task execution.
- Report successful validation without execution evidence.

## 8. Relationship with Other Documents

This checklist must be used with:

- `.ai/discovery/discovery-protocol.md`
- `.ai/discovery/confidence-rules.md`
- `.ai/core/constitution.md`
- `.ai/core/foundation.md`
- `.ai/core/orchestration-protocol.md`
- `.ai/core/execution-protocol.md`
- `.ai/core/approval-policy.md`
- `.ai/core/evidence-policy.md`
- `.ai/manifest/manifest-contract.md`

The Discovery Protocol defines the process.

The Discovery Checklist verifies its execution.

The Confidence Rules define how findings are classified.

The Manifest Contract defines the structure and validity of project configuration.

---

## 9. Final Rule

**A checklist item is complete only when its investigation is supported by evidence.**

The framework must prefer an explicitly incomplete discovery over a falsely completed one.

Completeness, traceability, and human approval are mandatory conditions for establishing a reliable project baseline.