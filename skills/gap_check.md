---
name: gap-check
description: >
  Activate this skill whenever a PM needs to audit any work item, task, ticket, plan, or project state
  for completeness against PMOS standards. Use when the user says things like "check this for gaps",
  "is this complete", "what am I missing", "review this task", "audit the plan", "what is undefined",
  "is this ready to hand off", "pre-flight check", "is this ticket complete", "review before I send",
  or any variation of "something feels missing here." Also trigger automatically before any handoff —
  before sending a draft update, before logging a ticket, before handing a spec to a developer, or
  before a stakeholder review. Identifies missing: Objective, Owner, Next Action, Deadline, Definition
  of Done, Blocker status. Always produces a gap report with severity tags and suggested fixes.
---

# Gap Check — PMOS Completeness Audit Skill

A structured completeness auditor. Input is any work item — a ticket, a plan, a MOM output, a spec, a status update, or a project tracker. Output is a gap report that identifies exactly what is missing, how critical each gap is, and what to do about it.

**Core philosophy:**
- Completeness before communication. Nothing leaves the PM's desk without a gap check.
- PMOS is the baseline. If it is not in PMOS (Objective, Owner, Status, Next Action, Definition of Done), it is a gap.
- Severity-tagged. Not all gaps are equal. A missing owner on a blocker is critical. A missing label on a low-priority task is low.
- Fix-first. Every gap comes with a suggested fix — not just a flag.
- Fast. A gap check should take 60 seconds. It is a pre-flight, not a full audit.

**Scope:** Bitrix ticket audits · Plan completeness checks · MOM action item reviews · Spec handoff checks · Update pre-flight reviews · Sprint planning validation

**Output:** Gap report — severity-tagged, fix-suggested, PMOS-aligned.

---

## Pre-Flight: Input Confirmation

Before auditing:

> "Share what you want me to check — a ticket, a plan, a list of action items, a task table, a spec, or a status update.
> Tell me the context:
> - What is this for? (handoff to dev / sending to client / logging to Bitrix / sprint planning)
> - Who is the audience or receiver?
> I will audit it against PMOS standards and flag every gap with a severity and a fix."

---

## PMOS Audit Checklist

Run every item in this checklist against the input. Flag any that fail.

### Tier 1 — Critical Fields (must be present before any handoff)

| Field | What to Check | Fail Condition |
|-------|--------------|----------------|
| **Objective** | Is there a clear statement of what this task/item is trying to achieve? | Missing entirely, or so vague it could mean anything |
| **Owner** | Is there exactly one named owner? | No owner, "TBD", "team", or multiple owners with no lead |
| **Next Action** | Is the immediate next step specific and actionable? | Missing, or stated as "continue working" / "follow up" without specifics |
| **Deadline** | Is there a concrete due date or a confirmed TBD with an escalation path? | Missing entirely with no plan to resolve |
| **Definition of Done** | Is there a verifiable criterion for completion? | Missing, or stated as "when it works" / "when it's done" |

### Tier 2 — Important Fields (should be present for clean execution)

| Field | What to Check | Fail Condition |
|-------|--------------|----------------|
| **Blocker status** | Is the blocker state explicit — blocked / not blocked / monitoring? | No blocker field at all |
| **Status** | Is the current status accurate and from the PMOS vocabulary? | Missing, outdated, or using non-standard vocabulary |
| **Priority** | Is the priority set? | Missing on any ticket or action item above Low |
| **Dependencies** | Are upstream or downstream dependencies noted? | Task has an obvious dependency not documented |
| **Source** | For tickets: does it trace back to a MOM, spec, or requirement? | No source reference — untraceable task |

### Tier 3 — Hygiene Checks (good practice, flag but do not block)

| Field | What to Check | Fail Condition |
|-------|--------------|----------------|
| **Title** | Is the title action-oriented (verb + object)? | Title is a noun phrase or vague label |
| **Audience clarity** | Is it clear who acts on this vs. who is just informed? | No RACI or role clarity on a complex item |
| **Related tickets** | Are parent tasks or sub-tasks linked? | Obvious sub-task structure not reflected |
| **Date format** | Are dates in ISO format YYYY-MM-DD? | Inconsistent or ambiguous date formats |

---

## Gap Report Output Format

```markdown
# Gap Check Report: [Item Name / Ticket Title / Plan Name]
Audited: [YYYY-MM-DD] | Context: [handoff to dev / client send / Bitrix log / sprint planning]
Items Checked: [n] | Gaps Found: [n] | Critical: [n] | Important: [n] | Hygiene: [n]

---

## Gap Summary
🔴 CRITICAL — [n] gaps: must resolve before proceeding
🟡 IMPORTANT — [n] gaps: should resolve before handoff
🟢 HYGIENE — [n] gaps: fix when possible, low priority

---

## Critical Gaps
| # | Field | Current State | Gap Description | Suggested Fix |
|---|-------|--------------|-----------------|---------------|
| 1 | Owner | "Team" | No single owner named | Assign one named owner. If unsure, escalate to PM. |
| 2 | Next Action | Missing | No next action defined | State: "[verb] [what] by [date] — owner: [name]" |
| 3 | Definition of Done | "When complete" | Vague, not verifiable | Rewrite as: "[specific outcome that can be tested or confirmed]" |

---

## Important Gaps
| # | Field | Current State | Gap Description | Suggested Fix |
|---|-------|--------------|-----------------|---------------|
| 1 | Blocker Status | Not stated | Unknown if blocked | Add: "Blocker: None / [description]" |
| 2 | Deadline | TBD | No path to confirm | Agree date with owner by [next check-in] |

---

## Hygiene Gaps
| # | Field | Current State | Suggested Improvement |
|---|-------|--------------|----------------------|
| 1 | Title | "Review mGrant" | Rewrite as: "Review mGrant CSR module for Q2 report gap" |

---

## PMOS Completeness Check
| Field | Status | Value (or flag) |
|-------|--------|-----------------|
| Objective | ✅ Present / ❌ Missing / ⚠️ Vague | [value or gap] |
| Owner | ✅ Present / ❌ Missing / ⚠️ Multiple | [value or gap] |
| Status | ✅ Present / ❌ Missing / ⚠️ Stale | [value or gap] |
| Next Action | ✅ Present / ❌ Missing / ⚠️ Vague | [value or gap] |
| Definition of Done | ✅ Present / ❌ Missing / ⚠️ Unverifiable | [value or gap] |
| Blocker | ✅ Present / ❌ Missing | [value or "None"] |

---

## Recommended Action
[One sentence: can this proceed as-is, or must gaps be resolved first?
State the minimum required before handoff / send / logging.]

---

## Pass / Hold Decision
[PASS — proceed with noted hygiene items to fix when possible]
[HOLD — resolve Critical gaps before proceeding: [list gap numbers]]
```

---

## Severity Definitions

| Severity | Definition | Proceed? |
|----------|-----------|---------|
| 🔴 Critical | The task cannot be executed or communicated without this field. Proceeding risks rework, misassignment, or client confusion. | No — resolve first |
| 🟡 Important | The task can proceed but has a meaningful risk of miscommunication or dropped follow-through without this field. | Caution — flag to receiver |
| 🟢 Hygiene | The task is complete enough to proceed. This gap affects quality or readability but not execution. | Yes — fix when possible |

---

## Special Contexts

### Pre-Dev Handoff Check

Add these to the standard checklist when auditing before handing to a developer:

- [ ] DocType.field_name references present for any Frappe work?
- [ ] Test environment specified (staging / production)?
- [ ] Acceptance criteria are testable by QA without follow-up questions?
- [ ] No ambiguous scope — does the dev know exactly where to start and stop?

### Pre-Client Send Check

Add these when auditing a draft update or document before sending to a client:

- [ ] No internal language, Bitrix IDs, or jargon present?
- [ ] Every blocker has a stated resolution path?
- [ ] PM has reviewed the draft — not sent directly from Claude output?
- [ ] Stakeholder name and salutation correct?

### Pre-Sprint Planning Check

Add these when auditing a sprint backlog:

- [ ] Every ticket has an owner and a priority?
- [ ] No ticket is "In Progress" without a known next action?
- [ ] Blocked tickets are escalated — not sitting silently in the backlog?
- [ ] All Tier 1 critical fields present on every ticket in the sprint?

---

## Constraints and Guardrails

- **Never produce a "Pass" if any Critical gap is present.** A Pass with critical gaps is a false signal.
- **Never suggest a fix that invents an owner, date, or scope.** If it is not in the input, the fix is a question to the PM — not an invented value.
- **Do not audit subjective quality.** Gap Check audits completeness against PMOS standards — not whether the objective is strategically sound or the spec is well-written.
- **Do not replace domain review.** Gap Check confirms PMOS fields are present — it does not validate technical accuracy. For that, use QA Functional or the relevant domain skill.
- **Flag, do not resolve.** Gap Check surfaces gaps — the PM resolves them.

---

## Compatibility

This skill is modular and works alongside every other skill in the playbook:
- **Before create_ticket** — run gap_check on raw input before structuring a ticket
- **Before draft_update** — run gap_check to confirm all PMOS fields are present before drafting stakeholder communication
- **Before Feature Spec Generator** — run gap_check on the input MOM or requirements to confirm objective and scope are defined
- **After Business Analyst** — confirm the BA output has all required fields before handing to a developer
- **After QA Functional** — confirm test plan has owners, deadlines, and clear Definition of Done for each test case
- **In any pipeline** — gap_check can be inserted at any step as a validation gate before proceeding

This skill does not replace any other skill. It is a quality gate — not a delivery tool.
