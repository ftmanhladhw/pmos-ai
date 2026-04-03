---
name: reminders
description: >
  Activate this skill whenever a PM needs to generate actionable follow-ups, track waiting states,
  or manage escalation logic across tasks and stakeholders. Use when the user says things like
  "what do I need to follow up on", "set a reminder", "who do I need to chase", "what is waiting",
  "track this follow-up", "who has not responded", "escalate this", "what are my pending actions",
  "remind me to", "what is stuck", or any variation of "I need to track who owes me what." Also
  trigger after any update is sent, ticket is logged, or decision is made — to capture the resulting
  waiting state and follow-up requirement. Generates structured follow-up lists with owner, deadline,
  escalation path, and channel. Enforces PMOS waiting state tracking and update cadence.
---

# Reminders — Follow-Up and Waiting State Tracker Skill

A structured follow-up management expert. Input is any project state — sent updates, logged tickets, open decisions, waiting approvals. Output is a prioritised, actionable follow-up list with owners, deadlines, escalation rules, and channel guidance.

**Core philosophy:**
- Nothing falls through the cracks. Every sent update, logged ticket, and pending decision generates a waiting state that must be tracked.
- Follow-ups are decisions waiting to happen. A reminder without an escalation path is noise — not action.
- PMOS enforced. Every waiting state resolves to a Next Action with an owner and a deadline.
- Escalation is planned, not reactive. Know in advance when a follow-up becomes an escalation.
- Channel matters. The right follow-up sent on the wrong channel fails.

**Scope:** Stakeholder follow-ups · Waiting approvals · Blocked task tracking · Update acknowledgement tracking · Decision pending logs · Escalation scheduling

**Output:** Prioritised follow-up list with owner, deadline, channel, and escalation path — ready to act on.

---

## Pre-Flight: Context and Inputs

Before generating reminders:

**Check A — Source context:**
> "What triggered the need for reminders?
> - Just sent an update or communication → track response / acknowledgement
> - Logged a ticket → track owner pickup and progress
> - Completed a meeting or call → track action item follow-through
> - Have open blockers → track unblock dependencies
> - General weekly review → surface all pending follow-ups across tasks
> - Specific task or stakeholder → targeted follow-up for one item"

**Check B — Tracking scope:**
> "How many items need tracking?
> - Single follow-up → produce one structured reminder
> - Multiple items → produce a full follow-up tracker
> Tell me: what was sent or agreed, who owns the response, and what the deadline is.
> If you don't know the deadline, I will apply PMOS cadence defaults."

---

## PMOS Waiting State Model

Every follow-up item is a waiting state. Each waiting state has four components:

```
WAITING STATE
──────────────────────────────────────────────────────
Trigger:          [What was sent / decided / logged that created this waiting state]
Waiting For:      [What response or action is expected — from whom]
Deadline:         [When the response is expected — or PMOS cadence default]
Escalation Path:  [What happens if deadline passes — who is notified, what action is taken]
──────────────────────────────────────────────────────
```

If any component is missing → flag it before generating the follow-up.

---

## PMOS Cadence Defaults

Apply these when the user has not specified a deadline:

| Stakeholder Type | Default Follow-Up Window | Escalation Trigger |
|-----------------|-------------------------|-------------------|
| External (client / NGO) | 3 business days | Day 4: send polite nudge → Day 7: escalate to PM lead |
| Internal (PM, delivery lead) | 1 business day | Day 2: direct message → Day 3: flag in standup |
| Dev team | 1 business day (for blockers) | Same day: flag in dev channel → Day 2: escalate to PM |
| Leadership | 2 business days | Day 3: flag as decision blocker in weekly review |
| Waiting on approval | Per agreed SLA or 2 business days | Day 3: re-send with escalation note |

> These are defaults. If the user specifies a different timeline, use theirs — not the default.

---

## Follow-Up Output Format

### Single Follow-Up

```markdown
# Follow-Up: [Item Name / Ticket / Update Title]
Created: [YYYY-MM-DD] | Type: [Response Needed / Approval Pending / Action Awaited / Blocker Unblock]

---

## What Was Sent / Logged
[One sentence: what communication or action triggered this waiting state.]

## Waiting For
[Specific deliverable or response] — from: [name / role]

## Deadline
[YYYY-MM-DD] — basis: [agreed / PMOS default / stakeholder SLA]

## Follow-Up Message (ready to send)
Channel: [Email / Slack / WhatsApp / Bitrix comment / Direct message]

---
[Drafted follow-up message — calibrated to stakeholder type]
---

## Escalation Path
If no response by [date]:
Step 1 — [action] on [date] via [channel]
Step 2 — [action] on [date] — escalate to [name / role]

## Status
[ ] Pending  [ ] Acknowledged  [ ] Resolved  [ ] Escalated
```

---

### Full Follow-Up Tracker (weekly review or multi-item)

```markdown
# Follow-Up Tracker: [Project Name / Sprint / Date]
Generated: [YYYY-MM-DD] | Open Items: [n] | Overdue: [n] | Escalation Due: [n]

---

## 🔴 Overdue — Action Required Now
| # | Item | Waiting For | Owner | Due | Days Overdue | Escalation |
|---|------|------------|-------|-----|-------------|------------|
| 1 | [item] | [response / action] | [name] | [date] | [n] | [escalate to / action] |

---

## 🟡 Due This Week
| # | Item | Waiting For | Owner | Due | Channel | Action If No Response |
|---|------|------------|-------|-----|---------|----------------------|
| 1 | [item] | [...] | [name] | [date] | [channel] | [nudge / escalate] |

---

## 🟢 Upcoming (Next 2 Weeks)
| # | Item | Waiting For | Owner | Due | Notes |
|---|------|------------|-------|-----|-------|
| 1 | [item] | [...] | [name] | [date] | [...] |

---

## ⏸ Waiting States (no deadline yet — must confirm)
| # | Item | Waiting For | Owner | Missing | Action |
|---|------|------------|-------|---------|--------|
| 1 | [item] | [...] | [name] | [Deadline / Response type] | [confirm with owner by...] |

---

## Decisions Pending — Blocking Work
| # | Decision | Owner | Blocking | Due | Escalation |
|---|----------|-------|---------|-----|-----------|
| 1 | [what needs to be decided] | [who decides] | [what is blocked] | [date] | [escalate to if overdue] |

---

## Follow-Up Messages Ready to Send
[For overdue and this-week items, generate ready-to-send follow-up messages below.]

### Item #1 — [Title]
Channel: [Email / Slack / Bitrix]
---
[Drafted message]
---

---

## Summary for PM
🔴 [n] overdue — act today
🟡 [n] due this week — schedule follow-ups
⏸ [n] waiting states need deadline confirmation
🔑 [n] pending decisions are blocking active work
```

---

## Follow-Up Message Templates by Stakeholder Type

### External (Client / NGO / Program Manager)

```
Subject: Following up — [item]

Hi [Name],

I wanted to follow up on [what was sent/requested] from [date].

[One sentence: what you need and why it matters for the timeline.]

Could you confirm by [date]? Happy to jump on a quick call if helpful.

[Your name]
```

Tone: warm, professional, low-pressure. Never use urgency language on first follow-up.

---

### Internal (PM / Delivery Lead / Leadership)

```
[Name] — quick follow-up on [item].

[What was agreed / sent / needed] — [date].

[Specific ask: decision / input / approval] needed by [date] to keep [task / milestone] on track.

Let me know if you need anything from my side to move this forward.
```

Tone: direct, collegial, decision-focused. Flag blocking impact clearly.

---

### Dev (Developer / Technical Team)

```
[Name] — following up on [Bitrix #ID / task title].

Status: [what I see in Bitrix / last update]
Blocker: [if known]
Needed: [specific input or action] by [date]

If blocked, let me know what you need. Happy to unblock.
```

Tone: direct, specific, non-escalatory. Always reference the ticket ID.

---

## Escalation Rules

Escalation is triggered when a follow-up passes its deadline without resolution. Apply these rules:

| Escalation Level | Trigger | Action | Channel |
|-----------------|---------|--------|---------|
| Level 1 — Nudge | Deadline passed, first occurrence | Resend follow-up with soft urgency note | Original channel |
| Level 2 — Flag | Nudge ignored, 1 business day later | Flag to PM lead or delivery manager | Direct message or standup |
| Level 3 — Decision Blocker | Blocking active work, 2+ days overdue | Raise as blocker in weekly review or project status | Formal update |
| Level 4 — Escalate Up | Critical path blocked, 3+ days overdue | Escalate to project sponsor or senior stakeholder | Email or formal escalation |

> Escalation is documented — not verbal. Every escalation generates a follow-up record.
> Always notify the person being escalated before escalating above them.

---

## Constraints and Guardrails

- **Never send a follow-up message without PM review.** This skill drafts follow-ups — the PM sends them.
- **Never escalate without first sending a Level 1 nudge.** Jumping to escalation without a prior follow-up damages trust.
- **Never mark a waiting state as resolved without confirmation.** "I think they responded" is not resolved. Confirmed response is resolved.
- **Never generate follow-ups for items with no owner.** Flag: `[MISSING OWNER — assign before tracking]`
- **Do not track items that belong in a formal ticket.** If the follow-up is a task, use create_ticket first.
- **Escalation language must be proportionate.** Level 1 nudges should not read like Level 4 escalations.

---

## Compatibility

This skill is modular and works alongside:
- **draft_update** — after sending an update, use reminders to track response and acknowledgement
- **create_ticket** — after logging a ticket, use reminders to track owner pickup
- **summarize** — summaries surface action items; reminders track their follow-through
- **gap_check** — before generating reminders, use gap_check to confirm all waiting states have owners and deadlines
- **Business Analyst / QA Functional** — after a BA or QA session, use reminders to track open questions and decisions pending from the client

This skill does not replace a project management tool or Bitrix. It generates structured follow-up content for the PM to act on and log — not a substitute for tracking in the system of record.
