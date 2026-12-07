# Change Freeze Calendar & Transition Gate for Jira & JSM

[![CI](https://github.com/maansinghsidhu/change-freeze-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/maansinghsidhu/change-freeze-gate/actions/workflows/ci.yml)

Production-grade, **100% Runs on Atlassian (Zero-Egress)** Atlassian Forge app providing deterministic Change Freeze workflow gating, interactive Global & Project Freeze Calendars, CAB emergency override workflows, and tamper-evident **ISO 27001 (A.8.32) / SOC 2 (CC8.1)** audit trails for Jira and Jira Service Management (JSM).

## Architecture Overview

- **Zero External Egress:** `manifest.yml` declares zero external network fetch domains. All compute, UI assets, and storage run inside Atlassian Forge and inherit customer Data Residency automatically.
- **Forge Modules:**
  - `jira:workflowValidator` (`change-freeze-transition-gate`) — Deterministic, fail-closed server-side transition blocker.
  - `jira:adminPage` (`change-freeze-admin-page`) — Global Change Freeze Calendar, List Manager, Holiday/Quarter-End Templates, Emergency Override Queue, and Immutable Audit Trail & CSV/JSON Export.
  - `jira:projectPage` (`change-freeze-project-page`) — Project-scoped Change Freeze Calendar & Manager showing Global + Project freezes.
  - `jira:issuePanel` (`change-freeze-issue-panel`) — Live issue freeze status banner, active/upcoming windows, Emergency Override request/approval/revocation, and issue-specific gate history.
- **Storage (`@forge/kvs` Custom Entities):** `freeze_window`, `override_record`, and append-only `audit_event` (linked by a SHA-256 hash chain).
- **Least-Privilege Scopes:** `storage:app`, `read:jira-work`, `read:jira-user`.

## Local Development & Verification

```bash
# Install backend & Custom UI dependencies
npm install
npm --prefix static/ui install

# Build Custom UI & typecheck backend
npm run build

# Lint, run unit & integration tests with coverage
npm run lint
npm test
npm run test:coverage

# Validate Forge manifest & Runs-on-Atlassian eligibility
forge lint
forge eligibility
```

## Deploying & Installing to Jira Cloud

```bash
forge register   # First time only
npm run build
forge lint
forge deploy
forge install --product jira --site <your-site>.atlassian.net
```

### Attaching the Workflow Transition Gate
1. In a **Company-Managed** Jira or JSM project, open **Project Settings → Workflows** and edit the target workflow.
2. Select the transition to protect (e.g., *In Progress → Done*, *Approve*, or *Deploy*).
3. Open **Validators → Add validator → Change Freeze Transition Gate** and publish the workflow.
4. *(Note: Atlassian Cloud restricts custom Forge workflow validators to Company-Managed workflows; Team-Managed projects still receive live visibility and advisory alerts via the Issue Panel.)*

## Security, Privacy & Compliance Documentation
- [SECURITY.md](./SECURITY.md) — RBAC model, fail-closed validator, CSV formula-injection neutralization, PII-free logging
- [PRIVACY.md](./PRIVACY.md) — Zero-egress Runs-on-Atlassian data handling & GDPR Data Residency
- [COMPLIANCE.md](./COMPLIANCE.md) — ISO/IEC 27001 A.8.32, SOC 2 CC8.1, and GDPR control mapping
- [docs/MARKETPLACE_LISTING.md](./docs/MARKETPLACE_LISTING.md) — OpenSearch & Rovo Advisor listing copy
