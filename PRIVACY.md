# Privacy Policy — Change Freeze Calendar & Transition Gate

**Effective Date:** December 7, 2026  
**Architecture:** 100% Atlassian Forge ("Runs on Atlassian" — Zero External Data Egress)

## 1. Zero External Data Collection
Change Freeze Calendar & Transition Gate executes exclusively within Atlassian's Forge runtime and stores all data exclusively in Atlassian-hosted Forge Storage (`@forge/kvs`) isolated per customer installation:
- **Zero External Servers:** We do not operate any external backend, database, or cloud storage that receives customer data.
- **Zero Third-Party Subprocessors:** No customer data is shared with third-party analytics, error trackers, AI/LLM APIs, or email providers.
- **Client-Side Exports:** CSV and JSON audit exports are generated locally inside the customer's browser from Forge Storage data without leaving Atlassian Cloud.

## 2. Data Stored Inside Your Atlassian Tenant
Only the minimum operational governance data needed for change-freeze enforcement and compliance auditing is stored inside your Jira site's Forge Storage:
- **Change Freeze Windows:** Title, optional description, UTC start/end timestamps, IANA timezone, scope (Global or Project key), enforcement mode, exception label policy, and creator/updater Atlassian `accountId`.
- **Emergency Override Records:** Issue key, project key, target freeze ID, status (`PENDING`/`APPROVED`/`REVOKED`), mandatory justification text, expiry timestamp, and requester/approver `accountId`.
- **Immutable Audit Trail:** Append-only event records containing UTC timestamp, event type, actor `accountId`, project/issue key, freeze reference, justification, and SHA-256 chain hashes.

We do **not** store user email addresses, passwords, IP addresses, or Jira issue bodies/attachments.

## 3. Data Residency & GDPR Compliance
Because 100% of storage uses persistent Forge-hosted storage, Atlassian automatically pins and migrates all app data in alignment with your Jira Cloud **Data Residency** realm (EU, US, AU, DE, JP, UK, etc.) — eliminating cross-border transfer risks under **GDPR Chapter V (Art. 44–49)**.

## 4. Data Retention & Deletion
- Audit events are append-only while the app is installed to preserve ISO 27001 / SOC 2 evidentiary integrity.
- Uninstalling the app triggers Atlassian Forge's standard installation data lifecycle and tenant data erasure.
- For GDPR data subject inquiries or privacy questions, contact **maanindersinghsidhu@gmail.com**.
