# Daily TODO Engine

## Purpose
Generate a structured daily action list by scanning all active tasks, applying PMOS rules, and surfacing risks, follow-ups, and updates due.

---

## How to Use
1. Load this skill in your Claude session
2. Also load: `memory/system_rules.md` · `memory/todo_rules.md` · `memory/active_context.md` · `skills/gap_check.md`
3. Fill in today's date below and run

---

## Prompt

```
Today is: [YYYY-MM-DD]

Using the loaded memory files (system_rules, todo_rules, active_context) and gap_check skill, generate my DAILY TO-DO LIST.

---

OUTPUT FORMAT:

## 🔴 Critical — Must Do Today
For each task:
- Task:
- Project:
- Reason (why today):
- Suggested action:

## 🟡 Important — Should Do Today
For each task:
- Task:
- Project:
- Reason:
- Suggested action:

## 🟢 Optional — Do If Time Permits
For each task:
- Task:
- Project:
- Reason:
- Suggested action:

---

## FOLLOW-UPS REQUIRED
For each follow-up:
- Who:
- Project:
- Why:
- Suggested message:

---

## UPDATES TO SEND
For each update:
- Type: Internal / External
- Project:
- Due reason:
- Suggested action:

---

## RISKS
For each risk:
- What is slipping:
- Project:
- Why:
- Recommended action:

---

## QUESTIONS / GAPS
For each gap:
- Missing info:
- Project:
- What to clarify:
- Who to ask:

---

## DONE TODAY
(Fill this in at end of day)
- [ ] Task · Project
```
