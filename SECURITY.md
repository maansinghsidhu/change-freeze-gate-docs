# Security Policy — Change Freeze Calendar & Transition Gate

## Architecture & Trust Model ("Runs on Atlassian")
Change Freeze Calendar & Transition Gate is built 100% on **Atlassian Forge** compute and storage:
- **Strict Zero Egress:** `manifest.yml` declares **zero** external fetch, image, script, style, or font domains. Customer data never leaves the Atlassian Cloud tenant.
- **No External Infrastructure:** Zero third-party servers, databases, queues, or analytics SDKs.
- **Content Security:** Custom UI static assets are compiled with Vite and served directly by Atlassian Forge with zero `unsafe-eval` or external scripts.

## Least-Privilege OAuth Scopes
The app requests only the minimum Jira Cloud & Forge scopes required to function:
| Scope | Purpose |
| :--- | :--- |
| `storage:app` | Persists freeze windows, emergency overrides, and the append-only SHA-256 audit log inside tenant-isolated Forge Storage. |
| `read:jira-work` | Reads issue project/labels for transition validation and checks user permissions (`mypermissions`) & project lists. |
| `read:jira-user` | Dynamically resolves human-readable user display names in memory via `/rest/api/3/user/bulk` for Overrides and Audit Trail views — zero emails or display names are ever persisted to Forge Storage. |

No Jira write scopes (`write:jira-work`, `manage:jira-configuration`, etc.) are requested.

## Server-Side Access Control (RBAC)
Client UI state is **never** trusted for authorization. Every mutation and audit resolver independently verifies caller permissions via `api.asUser().requestJira('/rest/api/3/mypermissions')`:
- **Global Freeze CRUD & Global Audit Export:** Requires Jira `ADMINISTER`.
- **Project Freeze CRUD & Project Audit Export:** Requires Jira `ADMINISTER` or `ADMINISTER_PROJECTS` for the exact target project. Updating a freeze window verifies permissions on **both** the existing and target scope to prevent scope escalation.
- **Emergency Override Approval / Revocation:** Requires Jira `ADMINISTER` or `ADMINISTER_PROJECTS` for the issue's project.
- **Emergency Override Request:** Requires `EDIT_ISSUES` or `TRANSITION_ISSUES` on the specific issue.
- **Audit Logging of Denials:** Every denied RBAC check appends an `RBAC_DENIED` event to the immutable audit trail.

## Fail-Closed Workflow Enforcement
If `jira:workflowValidator` encounters an unexpected storage or runtime error while evaluating a transition, it **fails closed** (`result: false`) to prevent silent change-control bypasses during an active freeze.

## Input Validation, Injection & Logging Controls
- **Strict Input Validation:** All dates are normalized to ISO-8601 UTC (`startUtc < endUtc`, 5 min – 366 day bounds), IANA timezones are verified via `Intl.DateTimeFormat`, and project/issue keys and exception labels are strictly regex-validated.
- **CSV Formula-Injection Neutralization (OWASP):** Exported CSV cells starting with `=`, `+`, `-`, `@`, `\t`, or `\r` (including after leading whitespace) are neutralized with a leading single quote (`'`) and RFC 4180 escaped.
- **PII-Free Operational Logging:** Structured Forge logs emit only operational identifiers (`operation`, `code`, `freezeId`, `projectKey`, `issueKey`, `durationMs`). Emails, display names, justifications, and secrets are never logged.

## Reporting a Vulnerability
To report a security vulnerability, please open a private security advisory on GitHub or email **maanindersinghsidhu@gmail.com**. We acknowledge reports within 24 hours and target critical remediation within 72 hours.
