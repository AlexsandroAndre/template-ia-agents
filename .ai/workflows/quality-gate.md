# Quality Gate Workflow

## Document ID
`workflow-quality-gate`

## Version
1.0

## Status
Foundation

## Scope
Global Framework

---

## 1. Purpose

This workflow defines how the framework executes, verifies, and decides the Quality Gate for a development card.

It establishes:

- The conditions required to start the Quality Gate.
- How the Quality Gate checklist is derived from the approved Quality Manifest.
- How required tools are executed or verified.
- How evidence is collected, validated, and checked for freshness.
- How the Quality Gate result is determined.
- How the SonarQube / SonarCloud result is handled when configured as a required tool.
- How non-PASS results are handled.
- The handoff contract between the Quality Auditor and the Orchestrator.

The Quality Gate is owned by the approved `quality-manifest.yaml`. This workflow does not define thresholds, tools, or checks. It defines how the configured checks are executed and evaluated.

---

## 2. Preconditions

The Quality Gate MUST NOT start unless:

1. The project manifests are approved and valid.
2. The implementation is complete.
3. The implementation validation has passed.
4. The QA Requirements report has been received.
5. The QA Adversarial report has been received.
6. Blocking QA findings have been corrected or explicitly handled through an authorized exception.
7. The repository snapshot to be audited is identified.
8. The approved `quality-manifest.yaml` is loaded.

If any precondition is not satisfied, the Orchestrator MUST NOT start the Quality Gate. The workflow remains in its current state or moves to `BLOCKED`, according to the Orchestration Protocol.

---

## 3. Participants

| Participant | Responsibility |
|---|---|
| Orchestrator | Starts the workflow, provides the task package, validates the handoff, and routes non-PASS results. It never approves the Quality Gate. |
| Quality Auditor | Executes or verifies the configured checks, collects evidence, evaluates thresholds, and returns the Quality Gate decision and audit report. |
| Developer | Applies authorized corrections when the Quality Gate returns `FAIL` and a correction cycle is opened. It does not evaluate or approve the Quality Gate. |
| Human | Decides on exceptions, accepted risks, scope changes, and final delivery approval. |

The Quality Auditor must be independent from the implementation. The Developer must not evaluate its own implementation.

---

## 4. Inputs

The Quality Auditor MUST load:

### Global Foundation
- `AGENTS.md`
- `.ai/core/constitution.md`
- `.ai/core/foundation.md`
- `.ai/core/execution-protocol.md`
- `.ai/core/approval-policy.md`
- `.ai/core/evidence-policy.md`
- `.ai/core/orchestration-protocol.md`

### Approved Project Configuration
- `.ai/project/project-manifest.yaml`
- `.ai/project/architecture-manifest.yaml`
- `.ai/project/coding-standards.yaml`
- `.ai/project/testing-manifest.yaml`
- `.ai/project/quality-manifest.yaml`
- `.ai/project/security-manifest.yaml`
- `.ai/project/business-context.md`

### Task Inputs
- Original card and acceptance criteria.
- Analyst report.
- Debugger report, when applicable.
- Test Engineer report.
- Developer implementation report.
- QA Requirements report.
- QA Adversarial report.
- Repository snapshot reference (branch, commit, or working-tree reference).
- Available build, test, coverage, static-analysis, and security reports.

If a required manifest is missing, invalid, or not approved, the Quality Gate MUST be reported as `BLOCKED`.

---

## 5. Workflow Steps

### Step 1 — Confirm Scope and Snapshot

The Quality Auditor confirms:

- The card identifier and project identifier.
- The repository branch and the audited commit or working-tree reference.
- The files changed by the card.
- The approved Quality Gate scope (`quality.quality_gate.evaluation_scope`).
- The approved manifest versions used for the evaluation.

The audited snapshot MUST be recorded in the audit report.

### Step 2 — Build the Quality Gate Checklist

The Quality Auditor derives the checklist from the approved `quality-manifest.yaml`:

1. Read `quality.quality_gate.enabled`.
2. If the Quality Gate is disabled, report `NOT_APPLICABLE` with the manifest justification and stop the gate evaluation.
3. Read every entry in `quality.quality_gate.checks`.
4. Include only checks with `enabled: true`.
5. For each enabled check, record:
   - `id`
   - `name`
   - `category`
   - `blocking`
   - `failure_behavior`
   - `scope`
   - `tool_reference`
   - `threshold_reference`
   - `source_manifest` and `source_reference`, when present
6. Resolve every cross-manifest reference before executing checks. An unresolved reference is a blocker.

The checklist MUST NOT add checks that are not defined in the approved manifest. The Quality Auditor MUST NOT introduce new thresholds or modify existing ones.

### Step 3 — Execute or Verify Required Tools

For each check, the Quality Auditor executes the required tool or verifies the existing execution evidence.

The execution or verification MUST cover, as applicable:

- Build.
- Unit tests.
- Integration tests.
- Regression tests.
- Coverage collection and coverage thresholds.
- Static analysis.
- SonarQube / SonarCloud, when configured.
- Security analysis.
- Dependency vulnerability analysis.
- License analysis.
- Duplication and complexity analysis.
- Quality dimensions and metrics.
- Diff inspection.
- Manifest compliance.

Rules:

1. Use only tools declared in the approved manifests or explicitly authorized for the task.
2. A tool that was not executed MUST NOT be reported as passing.
3. A report that is missing, stale, invalid, or unrelated to the audited snapshot MUST NOT produce `PASS`.
4. A tool that is unavailable MUST NOT be treated as a successful validation.
5. The Quality Auditor MUST NOT modify source code, tests, manifests, or thresholds to make a check pass.

### Step 4 — Verify Evidence

For every executed or verified check, the Quality Auditor validates:

- The evidence exists and is retrievable.
- The evidence is traceable to the audited snapshot.
- The evidence is current according to `quality.evidence.freshness_policy`.
- The evidence was produced by the declared tool and command.
- The evidence is not contradicted by another source.

Evidence that is missing, stale, or contradictory MUST be reported. The Quality Auditor MUST NOT fabricate, reconstruct, or infer tool results.

### Step 5 — Evaluate Checks

For each enabled check, the Quality Auditor assigns one result:

| Result | Meaning |
|---|---|
| `PASS` | The check was executed or verified and satisfies its requirement. |
| `FAIL` | The check was executed and did not satisfy its requirement. |
| `BLOCKED` | The check could not be executed or verified because a required tool, environment, permission, manifest, or evidence source is unavailable. |
| `INCOMPLETE` | The check was partially evaluated, but required evidence is missing or insufficient. |
| `NOT_APPLICABLE` | The check does not apply, with an approved justification. |

Rules:

1. A check with `blocking: true` that returns `FAIL` makes the Quality Gate `FAIL`.
2. A check with `blocking: true` that returns `BLOCKED` makes the Quality Gate `BLOCKED`.
3. A check with `blocking: true` that returns `INCOMPLETE` makes the Quality Gate `INCOMPLETE`.
4. A check with `blocking: false` does not block the Quality Gate, but its result MUST be reported.
5. A missing mandatory check MUST NOT be silently omitted.
6. A check MUST NOT be marked `NOT_APPLICABLE` without an approved project rule or an explicit human decision.
7. The Quality Auditor MUST preserve the distinction between `FAIL`, `BLOCKED`, and `INCOMPLETE`.

### Step 6 — Determine the Quality Gate Result

The Quality Gate result is determined by the approved `quality.quality_gate.blocking_policy` and `quality.quality_gate.decision_policy`.

Default evaluation order:

1. If any blocking check is `BLOCKED`, the Quality Gate is `BLOCKED`.
2. If any blocking check is `INCOMPLETE`, the Quality Gate is `INCOMPLETE`.
3. If any blocking check is `FAIL`, the Quality Gate is `FAIL`.
4. If all mandatory checks are `PASS` or justified `NOT_APPLICABLE`, the Quality Gate is `PASS`.

The Quality Gate is `PASS` only when:

- All mandatory checks have been executed.
- Results are available and verifiable.
- The evaluated repository snapshot is identified.
- Configured thresholds are satisfied.
- No mandatory check remains unresolved.
- Evidence is current.
- No blocking issue remains.

A successful build alone does not establish a successful Quality Gate.

### Step 7 — Handle Non-PASS Results

| Quality Gate result | Orchestrator action |
|---|---|
| `PASS` | Proceed to the audit report and request final delivery approval. |
| `FAIL` | Open a correction cycle, within the global limit of three automatic correction cycles. |
| `BLOCKED` | Report the blocker. Do not open a code correction cycle when the blocker is a missing tool, environment, permission, or evidence source. |
| `INCOMPLETE` | Request the missing evidence or report the limitation. Do not treat it as `PASS`. |
| `NOT_APPLICABLE` | Record the approved justification and proceed according to the Orchestration Protocol. |

Rules:

1. The Orchestrator MUST NOT convert `FAIL`, `BLOCKED`, or `INCOMPLETE` into `PASS`.
2. The Orchestrator MUST NOT weaken quality criteria to make the task pass.
3. After three automatic correction cycles, the Orchestrator MUST stop and request human intervention.
4. A correction cycle MUST re-execute the affected checks and re-evaluate the Quality Gate against the new snapshot.
5. Evidence from a previous snapshot MUST NOT be reused after a relevant change.

### Step 8 — Produce the Audit Report and Handoff

The Quality Auditor produces the final technical audit report containing:

- Audit summary and audited snapshot.
- Quality Gate results by dimension.
- Findings with severity, confidence, category, evidence, and required action.
- Manifest compliance results.
- Configured thresholds and measured values.
- Evidence inventory.
- Unverified items.
- Final decision and primary handoff status.

The Quality Auditor returns exactly one primary handoff status:

- `QUALITY_AUDIT_PASSED`
- `QUALITY_AUDIT_FAILED`
- `QUALITY_AUDIT_BLOCKED`
- `QUALITY_AUDIT_INCOMPLETE`
- `APPROVAL_REQUIRED`
- `NEEDS_CLARIFICATION`

The Orchestrator validates the handoff before transitioning the workflow.

---

## 6. SonarQube / SonarCloud Verification

SonarQube and SonarCloud are treated as quality tools, not as a skill. When the approved `quality-manifest.yaml` configures Sonar as a required tool, the Sonar result is a mandatory condition for delivery.

### 6.1 Configuration Requirements

When Sonar is used, the approved `quality-manifest.yaml` MUST declare:

1. The tool in `quality.analysis.static_analysis.tools`, with `required: true` when the result is mandatory.
2. At least one blocking check in `quality.quality_gate.checks` with:
   - `category: "STATIC_ANALYSIS"` or a more specific category.
   - `tool_reference` identifying the Sonar tool.
   - `blocking: true`.
   - `failure_behavior: "FAIL"`.
   - `source_manifest: "QUALITY"` and `source_reference: "QUALITY:analysis.static_analysis"`.
3. A required evidence artifact in `quality.evidence.required_artifacts` with `type: "STATIC_ANALYSIS_REPORT"` and `required_for_completion: true`.
4. `quality.evidence.missing_evidence_behavior: "BLOCKED"` when the absence of the report must block delivery.

### 6.2 Execution and Verification

The Quality Auditor MUST:

1. Confirm that the Sonar tool is declared in the approved manifest.
2. Confirm the configured command or configuration reference.
3. Execute the Sonar analysis or verify the existing execution evidence.
4. Confirm that the analysis corresponds to the audited snapshot.
5. Confirm that the report is current according to the evidence freshness policy.
6. Extract the metrics required by the configured checks and thresholds.
7. Compare the measured values with the approved thresholds.
8. Record the result for each Sonar check.

The Quality Auditor MUST NOT:

- Assume that every project uses Sonar.
- Report a Sonar result that was not produced by an actual execution.
- Reuse a Sonar report from a different commit or snapshot.
- Modify thresholds or suppress findings to obtain `PASS`.
- Treat a missing Sonar report as `PASS` or `NOT_APPLICABLE`.

### 6.3 Missing or Unavailable Sonar Result

When the approved manifest declares Sonar as a required tool or registers a blocking Sonar check:

- If the tool was not executed, the check is `BLOCKED`.
- If the report is missing, the check is `BLOCKED`.
- If the report is stale or unrelated to the audited snapshot, the check is `BLOCKED`.
- If the tool is unavailable, the check is `BLOCKED`.
- If the report exists and a configured threshold is not satisfied, the check is `FAIL`.

A `BLOCKED` Sonar check makes the Quality Gate `BLOCKED`. The Orchestrator MUST report the blocker and MUST NOT request final delivery approval until the required result is available or a human explicitly authorizes an exception through the approved exception process.

An approved exception MUST be recorded in `quality.exceptions` with its approval metadata and scope. An exception MUST NOT be created by an agent.

### 6.4 Sonar Evidence

The Sonar evidence MUST include:

- Tool name and version, when available.
- Command or configuration reference.
- Audited commit or snapshot reference.
- Execution timestamp, when available.
- Report location or artifact reference.
- Metrics evaluated and measured values.
- Check results.

---

## 7. Quality Gate Result Contract

| Field | Description |
|---|---|
| `card_id` | Card identifier. |
| `project_id` | Project identifier. |
| `audited_snapshot` | Branch, commit, or working-tree reference. |
| `manifest_versions` | Approved manifest versions used. |
| `gate_result` | `PASS`, `FAIL`, `BLOCKED`, `INCOMPLETE`, or `NOT_APPLICABLE`. |
| `checks` | List of evaluated checks with result and evidence. |
| `findings` | Findings produced by the audit. |
| `evidence_inventory` | Evidence inspected. |
| `unverified_items` | Checks that could not be verified. |
| `handoff_status` | Primary handoff status returned to the Orchestrator. |

---

## 8. Evidence Requirements

The Quality Gate evidence MUST follow the Evidence Policy.

Minimum evidence, when applicable to the approved manifest:

- Build result.
- Unit test result.
- Integration test result.
- Regression test result.
- Coverage report.
- Static analysis report.
- SonarQube / SonarCloud result, when configured.
- Duplication analysis.
- Dependency vulnerability report.
- Security scan.
- Diff inspection.
- Manifest compliance findings.

Missing evidence is never a `PASS`.

---

## 9. Restrictions

The Quality Auditor MUST NOT:

- Modify production code, tests, manifests, or thresholds.
- Add or remove dependencies.
- Approve its own corrections.
- Commit or push changes.
- Discard or overwrite existing developer work.
- Execute destructive operations without authorization.
- Claim a tool passed when it was not executed.
- Treat unavailable tools as successful checks.
- Override failed QA results.
- Convert `FAIL`, `BLOCKED`, or `INCOMPLETE` into `PASS`.

The Orchestrator MUST NOT:

- Approve the Quality Gate on behalf of the Quality Auditor.
- Skip mandatory checks without an authorized exception.
- Request final delivery approval when the Quality Gate is not `PASS`.

---

## 10. Handoff to the Orchestrator

The Quality Auditor returns its report and primary handoff status to the Orchestrator.

The Orchestrator then:

1. Validates the handoff.
2. Records the Quality Gate result and evidence references.
3. Routes the workflow:
   - `QUALITY_AUDIT_PASSED` → request final delivery approval.
   - `QUALITY_AUDIT_FAILED` → open or continue a correction cycle, within the limit.
   - `QUALITY_AUDIT_BLOCKED` → report the blocker and wait for resolution or human decision.
   - `QUALITY_AUDIT_INCOMPLETE` → request missing evidence or report the limitation.
   - `APPROVAL_REQUIRED` → request the specific human decision.
   - `NEEDS_CLARIFICATION` → request clarification.

A `QUALITY_AUDIT_PASSED` does not authorize a commit or push.

---

## 11. Definition of Done

The Quality Gate workflow is complete when:

1. The preconditions were verified.
2. The Quality Gate checklist was derived from the approved manifest.
3. Every enabled check was executed or verified.
4. Evidence was validated for existence, traceability, and freshness.
5. The Sonar result was executed or verified when configured as required.
6. The Quality Gate result was determined.
7. Non-PASS results were routed according to this workflow.
8. The audit report was produced.
9. The primary handoff status was returned to the Orchestrator.
10. The Orchestrator recorded the result and evidence references.

---

## 12. Operating Principle

**The Quality Gate is a decision supported by executed evidence. A missing required result, including a required Sonar report, is a blocker, not an approval.**
