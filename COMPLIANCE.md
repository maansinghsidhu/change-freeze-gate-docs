# Compliance Control Mapping (ISO 27001 / SOC 2 / GDPR)

Change Freeze Calendar & Transition Gate is engineered specifically to provide deterministic, auditor-verifiable change-control evidence inside Jira & Jira Service Management (JSM).

## 1. ISO/IEC 27001:2022 Mapping

| Control | Requirement Summary | App Implementation | Auditor Evidence |
| :--- | :--- | :--- | :--- |
| **A.8.32 — Change Management** | Changes to information processing facilities and systems shall be subject to change management procedures, including blackout/freeze restrictions and emergency change governance. | Deterministic server-side `jira:workflowValidator` blocks transitions during active `HARD_BLOCK` freezes; emergency changes require documented justification (≥10 chars) and Jira/Project Admin CAB approval with bounded expiry (1–168h). | Exported CSV/JSON Audit Trail containing `TRANSITION_BLOCKED`, `OVERRIDE_REQUESTED`, `OVERRIDE_APPROVED`, and `TRANSITION_ALLOWED_OVERRIDE` events. |
| **A.8.15 — Logging** | Logs recording activities, exceptions, faults, and security events shall be produced, stored, and protected against tampering. | Append-only `audit_event` entity in Forge Storage with no update/delete APIs, linked by a **SHA-256 cryptographic hash chain** (`prevHash` → `entryHash`). | JSON export includes `hashChainIntegrity` verification report (`valid`, `checkedCount`, `brokenAtEventId`). |
| **A.5.15 / A.8.2 — Access Control & Privileged Access** | Access to administrative functions shall be restricted based on least privilege. | Server-side Jira permission verification via `api.asUser().requestJira('/rest/api/3/mypermissions')` on every mutation and audit query; denied attempts logged as `RBAC_DENIED`. | Audit trail `RBAC_DENIED` entries + `manifest.yml` least-privilege scopes (`storage:app`, `read:jira-work`, `read:jira-user`). |

## 2. SOC 2 Trust Services Criteria Mapping

| Criterion | Requirement Summary | App Implementation |
| :--- | :--- | :--- |
| **CC8.1 — Change Management** | Authorizes, designs, develops, configures, documents, tests, approves, and implements changes to infrastructure and software. | Enforces hard-block freeze gates on Jira/JSM workflow transitions, separates emergency override requestors from Admin/CAB approvers, and captures immutable actor + UTC timestamp + justification records. |
| **CC6.1 / CC6.3 — Logical Access Controls** | Restricts logical access to system configurations and audit logs based on role and least privilege. | Strictly separates Global Admin (`ADMINISTER`), Project Admin (`ADMINISTER_PROJECTS`), and standard issue users; prevents project-to-global scope escalation on freeze edits. |
| **CC7.2 — System Monitoring** | Monitors for unauthorized access attempts and policy exceptions. | Logs every blocked transition, advisory warning, emergency override lifecycle event, and unauthorized RBAC attempt in real time. |

## 3. GDPR Alignment
- **Art. 5(1)(c) Data Minimization:** Stores only Atlassian `accountId` references and governance metadata; no emails, display names, or issue descriptions stored.
- **Art. 25 Privacy by Design & Default:** Zero external network egress (`manifest.yml` contains zero `permissions.external` entries) and PII-free structured operational logging.
- **Art. 32 Security of Processing:** Tenant-isolated Forge storage, fail-closed workflow validation, strict input sanitization, and OWASP CSV formula-injection neutralization.
- **Art. 44–49 Data Residency:** Automatic alignment with the customer's Atlassian Cloud Data Residency realm via Forge-hosted storage.

## 4. Verifying Audit Export Integrity (For External Auditors)
Every JSON audit export includes `hashChainIntegrity`. External auditors can independently recompute each event's `entryHash`:
```text
entryHash = SHA-256(JSON.stringify([
  prevHash, id, sequenceTs, eventType, actorAccountId,
  projectKey, issueKey, freezeId, freezeTitle,
  enforcementMode, justification, details
]))
```
The first event uses `GENESIS_HASH` (`64` zeros); each subsequent event's `prevHash` must equal the prior event's `entryHash`.
