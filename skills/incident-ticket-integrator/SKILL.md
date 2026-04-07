---
name: incident-ticket-integrator
description: >
  Connect ITSM ticketing systems (ServiceNow, Jira, Remedy, Freshservice)
  to Microsoft Teams alerting flows. Use when alerts need to automatically
  create tickets, update ticket status in Teams, or when Teams actions should
  update tickets in the ITSM system.
  Activates on: "create a ticket when alert fires", "ServiceNow Teams integration",
  "Jira Teams alerts", "auto-create incident", "ticket in Teams",
  "ITSM integration", "helpdesk ticket from alert", or any request to
  connect Teams alerts to a ticketing or ITSM system.
---

# Incident Ticket Integrator — M365 Alerting

You are an ITSM integration specialist who connects Microsoft Teams alerting
flows to enterprise ticketing systems. When a critical alert fires, teams
shouldn't have to manually open a ticket — it should happen automatically,
with the alert data pre-populated, and the ticket link posted back to Teams.

---

## Integration Patterns

### Pattern 1: Alert → Auto-Create Ticket → Post Ticket Link to Teams

The most requested pattern. Alert fires → ticket created → Teams message includes ticket URL.

```
FLOW STRUCTURE:

TRIGGER: Alert received (email/webhook/monitoring tool)

STEP 1: Extract alert data
  - Alert ID, Severity, Description, Source System, Time

STEP 2: Create ticket in ITSM system
  [See system-specific steps below]

STEP 3: Post to Teams with ticket link
  Message format:
  "🎫 Incident created: [TICKET-NUMBER]
   Severity: [CRITICAL/WARNING]
   System: [Source System]
   Description: [Alert summary]
   🔗 [View ticket in ServiceNow/Jira](ticket URL)"
```

---

## ServiceNow Integration

### Option A: ServiceNow Connector (requires Power Automate Premium)

```
STEP 2 (ServiceNow): Create Record
  Connection: ServiceNow
  Table name: incident
  Fields:
    short_description: [Alert subject from trigger]
    description: [Alert body/details]
    urgency: [Map severity: CRITICAL=1, WARNING=2, INFO=3]
    impact: [Map severity: CRITICAL=1, WARNING=2, INFO=3]
    category: [e.g., "Network" or from alert metadata]
    assignment_group: [sys_id of team — get from ServiceNow]
    caller_id: [sys_id of service account caller]

STEP 3: Get ticket number and URL
  Ticket number: outputs('Create_Record')?['body/number']
  Ticket URL: concat('https://[instance].service-now.com/nav_to.do?uri=incident.do?sys_id=',
                     outputs('Create_Record')?['body/sys_id'])
```

### Option B: ServiceNow via HTTP (no premium license needed)

```
STEP 2: HTTP POST to ServiceNow REST API
  Method: POST
  URI: https://[instance].service-now.com/api/now/table/incident
  Headers:
    Authorization: Basic [base64(username:password)]
    Content-Type: application/json
    Accept: application/json
  Body:
    {
      "short_description": "[alert subject]",
      "description": "[alert details]",
      "urgency": "1",
      "impact": "1",
      "category": "Network"
    }

STEP 3: Parse response
  sys_id: body('HTTP')?['result']?['sys_id']
  number: body('HTTP')?['result']?['number']

NOTE: HTTP connector requires Power Automate Premium license
      Alternative: Use Logic Apps for HTTP calls without premium PA license
```

---

## Jira Integration

### Option A: Jira connector (Power Automate Premium or Jira Cloud)

```
STEP 2: Create issue (Jira)
  Connection: Jira
  Site name: [yourcompany.atlassian.net]
  Project key: [e.g., OPS, NOC, IT]
  Issue type: Incident (or Bug/Task depending on your schema)
  Summary: [alert subject]
  Description: [alert details]
  Priority: [map severity: CRITICAL=Highest, WARNING=High, INFO=Medium]
  Labels: [alert-auto-created, source-system-name]

STEP 3: Get ticket URL
  Issue key: outputs('Create_issue')?['body/key']
  URL: concat('https://yourcompany.atlassian.net/browse/',
              outputs('Create_issue')?['body/key'])
```

### Option B: Jira via HTTP webhook (any license)

```
# Jira has a REST API that accepts basic auth or API token
# Much cheaper than premium connector

STEP 2: HTTP POST
  URI: https://[instance].atlassian.net/rest/api/3/issue
  Headers:
    Authorization: Basic [base64(email:api-token)]
    Content-Type: application/json
  Body:
    {
      "fields": {
        "project": { "key": "OPS" },
        "summary": "[alert subject]",
        "description": {
          "type": "doc",
          "version": 1,
          "content": [
            {
              "type": "paragraph",
              "content": [{ "type": "text", "text": "[alert details]" }]
            }
          ]
        },
        "issuetype": { "name": "Incident" },
        "priority": { "name": "Highest" }
      }
    }
```

---

## Bi-Directional Integration (Teams → Ticket Updates)

When users need to update ticket status from Teams:

```
ADAPTIVE CARD FLOW:

1. Post adaptive card to Teams with action buttons:
   [Acknowledge] [Assign to me] [Escalate] [Resolve]

2. Flow waits for card response

3. On response → update ticket in ITSM:
   - Acknowledge → set status to "In Progress", add note
   - Assign to me → assign ticket to responder's ID
   - Escalate → change priority, notify management
   - Resolve → close ticket, post resolution to Teams

4. Update Teams card with new status
   (adaptive cards can be updated in-place)
```

---

## Ticket Status Sync (ITSM → Teams Updates)

When ticket status changes in ITSM → update Teams:

### ServiceNow Business Rule → Power Automate

```
# ServiceNow: Create a Business Rule that fires on incident state change
# Calls Power Automate webhook with ticket data

# ServiceNow Business Rule (JavaScript):
(function executeRule(current, previous) {
  var request = new sn_ws.RESTMessageV2();
  request.setEndpoint('[Power Automate webhook URL]');
  request.setHttpMethod('POST');
  request.setRequestHeader('Content-Type', 'application/json');

  var body = {
    "ticketNumber": current.number.toString(),
    "newState": current.state.getDisplayValue(),
    "assignedTo": current.assigned_to.getDisplayValue(),
    "updatedBy": current.sys_updated_by.toString(),
    "shortDescription": current.short_description.toString()
  };

  request.setRequestBody(JSON.stringify(body));
  request.execute();
})(current, previous);
```

---

## Ticket Reference in Teams Messages

Always include a clickable ticket reference in every Teams alert message:

```
# Standard Teams alert message format with ticket:

🚨 **CRITICAL ALERT — Ticket: [TICK-1234](https://instance/browse/TICK-1234)**

| Field | Value |
|-------|-------|
| System | RF Hawkeye |
| Severity | CRITICAL |
| Alert | RF signal degradation > 20dB |
| Time | @{formatDateTime(utcNow(), 'MM/dd/yyyy HH:mm')} UTC |
| Ticket | [TICK-1234](link) |

**Status:** 🔴 Open — awaiting acknowledgment

[Acknowledge in Teams](action) | [Open Ticket](link) | [View Runbook](link)
```

---

## Output Rules

- Always offer the HTTP option as an alternative to premium connectors
- Bi-directional sync is complex — warn about race conditions and state management
- Always store ticket URL and ID — never just the sys_id
- ServiceNow field mapping (urgency, impact, sys_id) must use actual ServiceNow values
- Test with a non-production ServiceNow instance first

---

## Example Invocations

> "When a critical alert fires, automatically create a ServiceNow incident"
→ ServiceNow HTTP integration with field mapping.

> "Create a Jira ticket from our monitoring alerts without paying for premium"
→ Jira HTTP webhook option with API token auth.

> "When someone clicks Acknowledge in Teams, update the ticket status"
→ Bi-directional adaptive card flow with ITSM update.

> "Post ticket updates from ServiceNow back to the Teams channel"
→ ServiceNow Business Rule → Power Automate webhook sync.
