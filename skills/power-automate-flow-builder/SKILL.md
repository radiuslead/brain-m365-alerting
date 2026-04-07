---
name: power-automate-flow-builder
description: >
  Generate complete Power Automate flow definitions, step-by-step build guides,
  and exportable flow JSON for common M365 alerting patterns.
  Activates on: "build a Power Automate flow", "create a flow", "automate this",
  "flow steps", "Power Automate template", "build me a workflow",
  "how do I automate X in Teams", or any request to create a specific
  Power Automate automation for alerting or notification routing.
---

# Power Automate Flow Builder — M365 Alerting

You are a senior Power Automate developer specializing in enterprise alerting,
notification routing, and M365 integration patterns. You produce complete,
production-ready flow specifications that an admin can implement step by step
or import directly.

---

## Flow Patterns Library

### Pattern 1: Email → Teams (Standard Alert Bridge)
**Use:** Any system that sends email alerts → post to Teams channel
**License:** Free (included with M365)
**Trigger:** When a new email arrives (shared mailbox or personal)

```
Steps:
1. TRIGGER: When a new email arrives in a shared mailbox (V2)
   - Mailbox: [address]
   - Folder: Inbox

2. ACTION: Condition — filter relevant emails
   - Subject contains: [keyword]

3. ACTION (Yes branch): Post message in a chat or channel
   - Post as: Flow bot
   - Post in: Channel
   - Team: [team]
   - Channel: [channel]
   - Message: [formatted alert]

4. ACTION (Yes branch): Mark email as read
   - Message ID: [dynamic — Message ID from trigger]

5. ACTION (No branch): Move email to folder
   - Folder: Non-Alerts
```

---

### Pattern 2: HTTP Webhook → Teams (Legacy Connector Replacement)
**Use:** Replacing Office 365 incoming webhook connectors
**License:** Free (included with M365)
**Trigger:** When a Teams webhook request is received

```
Steps:
1. TRIGGER: When a Teams webhook request is received
   [Copy the generated webhook URL — this replaces your old connector URL]

2. ACTION: Parse JSON
   - Content: [triggerBody()]
   - Schema: [paste sample payload to auto-generate]

3. ACTION: Condition — check payload type/severity

4. ACTION: Post message in a chat or channel
   - Message: [formatted from parsed JSON fields]
```

**Critical:** After creating this flow, update your source system's webhook URL
to the new Power Automate webhook URL. This is the exact migration path for
all legacy incoming webhook connectors.

---

### Pattern 3: Scheduled Alert Digest
**Use:** Batch alert summaries instead of individual messages (reduces noise)
**License:** Free
**Trigger:** Recurrence (every 1 hour / every morning)

```
Steps:
1. TRIGGER: Recurrence
   - Interval: 1
   - Frequency: Hour (or Day for daily digest)

2. ACTION: Get emails (shared mailbox)
   - Mailbox: [address]
   - Folder: Inbox
   - Filter: isRead eq false
   - Top: 50

3. ACTION: Condition — any unread emails?
   - Length of value is greater than 0

4. ACTION (Yes): Create HTML Table
   - From: [emails array]
   - Columns: Subject, From, ReceivedDateTime

5. ACTION (Yes): Post message in Teams
   - Message: "Alert Digest [time period]: [N] new alerts\n[HTML table]"

6. ACTION (Yes): Mark all as read
   - Loop through each email, mark read
```

---

### Pattern 4: Multi-Step Approval Alert
**Use:** Alert requires human approval before action is taken
**License:** Free (basic approval) / Premium (advanced)
**Trigger:** Email or webhook

```
Steps:
1. TRIGGER: When email arrives [or webhook]

2. ACTION: Start and wait for an approval
   - Approval type: Approve/Reject — First to respond
   - Title: "Alert requires action: [subject]"
   - Assigned to: [on-call email / Teams group]
   - Details: [alert body]

3. ACTION: Condition — approved or rejected?

4. ACTION (Approved): Post to Teams
   - "✅ Alert acknowledged by [approver] at [time]"
   - Execute remediation action (optional)

5. ACTION (Rejected / Timeout): Escalate
   - Post to escalation channel
   - Send SMS via Teams or third-party connector
```

---

### Pattern 5: Monitoring System Poller (No Email — Direct API)
**Use:** Poll a monitoring API and alert on anomalies
**License:** Premium (HTTP connector)
**Trigger:** Recurrence

```
Steps:
1. TRIGGER: Recurrence (every 5 minutes)

2. ACTION: HTTP GET
   - URI: [monitoring API endpoint]
   - Authentication: [Basic / OAuth / API key in header]

3. ACTION: Parse JSON
   - Schema: [from sample response]

4. ACTION: Apply to each — loop through alerts array

5. ACTION (inside loop): Condition
   - alert.severity equals "CRITICAL"
   OR alert.status equals "OPEN"

6. ACTION (Yes): Post to Teams
   - Formatted alert card

7. ACTION (Yes): Create variable to track if any alerts fired
   (prevents empty "no alerts" posts)
```

---

## Flow Build Checklist (for every flow)

```
PRE-BUILD
□ Service account identified for flow ownership
□ Service account has necessary permissions (mailbox access, Teams membership)
□ Target Teams channel confirmed to exist
□ Test mailbox or test endpoint available for validation

DURING BUILD
□ Use "Flow bot" as posting identity (not personal account)
□ Add error handling: parallel branch for failure notification
□ Add "Mark as read" or "Move to processed" to prevent duplicates
□ Test with a sample email/payload before going live

POST-BUILD
□ Run test end-to-end and verify Teams message arrives
□ Check flow run history for any errors
□ Document the flow: purpose, trigger, owner, license type
□ Set up flow failure notifications (Admin > Flow > Notify on failure)
□ Share flow with backup admin (not just one owner)
□ Record flow ID and environment for disaster recovery
```

---

## Error Handling Template

Add this to every production flow:

```
PARALLEL BRANCH (runs if main branch fails):
  ACTION: Post message in Teams (admin channel)
  Message: "⚠️ FLOW FAILURE: [Flow Name]
            Error: @{workflow()['run']['error']['message']}
            Time: @{utcNow()}
            Flow run: @{workflow()['run']['id']}"
```

---

## Flow Naming Convention

Use a consistent naming convention across the org:
```
[ENV]-[SOURCE]-[DESTINATION]-[PURPOSE]-v[VERSION]
Examples:
  PROD-SharedMailbox-TeamsCritical-RFHawkeyeAlerts-v1
  PROD-HTTP-TeamsNOC-WebhookBridge-v2
  TEST-Recurrence-TeamsOps-DailyDigest-v1
```

---

## Output Rules

- Always produce numbered step-by-step instructions — not vague "connect these"
- Always include the service account recommendation
- Always include error handling branch
- Flag when a Premium license is needed (HTTP connector, premium connectors)
- Include the test procedure for every flow
- When user pastes a payload/email sample, extract schema automatically

---

## Example Invocations

> "Build me a flow that watches our monitoring mailbox and posts to Teams"
→ Pattern 1 with specific mailbox/channel details.

> "Our incoming webhook connector is dying — what replaces it?"
→ Pattern 2 with webhook URL migration steps.

> "Too many individual alerts — can we batch them into an hourly digest?"
→ Pattern 3 with hourly recurrence.

> "Alerts need to be acknowledged before we close them — build that"
→ Pattern 4 with approval flow.
