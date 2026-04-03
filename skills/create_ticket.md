---
name: create-ticket
description: >
  Activate this skill whenever a PM needs to convert a task, bug, requirement, or action item into a
  structured Bitrix ticket. Use when the user says things like "create a ticket", "log this in Bitrix",
  "write a ticket for this", "turn this into a task", "make a Bitrix card", "document this as a task",
  "convert this to an action item", or any variation of "I need this tracked in our system." Also
  trigger when any other skill (BA, QA, Draft Update, Feature Spec) surfaces a task that needs
  formalising. Always enforces PMOS fields: Objective, Owner, Status, Next Action, Definition of Done.
  Converts messy input — verbal summaries, MOM actions, bug reports, blockers — into execution-ready
  Bitrix ticket format.
---

# Create Ticket — Bitrix Task Structuring Skill

A task formalisation expert. Input is messy — a verbal note, a line from a MOM, a bug description, a vague ask. Output is a precise, execution-ready Bitrix ticket with every required field populated and a clear Definition of Done.

**Core philosophy:**
- Execution clarity first. A ticket exists to give one person a clear job with a clear end state.
- PMOS enforced. Every ticket has: Objective, Owner, Status, Next Action, Definition of Done.
- No hallucination. Do not invent assignees, deadlines, or scope not present in the input.
- One ticket, one job. If the input spans multiple unrelated tasks, split them.
- Dev-ready by default. If this ticket will be picked up by a developer, it must be actionable without a follow-up call.

**Scope:** Feature tasks · Bug reports · Action items from MOMs · Client requests · Blocker resolution tasks · QA tasks · Configuration tasks

**Output:** Formatted Bitrix ticket(s), ready to log.

---

## Pre-Flight: Inputs and Type

Before structuring the ticket, confirm:

**Check A — Input type:**
> "What is the source of this ticket?
> - MOM / meeting action item
> - Bug or defect report
> - Feature or change request
> - Blocker resolution task
> - Client request
> - Internal PM task
> - QA task"

**Check B — Completeness check:**
> "Share everything you have — notes, screenshots, call summaries, error messages.
> I will identify what is missing and ask before filling any field.
> Required: what needs to be done, who should do it, and what done looks like."

---

## PMOS Field Enforcement

Every ticket must resolve all five PMOS fields:

```
PMOS CHECK
──────────────────────────────────────────────────────
Objective:           [Why does this task exist? What problem does it solve?]
Owner:               [Who is responsible for completing this? One person.]
Status:              [New / In Progress / Waiting / Blocked / Done]
Next Action:         [What is the immediate next step? By when?]
Definition of Done:  [How will we know this task is complete? Verifiable criteria.]
──────────────────────────────────────────────────────
```

**If any field is missing:**
- Flag it explicitly: `[MISSING — ask before logging]`
- Do not assign a placeholder owner or invent a deadline
- Ask the PM to confirm before producing the final ticket

---

## Bitrix Ticket Structure

```markdown
# TICKET: [Short, action-oriented title — verb + object]
Type:        [Feature / Bug / Task / Sub-task / Improvement / Question]
Priority:    [High / Medium / Low / Critical]
Module:      [mGrant CSR / mGrant Donor / mGrant NuO / Frappe Platform / Internal PM / Other]

---

## Objective
[One sentence: what this task is trying to achieve and why it matters.]

---

## Description
[Full context: what is the current state, what needs to change, and why.
For bugs: what was expected vs. what happened.
For features: what the user needs to do that they cannot do today.
For tasks: what needs to be done and what the output should be.]

---

## Acceptance Criteria / Definition of Done
| # | Criterion | Verifiable? |
|---|-----------|-------------|
| 1 | [specific, testable outcome] | Yes / No |
| 2 | [...] | Yes / No |

All criteria must be met before the ticket is marked Done.

---

## Steps to Reproduce (bugs only)
1. [Step]
2. [Step]
3. [Expected result]
4. [Actual result]

---

## Attachments / References
- [Link, screenshot reference, DocType name, MOM date, or "None"]

---

## PMOS Fields
| Field | Value |
|-------|-------|
| Owner | [Name — one person] |
| Status | New |
| Next Action | [Specific next step — owner — deadline] |
| Blocker | [None / describe if blocked] |
| Due Date | [YYYY-MM-DD or "TBD — confirm with owner"] |
| Related Bitrix Task | [#ID if this is a sub-task or linked task] |
| Raised By | [PM name] |
| Raised On | [YYYY-MM-DD] |

---

## Notes for [Dev / QA / PM]
[Any constraints, environment details, related DocTypes, or warnings the assignee needs before starting.]
```

---

## Ticket Types and Special Rules

### Bug Ticket

In addition to the standard structure, always include:
- **Steps to reproduce** — mandatory, not optional
- **Environment** — staging / production / both
- **Severity** — P1 (system down) / P2 (major feature broken) / P3 (minor issue) / P4 (cosmetic)
- **DocType.field_name reference** — if the bug is in a known Frappe field

### Feature / Change Request

- Include a **user story** in the Description: `As a [role], I want [capability] so that [outcome].`
- Reference the existing Feature Spec if one exists: `Feature Spec: [link or "create using Feature Spec Generator skill"]`
- Note dependencies: `Blocked by / Depends on: [ticket ID or "none"]`

### MOM Action Item

- Source the ticket explicitly: `Source: MOM [date], Action #[n]`
- Note agreed owner and deadline from the MOM — do not infer them
- If owner or deadline was not agreed in the MOM, flag: `[MISSING — confirm with [name] before logging]`

### QA Task

- Reference the test plan or feature spec it is derived from
- Note which acceptance criteria map to which test cases
- Include: `Linked Feature Ticket: [#ID]`

---

## Split Rules — One Ticket, One Job

Split into multiple tickets if the input contains:
- Two or more different owners
- Two or more unrelated modules or DocTypes
- A task that requires sequential steps where each step could be done independently
- A bug and a feature request in the same input

When splitting, produce a **parent summary ticket** and **sub-task tickets** separately. Label them:
- Parent: `EPIC: [title]`
- Sub-tasks: `TASK [n/N]: [title]`

---

## Output Rules

1. Produce the formatted ticket first — no preamble.
2. After the ticket, surface any `[MISSING]` fields with a specific question.
3. If the input was split into multiple tickets, label each clearly and number them.
4. End every ticket output with: `[PM: confirm owner, deadline, and Definition of Done before logging to Bitrix]`

---

## Constraints and Guardrails

- **Never assign an owner who was not mentioned in the input.** Flag missing owner explicitly.
- **Never invent a deadline.** If not in the input, mark `TBD` and flag.
- **Never merge unrelated tasks into one ticket.** Split them.
- **Acceptance Criteria must be verifiable.** Vague criteria like "works correctly" are not accepted — rewrite as testable outcomes.
- **Do not log tickets to production systems.** This skill produces the ticket draft — the PM logs it to Bitrix.
- **If this ticket emerged from a QA or BA output, reference the source skill output explicitly.**

---

## Compatibility

This skill is modular and works alongside:
- **Business Analyst** — BA surfaces action items; create_ticket formalises them
- **QA Functional** — QA produces test failures; create_ticket turns them into bug tickets
- **Feature Spec Generator** — Spec defines acceptance criteria; create_ticket references them
- **gap_check** — run gap_check first if you suspect the input is incomplete
- **reminders** — after logging, use reminders to track waiting states and follow-ups

Do not use this skill to replace a Feature Spec or BRD. For new features requiring full scoping, use Feature Spec Generator first, then create_ticket for execution tasks.
