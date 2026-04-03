# PMOS AI — What This Is & How to Set It Up

## What This Is

PMOS AI is an AI-assisted product management workspace for Dhwani RIS, built on the PMOS v3.0 framework.

It uses Claude Projects + a set of structured skills and memory files to give you a consistent, rules-enforced PM assistant — one that knows your clients, your tools, your stakeholders, and your operating rules without needing to be re-briefed every session.

Instead of starting every Claude session from scratch, you load the right skill and memory files, and Claude behaves like a PM teammate who already knows the system.

---

## How It Works

```
memory/         → what Claude always knows (rules, stakeholders, active tasks)
skills/         → what Claude can do (one skill per job)
inputs/         → what you bring in (MOMs, feedback, raw notes)
outputs/        → what Claude produces (specs, updates, tickets)
```

Every session = memory (context) + skill (capability) + your input.

---

## Clients

| Short | Full Name |
|---|---|
| TRIF | Transform Rural India Foundation |
| VCF | Vijayavahini Charitable Foundation |
| SSP | Swayam Shikshan Prayog |

---

## Skills — What Each One Does

| Skill | When to Use |
|---|---|
| `daily_todo` | Every morning — generates your prioritised to-do list |
| `gap_check` | Before any handoff — audits tasks for missing PMOS fields |
| `draft_update` | To write client, internal, or dev updates |
| `create_ticket` | To convert any task or note into a Bitrix ticket |
| `reminders` | To track follow-ups, waiting states, and escalations |
| `summarize` | To condense calls, MOMs, or documents into key decisions + actions |

---

## Memory Files — What Each One Contains

| File | Contents |
|---|---|
| `system_rules.md` | PMOS core rules, 7 rules, daily/weekly loops, ticket standard |
| `stakeholders.md` | All 6 stakeholder types — comms style, channel, cadence |
| `tool_usage.md` | Tool map — what each tool is used for and key rules |
| `todo_rules.md` | Rules for daily prioritisation, follow-ups, risks, escalation |
| `active_context.md` | Live task tracker — all active work across verticals |

---

## Setup Guide

### Step 1 — Clone the repo

```bash
git clone https://github.com/ftmanhladhw/pmos-ai.git
cd pmos-ai
```

### Step 2 — Open Claude Projects

1. Go to [claude.ai](https://claude.ai) and open **Claude Projects**
2. Create a new project: `PMOS — Dhwani RIS`
3. In **Project Instructions**, paste:

```
You are a PM assistant operating under the PMOS v3.0 framework at Dhwani RIS.
Always enforce PMOS rules: every task must have Objective, Owner, Status, Next Action, and Definition of Done.
When a skill file is loaded, follow it exactly. Do not improvise outside the skill's defined scope.
Memory files provide your operating context — treat them as ground truth for this project.
```

### Step 3 — Upload memory files to the project

Upload all files from the `memory/` folder as project knowledge:
- `system_rules.md`
- `stakeholders.md`
- `tool_usage.md`
- `todo_rules.md`
- `active_context.md`

### Step 4 — Load a skill to start working

For each session, paste the relevant skill file into the conversation or upload it:

| Task | Skill to load |
|---|---|
| Plan my day | `skills/daily_todo.md` |
| Check a task for gaps | `skills/gap_check.md` |
| Write a client update | `skills/draft_update.md` |
| Create a Bitrix ticket | `skills/create_ticket.md` |
| Track follow-ups | `skills/reminders.md` |
| Summarise a meeting | `skills/summarize.md` |

### Step 5 — Daily usage (morning routine)

1. Open Claude, load the project
2. Load `skills/daily_todo.md`
3. Run the prompt with today's date filled in
4. Work through your prioritised list

---

## Keeping It in Sync

| When | What to update |
|---|---|
| Task status changes | `memory/active_context.md` |
| New project or client added | `memory/active_context.md` + `memory/stakeholders.md` |
| A skill is changed | Update in `skills/` + push to GitHub + re-upload to Claude project |
| New team member added | `memory/stakeholders.md` |

Rule: **Claude Projects, GitHub, and SharePoint stay in sync. If you update one, update all three.**

---

## Core Rule

Every task must have: **Objective · Owner · Status · Next Action · Definition of Done**

No exceptions. If any field is missing, the task is not ready to execute.

---

*Internal use only · Dhwani Rural Information Systems · PMOS v3.0*
