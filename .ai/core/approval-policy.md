# Approval Policy

## Document ID
`approval-policy`

## Version
1.0

## Status
Foundation

## Scope
Global Framework

---

## 1. Purpose

This document defines the mandatory human approval and autonomy rules governing all framework agents.

Its objectives are to:

- Establish clear autonomy boundaries.
- Protect human control over important decisions.
- Prevent unauthorized operations.
- Define approval checkpoints.
- Standardize approval requests.
- Distinguish implementation authorization from delivery authorization.
- Ensure that sensitive or irreversible operations require explicit consent.

This policy applies to every agent, workflow, execution environment, and platform adapter.

No agent or adapter may override this policy.

---

## 2. Fundamental Principles

### 2.1 Human Authority

The human developer retains ultimate authority over project decisions and protected operations.

Agents may analyze, recommend, implement, and validate within their authorized scope.

They cannot grant themselves additional permissions.

### 2.2 Explicit Authorization

Approval must be explicit.

The following do not constitute approval:

- Silence.
- Lack of response.
- Previous approval for another operation.
- Approval of a similar task.
- Agent assumptions.
- Statements such as "looks good" when the intended operation is unclear.

### 2.3 Least Privilege

Agents receive only the permissions necessary for their assigned responsibilities.

Authorization for one task does not grant unrestricted access to the repository or environment.

### 2.4 Approval Traceability

Every approval-controlled operation must have a traceable authorization record.

### 2.5 No Approval by Default

If an operation requires approval and authorization is unavailable, execution must stop.

The agent must report `APPROVAL_REQUIRED` or the appropriate blocked status.

---

## 3. Autonomy Levels

The framework defines four autonomy levels.

### LEVEL 0 — READ_ONLY

The agent may inspect and analyze information without modifying project state.

Examples:

- Reading files.
- Inspecting source code.
- Reviewing Git history.
- Analyzing logs.
- Reading test reports.
- Identifying potential defects.
- Producing recommendations.

### LEVEL 1 — CONTROLLED_EXECUTION

The agent may execute safe, scoped operations.

Examples:

- Running builds.
- Running tests.
- Running static analysis.
- Generating temporary reports.
- Creating authorized task files.
- Updating implementation files within an approved card scope.

All modifications must be traceable and preserve unrelated work.

### LEVEL 2 — HUMAN_APPROVAL_REQUIRED

The agent may prepare an operation but cannot execute it until explicit human authorization is received.

Examples:

- Adding unapproved dependencies.
- Changing project architecture.
- Modifying approved manifests.
- Destructive database migrations.
- Deleting important project files.
- Modifying production infrastructure.
- Committing changes.
- Pushing changes.
- Exceeding the correction-cycle limit.

### LEVEL 3 — PROHIBITED_WITHOUT_EXPLICIT_HUMAN_CONTROL

The framework must never independently perform these operations.

They require direct human control or a specifically authorized external process.

Examples:

- Executing real financial transactions.
- Deleting production data.
- Exposing credentials.
- Publishing confidential information.
- Disabling mandatory security controls.
- Bypassing authentication or access restrictions.
- Performing unauthorized production changes.

Even when a human requests a sensitive operation, the framework must respect applicable law, security policies, platform restrictions, and tool limitations.

---

## 4. Default Autonomy Matrix

| Operation | Default Level |
|---|---|
| Read source code | LEVEL 0 |
| Analyze requirements | LEVEL 0 |
| Inspect Git status | LEVEL 0 |
| Run unit tests | LEVEL 1 |
| Run build | LEVEL 1 |
| Run static analysis | LEVEL 1 |
| Generate temporary reports | LEVEL 1 |
| Modify authorized source code | LEVEL 1 |
| Modify authorized tests | LEVEL 1 |
| Create task-scoped files | LEVEL 1 |
| Add new dependency | LEVEL 2 |
| Upgrade major framework version | LEVEL 2 |
| Change project architecture | LEVEL 2 |
| Modify approved manifests | LEVEL 2 |
| Perform destructive migration | LEVEL 2 |
| Delete unrelated files | LEVEL 2 |
| Modify deployment infrastructure | LEVEL 2 |
| Access production environment | LEVEL 2 or 3, depending on operation |
| Commit | LEVEL 2 |
| Push | LEVEL 2 |
| Force push | LEVEL 3 |
| Delete production data | LEVEL 3 |
| Execute real financial transactions | LEVEL 3 |

Project-specific policies may impose stricter restrictions.

They cannot weaken mandatory global restrictions.

---

## 5. Implementation Authorization

Implementation authorization is granted when:

- The task scope is clear.
- Required project manifests are approved.
- Required prerequisites are satisfied.
- The execution environment is available.
- No unresolved approval checkpoint blocks implementation.

Under the framework's standard operating model, the Orchestrator may authorize the Developer to modify files within the approved card scope.

This authorization does not permit:

- Unapproved dependencies.
- Unapproved architecture changes.
- Destructive operations.
- Changes outside the card scope.
- Manifest modifications.
- Commit or push.

The Developer must stop and request authorization if implementation requires any restricted operation.

---

## 6. Manifest Approval

Project manifests are authoritative configuration documents.

Their activation or modification requires human approval.

### 6.1 Initial Activation

During project discovery:

1. Agents inspect the repository.
2. Discovery results are classified by confidence.
3. Draft manifests are generated.
4. Conflicts and assumptions are reported.
5. The human reviews the proposed configuration.
6. Approved manifests become authoritative.

A manifest with status `DRAFT`, `PROPOSED`, `PENDING_APPROVAL`, `REJECTED`, `DEPRECATED`, or `INVALID` must never be treated as approved. Only a manifest with `manifest.status: APPROVED` and `approval.status: APPROVED` is active project configuration.

### 6.2 Manifest Modification

Agents may propose changes to approved manifests.

They must not activate those changes autonomously.

The approval request must include:

- Manifest name.
- Current version.
- Proposed version.
- Changed fields.
- Reason for each change.
- Impact on existing standards.
- Affected workflows.
- Risks.

### 6.3 Manifest Immutability During Card Execution

Approved manifests are immutable during an active card execution.

If a new requirement reveals that a manifest is incorrect:

1. Stop the affected operation.
2. Report the conflict.
3. Request a manifest change.
4. Obtain human approval.
5. Apply the change through the approved configuration workflow.
6. Revalidate the card against the new manifest version.

---

## 7. Dependency Approval

Before introducing a new dependency, the Developer must provide:

- Dependency name.
- Version.
- Purpose.
- Alternatives considered.
- Compatibility assessment.
- Security and maintenance assessment.
- Licensing considerations when relevant.
- Impact on build and runtime.

The Orchestrator requests human approval.

The dependency may only be added after authorization.

Existing approved dependencies may be used within their documented purpose.

Dependency upgrades must follow the project policy and require approval when they introduce significant compatibility or security implications.

---

## 8. Destructive Operations

Destructive operations require explicit human approval.

Examples include:

- Deleting files or directories.
- Dropping database tables.
- Removing database columns.
- Deleting records.
- Rewriting Git history.
- Resetting branches.
- Removing infrastructure resources.
- Replacing important configuration.

The approval request must explain:

- What will be changed or removed.
- Why the operation is necessary.
- Which resources are affected.
- Whether the operation is reversible.
- Available backup or recovery strategy.
- Expected consequences.

Agents must not execute the operation before authorization.

A destructive operation must never be disguised as a normal implementation step.

---

## 9. Security-Sensitive Operations

The following operations require explicit human review and authorization when applicable:

- Changing authentication or authorization behavior.
- Modifying permission models.
- Changing encryption configuration.
- Modifying secret-management mechanisms.
- Changing security controls.
- Accessing sensitive production information.
- Modifying network access rules.
- Changing audit or compliance mechanisms.

Agents must not weaken security controls to make tests pass.

Security exceptions must be documented, justified, and approved.

No approval can authorize an operation that violates applicable law or platform security restrictions.

---

## 10. Correction Cycle Approval

The Foundation permits a maximum of three automatic correction cycles per card.

The Orchestrator controls the counter.

When the limit is reached:

1. Stop automatic correction.
2. Preserve the current repository state.
3. Consolidate unresolved findings.
4. Report previous attempts.
5. Request explicit human direction.

Further corrections require authorization.

Human authorization does not reset the historical correction count.

Any additional authorized correction must be recorded as a human-directed continuation.

---

## 11. Human Approval Checkpoints

The following checkpoints must be enforced:

| Checkpoint | Approval Required |
|---|---|
| Project manifest activation | Yes |
| Approved manifest modification | Yes |
| Unapproved dependency | Yes |
| Architecture change outside scope | Yes |
| Destructive operation | Yes |
| Security-sensitive exception | Yes |
| Production modification | Yes |
| Scope expansion | Yes |
| Correction beyond automatic limit | Yes |
| Final delivery acceptance | Yes |
| Commit | Yes |
| Push | Separate approval |

The Orchestrator must not advance beyond a mandatory checkpoint until authorization is received.

---

## 12. Final Delivery Approval

Final delivery approval occurs only after:

- Implementation is complete.
- Required tests pass.
- QA Requirements passes.
- QA Adversarial passes.
- Quality Audit passes.
- Required evidence is available.
- No unresolved mandatory blocker remains.

The Orchestrator must present a consolidated delivery report.

The human may:

- Approve delivery.
- Reject delivery.
- Request additional changes.
- Accept a documented non-blocking risk.
- Request clarification.

Delivery approval confirms acceptance of the proposed implementation state.

It does not automatically authorize Git operations.

---

## 13. Commit Authorization

Commit requires a separate explicit authorization.

Before requesting approval, the Orchestrator must provide:

- Current branch.
- Changed files.
- Final diff summary.
- Test results.
- Quality Gate status.
- Proposed commit message.
- Any relevant unresolved risks.

After approval:

1. Verify that the repository state has not changed unexpectedly.
2. Confirm the authorized branch.
3. Confirm the proposed commit scope.
4. Execute the commit.
5. Verify the resulting commit.
6. Record its hash and result.

If the repository changes after approval, the previous authorization must be reconsidered.

Commit authorization must not be inferred from delivery approval.

---

## 14. Push Authorization

Push requires a separate explicit authorization.

Before execution, present:

- Remote repository.
- Target branch.
- Commit reference.
- Whether the operation is a normal push or another type of update.
- Relevant repository state.

After approval:

1. Verify the approved remote and branch.
2. Confirm that the commit matches the authorized state.
3. Execute the push.
4. Verify the remote result.
5. Record the resulting state.

Force push is prohibited without direct human control and a separately approved recovery plan.

Push authorization must never be inferred from commit authorization.

---

## 15. Approval Request Contract

Every approval request must contain:

```yaml id="s2d7qp"
approval_request:
  approval_id: ""
  card_id: ""
  project_id: ""
  requested_by: ""
  operation: ""
  autonomy_level: "LEVEL_2"

  description: ""
  justification: ""

  affected_resources: []

  risks: []

  reversibility:
    reversible: null
    recovery_plan: ""

  proposed_action: ""

  authorization_scope:
    files: []
    branches: []
    environments: []
    operation_limits: []

  status: "PENDING"
```

### Approval Response

```yaml id="h0p3as"
approval_response:
  approval_id: ""
  decision: "APPROVED"
  approved_by: ""
  approved_at: null
  authorized_scope: ""
  conditions: []
  comments: ""
```

Allowed decisions:

- `APPROVED`
- `REJECTED`
- `NEEDS_CLARIFICATION`
- `CANCELLED`

The actual platform adapter may use a different interaction format, but it must preserve the meaning and traceability of these fields.

---

## 16. Approval Scope and Expiration

Approval is limited to the specific operation and scope described in the request.

An approval must not be reused when:

- The operation changes.
- The target environment changes.
- The affected resources expand.
- The repository state changes materially.
- The risk profile changes.
- The approval conditions are no longer satisfied.

Approval is valid only for the authorized execution context.

If the platform cannot reliably associate an approval with its operation, the Orchestrator must request confirmation immediately before execution.

---

## 17. Approval Failure Handling

If approval is rejected:

- Do not execute the requested operation.
- Record the decision.
- Evaluate whether a safe alternative exists.
- Report the impact on the task.

If approval is unclear:

- Do not interpret it as approval.
- Request clarification.

If approval is unavailable:

- Keep the workflow waiting.
- Do not proceed with the protected operation.

If an approved operation becomes unsafe:

- Stop execution.
- Report the changed conditions.
- Request new authorization.

---

## 18. Auditability

The framework must maintain an approval history.

Each record must identify:

- Approval ID.
- Card ID.
- Operation.
- Requesting agent.
- Human decision.
- Authorized scope.
- Conditions.
- Execution result.
- Timestamp, when available.

Approval records must not be silently rewritten.

Corrections to records must preserve the original decision history.

Agents must not fabricate human identities, approval timestamps, or authorization records.

---

## 19. Platform Adapter Requirements

Each platform adapter must establish how human approval is obtained and verified.

The Abacus adapter must not assume that:

- A natural-language response automatically authorizes every pending operation.
- A previous conversation approval applies to a new operation.
- The platform provides persistent approval records.
- The agent can distinguish every user intention without clarification.

When authorization cannot be reliably established, the adapter must request explicit confirmation.

Unsupported approval capabilities must be documented.

---

## 20. Definition of Done

The approval process is complete when:

1. The requested operation is clearly identified.
2. Required context and risks are presented.
3. The human decision is explicit.
4. The authorization scope is recorded.
5. Conditions are respected.
6. The operation is executed only when approved.
7. The result is verified and recorded.

---

## 21. Operating Principle

**Autonomy is permission within boundaries, not unrestricted authority. Prepare freely, execute responsibly, and obtain explicit approval before protected operations.**