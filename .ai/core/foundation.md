# Framework Foundation

**Document ID:** FRAMEWORK-FOUNDATION  
**Version:** 1.0  
**Status:** Foundation  
**Scope:** Framework architecture, components, responsibilities, and operational model  
**Platform Strategy:** Platform-independent core with platform-specific adapters  
**Initial Platform:** Abacus AI Desktop  
**Project Configuration Model:** Hybrid Discovery and Human Approval

---

## 1. Purpose

This document defines the architectural foundation of the AI Development Agent Framework.

It establishes:

- Framework architecture.
- Architectural layers.
- Core components.
- Agent organization.
- Agent interaction model.
- Project configuration model.
- Manifest architecture.
- Platform adapter architecture.
- Workflow lifecycle.
- Execution boundaries.
- Quality assurance architecture.
- Evidence and approval integration.
- Extensibility principles.

The framework is designed to provide a reusable, structured, and controlled environment for AI-assisted software development.

It must support different projects, programming languages, frameworks, architectural styles, and AI platforms without requiring the framework itself to be rewritten for each project.

---

## 2. Architectural Vision

The framework is a configuration-driven collection of specialized AI agents, policies, manifests, protocols, and supporting tools.

It is not a standalone software application.

Its behavior is defined through structured instructions and configuration files that are interpreted and executed by a compatible AI platform.

The framework separates stable development intelligence from variable project-specific knowledge.

### 2.1 Main Architectural Goals

1. Reusability across different software projects.
2. Separation between framework policies and project-specific rules.
3. Specialized agents with clearly defined responsibilities.
4. Controlled agent collaboration.
5. Evidence-based development decisions.
6. Independent quality verification.
7. Human-controlled authorization.
8. Platform-independent architectural design.
9. Extensible project configuration.
10. Auditable development workflows.

### 2.2 Architectural Model

The framework follows a layered logical architecture:

1. **Governance Layer** — constitutional rules, policies, and authorization.
2. **Orchestration Layer** — workflow coordination and agent delegation.
3. **Agent Layer** — specialized technical responsibilities.
4. **Project Knowledge Layer** — manifests, specifications, and business context.
5. **Execution Layer** — tools, repository operations, tests, and external integrations.
6. **Evidence and Quality Layer** — verification, auditing, and reporting.
7. **Platform Adapter Layer** — translation of framework behavior into platform-specific capabilities.

These layers represent logical responsibilities. They do not require separate applications or independent runtime processes.

---

## 3. Architectural Overview

```text
                    HUMAN AUTHORITY
                           |
                           v
                FRAMEWORK GOVERNANCE
             Constitution / Core Policies
                           |
                           v
                    ORCHESTRATOR
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
          ANALYSIS     INVESTIGATION   VALIDATION
          ANALYST       DEBUGGER       QA AGENTS
             |             |             |
             +-------------+-------------+
                           |
                           v
                    IMPLEMENTATION
                     TEST ENGINEER
                       DEVELOPER
                           |
                           v
                   QUALITY ASSURANCE
                  QA REQUIREMENTS
                  QA ADVERSARIAL
                  QUALITY AUDITOR
                           |
                           v
                   EVIDENCE & GATES
                           |
                           v
                  HUMAN APPROVAL
                           |
                           v
                  DELIVERY / COMMIT
                           |
                           v
                         PUSH
                           |
                           v
                    PROJECT REPOSITORY


       PROJECT KNOWLEDGE       EXECUTION ADAPTER
       -----------------       -----------------
       Project Manifests       Abacus AI Desktop
       Business Context        Tools and Commands
       Specifications          Repository Access
       Architecture Rules      Browser / UI Testing
```

The diagram describes logical relationships. Actual execution capabilities depend on the selected platform and its available integrations.

---

## 4. Architectural Components

### 4.1 Governance Component

Responsible for defining and enforcing global framework behavior.

Includes:

- `constitution.md`
- `orchestration-protocol.md`
- `execution-protocol.md`
- `approval-policy.md`
- `evidence-policy.md`

Responsibilities:

- Establish authority hierarchy.
- Define non-negotiable rules.
- Define operational permissions.
- Establish approval requirements.
- Define evidence requirements.
- Protect repository and project integrity.
- Govern all agents and workflows.

The Governance Component is authoritative over all framework execution decisions.

### 4.2 Orchestration Component

Responsible for coordinating development workflows.

Primary component:

- Orchestrator agent.

Responsibilities:

- Receive development tasks.
- Interpret workflow requirements.
- Select and delegate agents.
- Maintain workflow state.
- Validate agent handoffs.
- Enforce correction limits.
- Coordinate parallel activities.
- Request human decisions.
- Consolidate evidence.
- Generate final reports.

The Orchestrator coordinates work but does not replace specialized agents.

### 4.3 Agent Component

Contains specialized agents responsible for individual development activities.

Each agent must have:

- Unique identity.
- Defined responsibility.
- Explicit inputs.
- Mandatory context.
- Execution workflow.
- Allowed actions.
- Restrictions.
- Output contract.
- Handoff conditions.
- Definition of Done.

Agents must operate within their declared responsibilities and the authority hierarchy.

### 4.4 Project Knowledge Component

Contains information that varies between projects.

It includes:

- Project manifest.
- Architecture manifest.
- Coding standards.
- Testing manifest.
- Quality manifest.
- Security manifest.
- Business context.
- Project specifications.

The Project Knowledge Component must be loaded before agents perform project-specific decisions.

Approved manifests are authoritative for project-specific technical rules.

### 4.5 Execution Component

Responsible for carrying out authorized operations.

Examples:

- Reading and inspecting files.
- Searching source code.
- Executing build commands.
- Running tests.
- Performing static analysis.
- Executing browser automation.
- Inspecting logs.
- Managing Git branches and worktrees.
- Generating reports.

Execution is performed through capabilities available in the platform adapter and authorized tools.

The framework must never claim an operation was executed when the platform did not actually perform it.

### 4.6 Evidence and Quality Component

Responsible for validating the correctness and reliability of development results.

Includes:

- QA Requirements.
- QA Adversarial.
- Quality Auditor.
- Evidence Policy.
- Project Quality Manifest.

Responsibilities:

- Verify acceptance criteria.
- Identify edge cases.
- Detect regressions.
- Evaluate tests.
- Validate quality thresholds.
- Inspect implementation compliance.
- Consolidate evidence.
- Determine whether the Quality Gate is satisfied.

### 4.7 Platform Adapter Component

Responsible for translating framework concepts into platform-specific execution mechanisms.

The core framework must not depend on a specific AI platform.

Initial adapter:

- Abacus AI Desktop.

Future adapter:

- GitHub Copilot in VS Code.

An adapter may provide:

- Agent loading instructions.
- Tool mapping.
- File access conventions.
- Repository access.
- Browser automation integration.
- Command execution integration.
- Context management.
- Artifact handling.
- Workflow persistence support.

Adapters must document capabilities that are unavailable or only partially supported.

---

## 5. Architectural Separation

The framework must preserve clear separation between its stable and variable components.

### 5.1 Stable Framework

The stable framework includes:

- Constitution.
- Core policies.
- Agent definitions.
- Workflow protocols.
- Evidence rules.
- Approval rules.
- Platform-independent contracts.

These files define reusable framework behavior.

### 5.2 Variable Project Configuration

Project-specific files include:

- Project metadata.
- Architecture rules.
- Coding standards.
- Testing strategy.
- Quality thresholds.
- Security requirements.
- Business context.

These files must be generated, reviewed, and approved for each project.

### 5.3 Platform-Specific Configuration

Platform-specific configuration belongs in adapters.

It may define:

- How agents are loaded.
- How tools are invoked.
- How repository access is configured.
- How commands are executed.
- How artifacts are stored.
- How human approvals are collected.

Platform-specific limitations must not weaken framework policies.

---

## 6. Agent Architecture

The framework uses specialized agents instead of assigning all responsibilities to one general-purpose agent.

### 6.1 Agent Catalog

| Agent | Primary Responsibility | Production Code Modification |
|---|---|---|
| Orchestrator | Workflow coordination | No |
| Analyst | Requirement and technical analysis | No |
| Debugger | Defect reproduction and root cause investigation | No |
| Test Engineer | Test design and test implementation | Tests only |
| Developer | Feature implementation and corrections | Yes |
| QA Requirements | Acceptance criteria validation | No |
| QA Adversarial | Edge cases and adversarial validation | No |
| Quality Auditor | Final technical and quality audit | No |

The Developer is the primary agent authorized to modify production code within an approved task scope.

Other responsibilities must remain separated unless an explicitly approved framework extension changes the agent model.

### 6.2 Agent Independence

Agents must not treat another agent's report as unquestionable truth.

Each agent must validate the evidence required for its responsibility.

In particular:

- Debugger validates defect reproduction.
- Test Engineer validates test behavior.
- Developer validates implementation execution.
- QA Requirements independently validates requirements.
- QA Adversarial independently evaluates potential weaknesses.
- Quality Auditor independently evaluates technical quality.

### 6.3 Agent Communication

Agents communicate through structured handoff records.

A handoff should contain:

- Task ID.
- Card ID.
- Source agent.
- Destination agent.
- Current status.
- Summary.
- Evidence references.
- Findings.
- Unresolved items.
- Recommended next action.
- Correction cycle, when applicable.

Agents must not depend on undocumented conversational assumptions when transferring responsibility.

### 6.4 Agent Context Loading

Before executing a task, agents must load the relevant context.

Minimum context:

1. Constitution.
2. Relevant core policies.
3. Orchestration and execution protocols.
4. Their own agent definition.
5. Project instructions.
6. Approved project manifests.
7. Relevant specifications.
8. Task or card description.
9. Existing evidence and handoffs.

Agents must not assume that context from a previous task remains valid for the current task.

---

## 7. Project Configuration Architecture

The framework uses a **Hybrid Discovery and Human Approval Model**.

This combines automated technical discovery with explicit human decisions.

### 7.1 Discovery Phase

The framework inspects the project to identify:

- Programming languages.
- Frameworks.
- Build systems.
- Modules.
- Architectural style.
- Coding conventions.
- Testing practices.
- Quality tooling.
- Security practices.
- Business context.

Discovery findings must be classified as:

- `CONFIRMED`
- `INFERRED`
- `UNKNOWN`
- `CONFLICT`

### 7.2 Proposal Phase

The framework generates proposed project manifests.

Proposals must distinguish:

- Existing confirmed practices.
- Inferred practices.
- Proposed improvements.
- Unknown information.
- Conflicting information.
- Human decisions required.

### 7.3 Approval Phase

The human reviews the proposals and may:

- Approve.
- Approve with changes.
- Reject.
- Request additional evidence.
- Defer approval.

Only approved manifests become authoritative.

### 7.4 Active Project Configuration

After approval:

- Manifest versions are registered.
- Their status becomes `APPROVED`.
- Agents use them as the source of truth.
- Changes require a new approval cycle.
- Agents cannot modify approved manifests during a task.

---

## 8. Manifest Architecture

Manifests define project-specific behavior in structured configuration files.

Markdown is used for explanatory documentation and business context.

YAML is used for structured configuration.

JSON Schema is used to validate manifest structure and data types.

### 8.1 Manifest Catalog

| Manifest | Responsibility |
|---|---|
| `project-manifest.yaml` | Project identity, technology, modules, and runtime. |
| `architecture-manifest.yaml` | Architectural style, boundaries, dependencies, and patterns. |
| `coding-standards.yaml` | Naming, implementation, code conventions, and approved dependencies. |
| `testing-manifest.yaml` | Testing strategy, test levels, tools, execution, test data, coverage collection, and test evidence. |
| `quality-manifest.yaml` | Build requirements, quality thresholds, static analysis, and Quality Gate. |
| `security-manifest.yaml` | Security requirements, secrets, access controls, and vulnerability policies. |
| `business-context.md` | Domain context, business rules, and relevant product information. |

### 8.2 Manifest Lifecycle

Every manifest follows the lifecycle:

```text
DRAFT
  |
  v
PROPOSED
  |
  v
PENDING_APPROVAL
  |------------------|
  v                  v
APPROVED          REJECTED
  |                  |
  v                  v
DEPRECATED        DRAFT
```

`INVALID` is a validation state assigned to a manifest that fails structural, conditional, semantic, or cross-manifest validation. A manifest in `INVALID` must not be used.

Rejected and deferred proposals must remain inactive.

The Manifest Contract defines the lifecycle states, allowed transitions, and the consistency rules between manifest status and approval status.

### 8.3 Manifest Versioning

Every approved manifest must have:

- Schema version.
- Project ID.
- Manifest type.
- Manifest version.
- Supersedes reference.
- Approval metadata.
- Provenance metadata.
- Status.

Manifest changes must be traceable.

### 8.4 Manifest Validation

Before approval, manifests must be validated against their corresponding JSON Schemas.

Schema validation confirms structural validity, not the correctness of the proposed rules.

Human review remains mandatory.

---

## 9. Workflow Architecture

The framework executes development tasks through a controlled lifecycle.

### 9.1 Main Workflow

```text
TASK RECEIVED
      |
      v
CONTEXT LOADING
      |
      v
ANALYSIS
      |
      v
DEBUGGING (WHEN REQUIRED)
      |
      v
TEST DESIGN
      |
      v
RED VALIDATION
      |
      v
IMPLEMENTATION
      |
      v
GREEN VALIDATION
      |
      v
INDEPENDENT QA
      |
      v
QUALITY AUDIT
      |
      v
FINAL EVIDENCE CONSOLIDATION
      |
      v
HUMAN DELIVERY APPROVAL
      |
      v
COMMIT APPROVAL
      |
      v
COMMIT
      |
      v
PUSH APPROVAL
      |
      v
PUSH
      |
      v
COMPLETED
```

The exact workflow depends on task type.

For example:

- A new feature may require analysis, test design, implementation, QA, and audit.
- A defect correction generally requires reproduction and root cause investigation.
- A documentation-only task may not require UI testing or production code tests.
- An infrastructure task may require additional approval and security validation.

The Orchestrator must select the appropriate workflow without skipping mandatory controls.

### 9.2 Workflow State Management

The workflow must maintain explicit states.

The Orchestrator Agent definition owns the canonical state set:

- `RECEIVED`
- `CONTEXT_LOADING`
- `CONTEXT_VALIDATION`
- `DISCOVERY_REQUIRED`
- `WAITING_FOR_MANIFEST_APPROVAL`
- `READY_FOR_ANALYSIS`
- `ANALYSIS_IN_PROGRESS`
- `DEBUGGING_IN_PROGRESS`
- `TEST_DESIGN_IN_PROGRESS`
- `TEST_FIRST_VALIDATION`
- `IMPLEMENTATION_IN_PROGRESS`
- `IMPLEMENTATION_VALIDATION`
- `QA_REQUIREMENTS_IN_PROGRESS`
- `QA_ADVERSARIAL_IN_PROGRESS`
- `QUALITY_AUDIT_IN_PROGRESS`
- `CORRECTION_REQUIRED`
- `WAITING_FOR_HUMAN_DECISION`
- `READY_FOR_FINAL_APPROVAL`
- `APPROVED_FOR_COMMIT`
- `COMMIT_COMPLETED`
- `APPROVED_FOR_PUSH`
- `PUSH_COMPLETED`
- `COMPLETED`
- `BLOCKED`
- `CANCELLED`

The Orchestration Protocol defines valid transitions and handoff contracts.

### 9.3 Correction Cycle

When a validation failure requires code correction:

1. Record the failure and supporting evidence.
2. Identify the responsible correction.
3. Delegate the correction to the appropriate agent.
4. Apply the authorized change.
5. Re-execute relevant validation.
6. Reassess affected QA and quality results.

The maximum number of automatic correction cycles is three per card.

After reaching the limit, the workflow must stop and request human intervention.

---

## 10. Quality Assurance Architecture

Quality assurance is composed of three independent responsibilities.

### 10.1 QA Requirements

Validates whether the implementation satisfies:

- Functional requirements.
- Business rules.
- Acceptance criteria.
- Data requirements.
- API contracts.
- UI requirements.
- Integration behavior.
- Non-functional requirements.

The original task and approved business context are primary sources.

### 10.2 QA Adversarial

Evaluates the implementation against:

- Boundary conditions.
- Invalid inputs.
- Unexpected states.
- Error handling.
- Data consistency.
- Integration failures.
- Concurrency risks.
- Security weaknesses within authorized scope.
- Regression scenarios.
- Weak or incomplete tests.

The purpose is to challenge the implementation, not to confirm the Developer's conclusions.

### 10.3 Quality Auditor

Evaluates:

- Build status.
- Test execution.
- Coverage.
- Static analysis.
- Sonar results, when configured.
- New code issues.
- Code duplication.
- Dependency vulnerabilities.
- Manifest compliance.
- Git diff integrity.
- Quality Gate status.

### 10.4 Independent Evaluation

QA Requirements and QA Adversarial may execute in parallel against the same stable implementation snapshot.

If the implementation changes afterward, affected evaluations must be repeated.

The Quality Auditor must evaluate the final relevant snapshot.

---

## 11. Evidence Architecture

Evidence is a first-class framework component.

Every significant action and conclusion must be supported by traceable evidence.

### 11.1 Evidence Categories

- Source code evidence.
- Repository evidence.
- Command execution evidence.
- Build evidence.
- Test evidence.
- Coverage evidence.
- Static analysis evidence.
- UI evidence.
- Logs.
- External system responses.
- Approval records.

### 11.2 Evidence Lifecycle

```text
COLLECT
   |
   v
CLASSIFY
   |
   v
VALIDATE
   |
   v
LINK TO CLAIM
   |
   v
REVIEW
   |
   v
PRESERVE
```

Evidence must be associated with the applicable task, execution, agent, and repository snapshot.

### 11.3 Evidence Freshness

Changes to source code, tests, configuration, dependencies, or environment may invalidate previous evidence.

Affected checks must be repeated before final approval.

### 11.4 Evidence Authority

An agent report is not equivalent to an executed test result.

A screenshot is not equivalent to a verified backend operation.

A successful build is not equivalent to a successful Quality Gate.

The Evidence Policy defines the complete evidence requirements.

---

## 12. Execution Architecture

The framework delegates actual operations to the platform adapter and available tools.

### 12.1 Execution Categories

Operations are classified as:

- `READ_ONLY`
- `VALIDATION`
- `WRITE_OPERATION`
- `DESTRUCTIVE_OPERATION`
- `EXTERNAL_OPERATION`

### 12.2 Repository Safety

Before modifying a repository, agents must inspect:

- Git status.
- Current branch.
- HEAD commit.
- Existing modifications.
- Untracked files.
- Relevant diff.

### 12.3 Isolation Strategy

Prefer:

1. Git Worktree.
2. Dedicated branch.
3. Existing branch with protection of unrelated changes.

The framework must preserve existing developer work.

### 12.4 Tool Availability

The adapter must report actual capabilities.

If a required tool is unavailable:

- The affected operation must be marked blocked.
- The limitation must be reported.
- The agent must not simulate the result.
- An alternative may be proposed when appropriate.

### 12.5 Execution Boundaries

The Execution Protocol defines command execution, retries, destructive operations, repository safety, and artifact handling.

---

## 13. Human Approval Architecture

Human authorization is integrated into the workflow as an explicit control mechanism.

### 13.1 Approval Checkpoints

The framework may require approval for:

- Manifest activation.
- Scope expansion.
- New dependencies.
- Destructive operations.
- Database migrations with destructive impact.
- Security-sensitive changes.
- External operations.
- Final delivery.
- Commit.
- Push.

### 13.2 Approval Separation

Final delivery, commit, and push are separate authorization stages.

The framework may prepare an implementation without committing it.

A commit may be created without pushing it.

A push must never be inferred from an earlier approval.

### 13.3 Approval Records

Approval records must include:

- Request ID.
- Task ID.
- Requested operation.
- Scope.
- Target.
- Conditions.
- Human decision.
- Timestamp.
- Relevant evidence.

### 13.4 Approval Enforcement

The Orchestrator must verify authorization before delegating or executing a restricted operation.

The adapter must not assume approval merely because a platform permits an action.

---

## 14. Platform Adapter Architecture

The framework uses a platform adapter model to preserve core independence.

### 14.1 Adapter Responsibilities

Each adapter must define:

- Platform identity.
- Supported agent loading mechanism.
- Supported tool integrations.
- File access capabilities.
- Command execution capabilities.
- Repository interaction capabilities.
- Browser and UI automation capabilities.
- Artifact handling.
- Context limitations.
- Persistence capabilities.
- Approval interaction capabilities.

### 14.2 Initial Adapter: Abacus AI Desktop

The initial implementation targets Abacus AI Desktop.

The adapter must translate the framework's logical model into the platform's actual supported capabilities.

The framework must not assume that arbitrary Markdown files are automatically recognized as independent agents.

The adapter must explicitly document:

- Which instructions are loaded automatically.
- Which files require explicit context loading.
- How agents are selected or invoked.
- How tools are connected.
- How repository operations are performed.
- How execution results are captured.
- Which workflow state can be persisted.
- Which operations require manual intervention.

### 14.3 Future Adapter: GitHub Copilot in VS Code

A future adapter may provide:

- Copilot instruction mapping.
- Agent definition mapping.
- Skill or prompt mapping.
- Tool integration.
- Repository context.
- VS Code workflow support.

The future adapter must preserve the same constitutional and operational rules.

### 14.4 Capability Declaration

Adapters must declare capabilities using explicit statuses:

- `SUPPORTED`
- `PARTIALLY_SUPPORTED`
- `UNSUPPORTED`
- `UNKNOWN`

An adapter must not claim a capability that has not been validated.

---

## 15. Configuration Architecture

The framework separates global configuration, project configuration, and platform configuration.

### 15.1 Global Configuration

Defines:

- Core policies.
- Agent definitions.
- Workflow protocols.
- Shared schemas.
- Reusable templates.
- Global documentation.

### 15.2 Project Configuration

Defines:

- Project identity.
- Technology stack.
- Architecture.
- Coding standards.
- Testing strategy.
- Quality thresholds.
- Security requirements.
- Business context.

### 15.3 Platform Configuration

Defines:

- Adapter instructions.
- Tool mapping.
- Platform-specific capabilities.
- Loading conventions.
- Execution limitations.

### 15.4 Configuration Precedence

Configuration must be interpreted using the Constitution's authority hierarchy.

Platform configuration cannot override project manifests.

Project manifests cannot override global policies.

Task instructions cannot silently modify approved manifests.

---

## 16. Logical Directory Architecture

The framework is organized into two major areas:

1. Framework Foundation.
2. Project Integration.

The first contains reusable framework components.

The second contains project-specific configuration and the adapter integration needed by the target environment.

### 16.1 Framework Structure

```text
framework/
├── README.md
├── AGENTS.md
├── .ai/
│   ├── core/
│   │   ├── constitution.md
│   │   ├── foundation.md
│   │   ├── orchestration-protocol.md
│   │   ├── execution-protocol.md
│   │   ├── approval-policy.md
│   │   └── evidence-policy.md
│   │
│   ├── discovery/
│   │   ├── discovery-protocol.md
│   │   ├── discovery-checklist.md
│   │   └── confidence-rules.md
│   │
│   ├── manifest/
│   │   ├── manifest-contract.md
│   │   ├── project-manifest.schema.json
│   │   ├── architecture-manifest.schema.json
│   │   ├── coding-standards.schema.json
│   │   ├── testing-manifest.schema.json
│   │   ├── quality-manifest.schema.json
│   │   └── security-manifest.schema.json
│   │
│   ├── templates/
│   │   ├── project-manifest.yaml
│   │   ├── architecture-manifest.yaml
│   │   ├── coding-standards.yaml
│   │   ├── testing-manifest.yaml
│   │   ├── quality-manifest.yaml
│   │   ├── security-manifest.yaml
│   │   └── business-context.md
│   │
│   ├── workflows/
│   │   ├── card-intake.md
│   │   ├── investigation.md
│   │   ├── test-first.md
│   │   ├── implementation.md
│   │   ├── independent-qa.md
│   │   ├── quality-gate.md
│   │   └── delivery.md
│   │
│   └── adapters/
│       ├── adapter-contract.md
│       └── abacus/
│           ├── adapter.md
│           └── capability-map.md
│
└── .agents/
    ├── agents/
    │   ├── orchestrator.md
    │   ├── analyst.md
    │   ├── debugger.md
    │   ├── test-engineer.md
    │   ├── developer.md
    │   ├── qa-requirements.md
    │   ├── qa-adversarial.md
    │   └── quality-auditor.md
    │
    └── skills/
        └── ...
```

This is the logical target structure. Additional scripts, schemas, adapter files, and skills may be added as implementation progresses. The `.ai/adapters/` directory is planned and is not yet present in the framework repository.

### 16.2 Project Integration Structure

```text
my-project/
├── AGENTS.md
│
├── .agents/
│   ├── agents/
│   └── skills/
│
├── .ai/
│   └── project/
│       ├── project-manifest.yaml
│       ├── architecture-manifest.yaml
│       ├── coding-standards.yaml
│       ├── testing-manifest.yaml
│       ├── quality-manifest.yaml
│       ├── security-manifest.yaml
│       └── business-context.md
│
├── src/
└── ...
```

The exact integration structure may vary according to the target platform.

The adapter must document which framework files are shared, copied, referenced, or explicitly loaded.

### 16.3 Framework Distribution

The framework should maintain one authoritative version of its global policies and agent definitions.

Project installations must not become uncontrolled copies with independent policy modifications.

If files are copied into a project, their framework version and origin must remain identifiable.

Updates must be deliberate and reviewed.

---

## 17. Extensibility Architecture

The framework must support future expansion without compromising its core principles.

### 17.1 New Agents

New agents may be introduced when a specialized responsibility is justified.

Each new agent must include:

- Agent ID.
- Role.
- Scope.
- Inputs.
- Outputs.
- Allowed actions.
- Restrictions.
- Handoff contract.
- Definition of Done.

### 17.2 New Platforms

A new platform requires a dedicated adapter.

The adapter must preserve:

- Authority hierarchy.
- Agent responsibilities.
- Approval controls.
- Evidence integrity.
- Workflow states.
- Quality requirements.

### 17.3 New Technologies

New technologies are supported through project manifests and compatible execution tools.

The core framework must not require changes merely because a project adopts a new programming language or framework.

### 17.4 New Quality Tools

Quality tools may be integrated through the execution layer.

Their results must be mapped to the approved quality manifest and evidence contracts.

### 17.5 Skills

Skills may encapsulate reusable procedures such as:

- Java development.
- Spring Boot implementation.
- API testing.
- Database migration review.
- Frontend testing.
- Security review.
- Git operations.
- Documentation validation.

Skills complement agent definitions and do not replace their responsibilities or the core policies.

---

## 18. Architectural Constraints

The following constraints are mandatory.

### 18.1 No Monolithic Agent

The framework must not consolidate all responsibilities into one unrestricted agent.

### 18.2 No Project-Specific Rules in Global Core

Technology-specific or project-specific requirements must not be hardcoded into global policies unless they are genuinely universal framework rules.

### 18.3 No Platform Dependency in Core

The core framework must not rely on undocumented behavior of a particular AI platform.

### 18.4 No Autonomous Manifest Activation

Discovery cannot independently activate project rules.

### 18.5 No Self-Validation

The Developer cannot replace independent QA or final quality auditing.

### 18.6 No Simulated Execution

Missing tools or capabilities must produce a transparent limitation, not an invented result.

### 18.7 No Uncontrolled Agent Collaboration

All inter-agent work must follow explicit handoff contracts and Orchestrator coordination.

### 18.8 No Unbounded Correction Loops

The maximum of three automatic correction cycles per card must be enforced.

---

## 19. Architectural Acceptance Criteria

The framework architecture is considered established when:

- Global policies are separated from project-specific rules.
- Agent responsibilities are explicit.
- Orchestration contracts are defined.
- Execution and approval policies are defined.
- Evidence requirements are defined.
- Discovery is hybrid and human-approved.
- Manifest contracts and schemas are available.
- The initial platform adapter is documented.
- Platform capabilities are explicitly declared.
- Project integration structure is documented.
- Quality verification is independent.
- Workflow state transitions are defined.
- Correction cycle limits are enforced.
- Extensibility rules are documented.

The architecture must be reviewed against these criteria before the framework is considered ready for operational adoption.

---

## 20. Relationship With Other Framework Documents

| Document | Architectural Responsibility |
|---|---|
| `constitution.md` | Defines the framework's highest authority and mandatory principles. |
| `orchestration-protocol.md` | Defines workflow coordination and handoff contracts. |
| `execution-protocol.md` | Defines operational execution and repository safety. |
| `approval-policy.md` | Defines authorization and autonomy boundaries. |
| `evidence-policy.md` | Defines evidence integrity and validation. |
| `discovery-protocol.md` | Defines project discovery and manifest proposal generation. |
| `manifest-contract.md` | Defines the structure and lifecycle of project manifests. |
| `adapter-contract.md` | Defines platform adapter responsibilities and capabilities. Planned; not yet present. |
| Agent definitions | Define individual agent responsibilities and restrictions. |

This document provides the architectural model that connects these components.

---

## 21. Final Architectural Principle

The AI Development Agent Framework must remain modular, reusable, controlled, evidence-driven, and independent of individual project technologies.

Its architecture must allow specialized agents to collaborate without losing responsibility boundaries, project configurations to evolve without weakening global governance, and platform adapters to provide execution capabilities without changing the framework's fundamental rules.

**The framework defines how development is governed and coordinated. Approved project manifests define how each project must be developed. Platform adapters define how those capabilities are executed. Human authority remains in control.**