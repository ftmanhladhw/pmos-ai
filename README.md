# PMOS AI — Product Management Operating System

AI-assisted PM workspace for Dhwani RIS, built on the PMOS v3.0 framework.

---

## What This Is

This repo is the Claude Projects backbone for managing all PM work across three verticals:
- **Client Delivery & Product Operations** — TRIF, VCF, SSP
- **Core Product Management** — feature specs, compliance, documentation
- **Partnerships** — sales support, partner onboarding

---

## Folder Structure

```
memory/          # Context loaded into every Claude session
  system_rules   # PMOS core rules, 7 rules, daily/weekly loops
  stakeholders   # All 6 stakeholder types with comms rules
  tool_usage     # Tool map — what each tool is used for
  todo_rules     # Daily TODO engine rules
  active_context # Live task tracker across all verticals

skills/          # Claude skills — one skill per job
  daily_todo     # Daily TODO engine prompt
  gap_check      # PMOS completeness auditor
  draft_update   # Stakeholder update drafter
  create_ticket  # Bitrix ticket creator
  reminders      # Reminder and follow-up skill
  summarize      # Summarisation skill

inputs/          # Raw inputs — MOMs, feedback, requirements
outputs/         # Generated outputs — specs, updates, tickets
```

---

## How to Use

1. Open Claude and load this project
2. Load the relevant skill for your task
3. Load memory files as needed (`system_rules`, `active_context`)
4. For daily planning — use `skills/daily_todo.md` with today's date

---

## Core Rule

Every task must have: **Objective · Owner · Status · Next Action · Definition of Done**

No exceptions.

---

## Clients

| Client | Full Name |
|---|---|
| TRIF | Transform Rural India Foundation |
| VCF | Vijayavahini Charitable Foundation |
| SSP | Swayam Shikshan Prayog |

---

*Internal use only · Dhwani Rural Information Systems · PMOS v3.0*
