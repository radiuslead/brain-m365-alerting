# Brain: M365 Alerting — AI Skills for Power Platform & Teams Admins

**The AI brain for migrating Office 365 connectors before April 2026.**

8 skills built for M365 administrators and Power Platform developers who need to
migrate Office 365 connector-based alerting to Power Automate Workflows — and
build production-grade alerting systems that don't break when someone leaves.

Built from real enterprise experience solving the exact problems organizations
face: shared mailboxes nobody watches, webhooks pointing to dead URLs, flows
owned by people who left, and alerts that silently stop working.

---

## The Urgent Context

Microsoft is retiring Office 365 Connectors in Teams — final deadline **April 30, 2026**.
Every organization using connector-based alerting (incoming webhooks, email connectors,
third-party service connectors) needs to migrate to Power Automate Workflows.

This brain pack makes that migration fast, structured, and audit-ready.

---

## Install

```bash
# Add the marketplace (one time)
/plugin marketplace add radiuslead/brain-m365-alerting

# Install all 8 skills
/plugin install brain-m365-alerting

# Or install a single skill
/plugin install shared-mailbox-bridge@brain-m365-alerting
```

---

## What's Inside

| Skill | What it does |
|-------|-------------|
| `connector-migration-analyzer` | Audit all O365 connectors → priority matrix → phased migration roadmap |
| `shared-mailbox-bridge` | Build email → Teams flows: basic, filtered, severity-routed, adaptive card with actions |
| `power-automate-flow-builder` | Step-by-step guides for 5 core alerting flow patterns |
| `teams-webhook-configurator` | Replace dead webhook connectors: new URL, payload migration, source system update |
| `alert-routing-designer` | Design severity routing, business hours logic, @mention strategy, noise reduction |
| `compliance-checker` | Audit flows for service account ownership, DLP, hardcoded credentials, IT audit readiness |
| `incident-ticket-integrator` | Auto-create ServiceNow/Jira tickets from alerts, bi-directional Teams ↔ ITSM sync |
| `flow-documentation-writer` | Technical specs, ITSM change requests, support runbooks, knowledge base articles |

---

## The Problem This Solves

A monitoring system (RF Hawkeye, SCADA, Nagios, Azure Monitor) sends alerts to
a shared mailbox. Nobody watches the mailbox in real time. Critical alerts sit
unread. Incidents escalate. Someone eventually builds a Power Automate flow to
forward alerts to Teams — but it breaks when that person leaves the company.

This brain pack covers the full lifecycle: discover → migrate → route → govern → document.

---

## Example: Shared Mailbox Bridge

```
"We have an RF Hawkeye monitoring system sending alerts to
DIEL-RFHawkeyeNotifications@company.com — build me the Power Automate flow"
```

Claude outputs:
- Complete flow steps (trigger, filter, condition, Teams post, mark as read)
- PowerShell to grant service account mailbox access
- Severity-based routing if subject contains CRITICAL/WARNING
- Error handling branch for silent failure prevention
- Test procedure to validate end-to-end

---

## Example: Connector Migration

```
"We got an Action Required message about our Teams connectors — what do we do?"
```

Claude outputs:
- Explanation of the retirement timeline and April 2026 deadline
- PowerShell to discover all connectors across all teams
- Inventory template for every connector found
- Priority matrix (Critical/Important/Low) based on business impact
- Phase 1/2/3 migration roadmap with effort estimates
- License cost assessment (which flows need Power Automate Premium)

---

## Example: Compliance Audit

```
"Our IT audit requires us to document and review all automation workflows"
```

Claude outputs:
- Full security audit checklist (ownership, credentials, DLP, error handling)
- Service account setup PowerShell (complete, runnable)
- DLP policy recommendations for Power Platform
- Microsoft 365 compliance audit log export query
- Evidence documentation for the auditor

---

## Who This Is For

- M365 administrators managing Teams and Power Platform environments
- Power Platform developers building enterprise alerting systems
- IT consultants/MSPs doing connector migration projects for clients
- NOC/operations teams who need structured alert routing
- IT managers preparing for compliance audits
- Anyone who built "that Power Automate flow" and needs to document it properly

---

## Pricing & Access

| Option | Price | What you get |
|--------|-------|-------------|
| Brain pack (self-install) | $497 one-time | All 8 skills, GitHub access |
| DFY Setup + Migration | $2,500 per org | We audit connectors, build replacement flows, document everything |
| Subscription | $99/month | Hosted + updated as Microsoft changes the platform |

**Get access → [partnerships@radiuslead.com](mailto:partnerships@radiuslead.com)**

---

## Built From Real Experience

This brain pack was built from hands-on experience solving the exact ticket that
inspired it — routing RF Hawkeye monitoring alerts from an unwatched shared mailbox
to a Teams channel using Power Automate when the organization had no permanent solution.

The patterns here are production-tested, not theoretical.

---

## Requirements

- [Claude Code](https://code.claude.com) — $20/month (Claude Pro)
- M365 admin or Power Platform developer access in your tenant
- Power Automate license (standard flows free with M365; premium flows ~$15/user/month)

---

## Built by AgentBrains

**GitHub:** [radiuslead](https://github.com/radiuslead)
**Contact:** partnerships@radiuslead.com
**Updates:** Quarterly — updated as Microsoft evolves Power Automate and Teams Workflows

---

## License

MIT — use freely, attribution appreciated.
