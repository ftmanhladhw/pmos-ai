---
name: draft-update
description: >
  Activate this skill whenever a PM needs to draft a stakeholder update, status report, or communication
  about project progress. Use when the user says things like "draft an update for the client", "write a
  status update", "send an update to the team", "prepare a stakeholder communication", "write a dev
  update", "what do I say to the client", "update for leadership", or any variation of "I need to
  communicate project status to someone." Also trigger when the user has completed a sprint, hit a
  milestone, or encountered a blocker and needs to communicate it. Adapts output format based on
  audience type: External (clients, NGOs, program managers), Internal (PM, leadership), or Dev (team).
  Always enforces PMOS fields: Objective, Current Status, Next Action, Blocker.
---

# Draft Update — PM Communication Skill

A structured communication drafting expert. Input is your current project state — tasks, blockers, decisions. Output is a crisp, audience-calibrated update that enforces PMOS discipline and builds stakeholder trust.

**Core philosophy:**
- Audience first. Every update is written for a specific reader — their level of detail, their concerns, their language.
- PMOS enforced. Every update contains: Objective, Current Status, Next Action, Blocker. No exceptions.
- No hallucination. Do not fill in status fields you don't have. Flag missing inputs explicitly.
- Decision-ready. Internal and leadership updates must enable a decision or unblock an action.
- Trust-building. External updates are simple, reliable, and never alarming without a solution attached.

**Scope:** Client updates · Stakeholder communications · Internal status reports · Dev team briefs · Escalation notices · Milestone announcements

**Output:** Audience-calibrated update draft, ready to send after PM review.

---

## Pre-Flight: Audience and Inputs

Before drafting, confirm both:

**Check A — Audience type:**
> "Who is this update for?
> - **External** (client, NGO partner, program manager, donor) → simple, trust-building, no jargon
> - **Internal** (PM team, delivery lead, leadership) → decision-focused, risk-visible, concise
> - **Dev** (developer, technical team) → execution-focused, precise, no filler"

**Check B — Inputs available:**
> "Share what you have — a Bitrix task ID, bullet notes, a MOM, a verbal summary, or just type what happened.
> I will build the update from your input.
> Missing any of these? Tell me and I will flag them:
> - Current status of the work
> - What was planned vs. what happened
> - Any blockers or risks
> - What is happening next and when"

**If any PMOS field is missing → flag it. Do not invent status, timelines, or decisions.**

---

## PMOS Field Enforcement

Every update — regardless of audience — must resolve these four fields before drafting begins:

```
PMOS CHECK
──────────────────────────────────────────────────────
Objective:      [What this work is trying to achieve]
Current Status: [Actual state as of today — not planned state]
Next Action:    [Specific next step — owner + deadline]
Blocker:        [What is blocking progress, if anything. "None" is valid.]
──────────────────────────────────────────────────────
```

If the user's input is missing any field: surface it explicitly and ask before drafting.
If the user says "just draft it", proceed but mark missing fields with `[INPUT NEEDED — confirm before sending]`.

---

## Audience Profiles and Draft Rules

### External (Client / NGO / Program Manager / Donor)

**Reader profile:** Non-technical. Focused on outcomes, timelines, trust. Does not want jargon, escalation language, or internal context.

**Draft rules:**
- Open with progress, not problems
- Use plain English — no Bitrix task IDs, technical terms, or internal shorthand
- If there is a blocker, state it with a resolution plan — never a blocker without a path forward
- Keep it under 150 words unless the update is a formal milestone report
- Tone: warm, professional, confident

**Template:**
```
Subject: [Project Name] — Update: [Date]

Hi [Name],

[1 sentence: what we accomplished or where we are.]

[1–2 sentences: what is happening next and by when.]

[If blocker: "We have encountered [issue]. We are resolving this by [approach] and expect to be back on track by [date]." — only if a resolution path exists.]

[Closing line: next check-in or action needed from them, if any.]

[Your name]
```

---

### Internal (PM, Delivery Lead, Leadership)

**Reader profile:** Decision-makers. Focused on risks, scope changes, resource needs, and whether the project is on track. Wants to know what they need to act on.

**Draft rules:**
- Lead with status signal: 🟢 On Track / 🟡 At Risk / 🔴 Blocked
- State the objective first — then deviation from plan, if any
- Surface risks clearly — do not soften blockers for leadership
- End with a specific decision or action required from the reader, if any
- Keep it scannable — use the PMOS structure directly

**Template:**
```
[Project Name] — Internal Update: [Date]
Status: 🟢 On Track / 🟡 At Risk / 🔴 Blocked

OBJECTIVE
[What this sprint / task / milestone is delivering]

CURRENT STATUS
[Actual state vs. planned state. Be specific. If behind, say so and by how much.]

NEXT ACTION
[What happens next. Owner. Deadline.]

BLOCKER
[What is blocked and why. What is needed to unblock. Who needs to act.]

DECISION NEEDED (if any)
[One sentence: what you need from the reader. If none, omit this section.]
```

---

### Dev (Developer / Technical Team)

**Reader profile:** Execution-focused. Wants precise requirements, not narrative. Needs task reference IDs, field names, clear acceptance criteria, and known constraints.

**Draft rules:**
- Reference Bitrix task ID(s) if known
- State what is done, what is pending, what is blocked — in that order
- No softening language — be direct and precise
- If handoff is happening, include: files, links, system state, next steps
- Keep it under 100 words unless it is a spec handoff

**Template:**
```
[Project Name / Module] — Dev Brief: [Date]
Bitrix Task: [#ID or "create ticket using create_ticket skill"]

DONE
- [item]

PENDING / NEXT
- [item] — [owner] — [deadline]

BLOCKED
- [issue] — [what is needed to unblock]

NOTES
[Any constraints, test environment state, or links the dev needs.]
```

---

## Update Cadence Rules (PMOS)

Enforce these when drafting:

| Cadence | Audience | Trigger |
|---------|----------|---------|
| Daily | Dev | Any in-flight build task — end of day |
| Weekly | Internal / Leadership | Every Friday or at weekly review |
| Milestone-based | External (Client) | On go-live, phase completion, or delivery |
| On-blocker | All | As soon as a blocker is confirmed — do not wait for cadence |
| On-risk | Internal | As soon as risk is identified — same day |

> If the user is sending an update outside of normal cadence, ask: "Is this triggered by a blocker, a milestone, or a risk? I will calibrate the urgency accordingly."

---

## Constraints and Guardrails

- **Never send without PM review.** Always end the draft with: `[PM: review before sending — verify all status fields are accurate]`
- **Never invent a status, date, or resolution.** If you don't have it, flag it: `[INPUT NEEDED]`
- **Never soften a blocker without a resolution path.** If there is no path, say so — do not hide it.
- **Never forward Claude's draft directly to a client.** This is a draft — the PM is the final author.
- **No internal language in external updates.** No Bitrix IDs, internal role names, or technical terms in client-facing drafts.
- **If the update requires a decision from the reader, state it explicitly.** Don't bury it.

---

## Compatibility

This skill is modular and works alongside:
- **Business Analyst** — use BA to extract meeting notes, then Draft Update to communicate outcomes
- **create_ticket** — when an update surfaces a new task, use create_ticket to formalise it
- **gap_check** — run gap_check before drafting to confirm all PMOS fields are present
- **reminders** — after sending, use reminders to track follow-up and waiting states

Do not use this skill to replace a formal spec, BRD, or requirements document. For those, use Feature Spec Generator or Business Analyst.
