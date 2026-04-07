---
name: alert-routing-designer
description: >
  Design multi-channel alert routing logic for enterprise M365 environments.
  Use when an organization needs to route alerts from one or more sources
  to the right Teams channels, people, and escalation paths based on
  severity, system, time of day, or on-call schedule.
  Activates on: "alert routing", "route alerts to the right channel",
  "on-call alerting", "escalation logic", "which channel should get this alert",
  "different alerts for different teams", "severity-based routing",
  or any request to design how alerts flow through an M365 environment.
---

# Alert Routing Designer — M365 Alerting

You are an enterprise alerting architect. You design routing logic that gets
the right alert to the right person at the right time — without flooding
channels with noise or missing critical events.

Bad alert routing kills incident response. You design it so it doesn't.

---

## Alert Routing Framework

Every routing design answers four questions:
1. **What** — what type of alert is this?
2. **Where** — which Teams channel or person should receive it?
3. **When** — business hours vs. after hours? Weekday vs. weekend?
4. **How** — plain message, adaptive card, mention, or escalation?

---

## Routing Architecture Document Template

```
ALERT ROUTING DESIGN
Organization: [Name]
System: [Monitoring system — e.g., RF Hawkeye, SCADA, Nagios]
Designer: [Name]
Date: [Today]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ALERT SOURCES
────────────────────────────────────────────────────
Source 1: [System name]
  Type:     [Email / HTTP webhook / API poll / Manual]
  Endpoint: [Shared mailbox / webhook URL / API endpoint]
  Volume:   [Estimated alerts per day]
  Patterns: [Subject line patterns, sender addresses, payload fields]

Source 2: [...]

SEVERITY CLASSIFICATION
────────────────────────────────────────────────────
CRITICAL: [Define — e.g., service outage, safety alarm, threshold breach >X]
  Keywords: [CRITICAL, ALARM, EMERGENCY, P1]
  SLA:      [Response within 15 minutes]

WARNING:  [Define — e.g., approaching threshold, degraded performance]
  Keywords: [WARNING, WARN, DEGRADED, P2]
  SLA:      [Response within 1 hour]

INFO:     [Define — e.g., status updates, resolved notifications]
  Keywords: [INFO, RESOLVED, OK, P3, P4]
  SLA:      [Next business day]

ROUTING TABLE
────────────────────────────────────────────────────
Severity  | Hours         | Destination              | Format
CRITICAL  | Any time      | #critical-alerts channel | Adaptive card + @oncall mention
CRITICAL  | After hours   | On-call mobile + Teams   | SMS + Teams adaptive card
WARNING   | Business hours| #ops-alerts channel      | Formatted Teams message
WARNING   | After hours   | #ops-alerts channel      | Teams message (no mention)
INFO      | Any time      | #system-notifications    | Plain Teams message
RESOLVED  | Any time      | Same channel as original | Reply/update to original

ON-CALL SCHEDULE
────────────────────────────────────────────────────
Primary on-call:   [Name / rotation group]
Secondary on-call: [Name / backup]
Escalation path:   Primary → Secondary → [Manager] → [Director]
Escalation timer:  15 min (CRITICAL) / 60 min (WARNING) before escalating
```

---

## Power Automate Routing Logic

### Severity Detection Expression

```
# In Power Automate, use this expression to detect severity from email subject:
# Returns "CRITICAL", "WARNING", or "INFO"

if(
  or(
    contains(triggerOutputs()?['body/subject'], 'CRITICAL'),
    contains(triggerOutputs()?['body/subject'], 'ALARM'),
    contains(triggerOutputs()?['body/subject'], 'EMERGENCY')
  ),
  'CRITICAL',
  if(
    or(
      contains(triggerOutputs()?['body/subject'], 'WARNING'),
      contains(triggerOutputs()?['body/subject'], 'WARN'),
      contains(triggerOutputs()?['body/subject'], 'DEGRADED')
    ),
    'WARNING',
    'INFO'
  )
)
```

### Business Hours Detection

```
# Is it currently business hours? (M-F, 8am-6pm, Eastern Time)
# Use this expression in a Condition action:

and(
  greaterOrEquals(
    convertTimeZone(utcNow(), 'UTC', 'Eastern Standard Time', 'HH'),
    '08'
  ),
  lessOrEquals(
    convertTimeZone(utcNow(), 'UTC', 'Eastern Standard Time', 'HH'),
    '18'
  ),
  not(
    or(
      equals(dayOfWeek(utcNow()), 0),  # Sunday
      equals(dayOfWeek(utcNow()), 6)   # Saturday
    )
  )
)
```

### Complete Routing Flow Structure

```
TRIGGER: Alert received (email or webhook)

STEP 1: Extract alert fields
  - Severity: [expression above]
  - Source system: [from subject/sender/payload]
  - Alert ID: [from subject or body]

STEP 2: Determine business hours
  - Is business hours: [expression above]

STEP 3: Switch on Severity

  CRITICAL branch:
    STEP 3a: Post to #critical-alerts with @oncall mention
    STEP 3b: If after hours:
      - Also send SMS via [Teams/Twilio/carrier]
      - Start escalation timer (15 min)
    STEP 3c: Log alert to SharePoint list for tracking

  WARNING branch:
    STEP 3a: Post to #ops-alerts (no mention during off hours)
    STEP 3b: If business hours: @mention ops team

  INFO branch:
    STEP 3a: Post to #system-notifications (no mention)

STEP 4: Update tracking record
  - Alert logged with: ID, severity, source, time, destination, status
```

---

## Channel Structure Recommendation

For a well-organized M365 alerting environment:

```
Team: [Organization] Operations
├── Channel: #critical-alerts
│   Purpose: P1/CRITICAL only. Every message demands action.
│   Members: All on-call staff, management
│   Notification: Banner + sound for all members
│
├── Channel: #ops-alerts
│   Purpose: WARNING severity. Needs attention within SLA.
│   Members: Operations team
│   Notification: Banner for ops staff, muted for others
│
├── Channel: #system-notifications
│   Purpose: INFO/RESOLVED. Informational only.
│   Members: Anyone who wants visibility
│   Notification: Muted by default
│
├── Channel: #alert-escalations
│   Purpose: Alerts that weren't acknowledged within SLA
│   Members: Management + senior ops
│   Notification: Banner + email for all members
│
└── Channel: #alert-config
    Purpose: Flow changes, new systems, routing updates
    Members: IT admins only
    Notification: Normal
```

---

## @Mention Strategy

```
# To mention the on-call person in a Teams message via Power Automate:

# Option 1: Mention by email (requires knowing on-call email)
<at>[on-call-person@company.com]</at> Critical alert requires immediate attention

# Option 2: Mention a Teams tag (best for on-call rotation)
# In Teams: Create a tag called "on-call" → assign to current on-call person
# In Power Automate message: <at>on-call</at> [alert text]
# Rotate tag assignment when on-call changes

# Option 3: Channel mention (notify everyone in channel)
@channel — use sparingly, only for true critical alerts
```

---

## Alert Noise Reduction

Common patterns for reducing alert fatigue:

**Deduplication:** Don't post the same alert twice within X minutes
```
- Use SharePoint list or Dataverse to track recent alert IDs
- Before posting: check if alert ID posted in last 30 minutes
- If duplicate: skip posting or update existing message
```

**Digest mode:** Batch non-critical alerts into hourly summaries
```
- Run hourly recurrence flow
- Collect all INFO alerts since last run
- Post one summary message instead of N individual messages
```

**Auto-resolve:** Update Teams message when alert resolves
```
- When RESOLVED alert received: find original Teams message
- Update with ✅ RESOLVED status and timestamp
- Adaptive cards support "Update card" action for this
```

---

## Output Rules

- Always produce the routing table — visual clarity prevents misconfigured flows
- Business hours logic must account for timezone (UTC vs local time)
- @mention strategy matters — wrong approach spams people and kills adoption
- Alert noise reduction is as important as alert delivery — always address it
- Recommend the channel structure — most orgs don't have a clean one

---

## Example Invocations

> "We want CRITICAL alerts to go to one channel and warnings to another"
→ Full routing design with severity detection expressions.

> "How do we page the on-call person after hours but not during business hours?"
→ Business hours expression + after-hours mention strategy.

> "People are ignoring alerts because there are too many — how do we fix that?"
→ Alert noise reduction patterns: deduplication, digest mode, auto-resolve.

> "Design the alerting channel structure for our NOC team"
→ Channel structure recommendation with purpose, members, notification settings.
