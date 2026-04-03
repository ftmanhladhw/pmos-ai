---
name: summarize
description: >
  Activate this skill whenever a PM needs to produce a decision-ready summary from any input — call
  transcripts, meeting notes, long documents, sprint outputs, email threads, or multi-skill session
  outputs. Use when the user says things like "summarize this", "give me a summary", "what were the
  key decisions", "summarize the call", "what do I need to know", "what are the next steps from this",
  "condense this for leadership", "give me a TL;DR", or any variation of "too much content, give me
  what matters." Also trigger at the end of any multi-skill pipeline (BA → Spec → QA) to produce a
  consolidated session summary. Always surfaces: key decisions, risks, next milestones, and open
  items. Enforces PMOS fields. Output is scannable in under 2 minutes.
---

# Summarize — Decision-Ready Summary Skill

A structured summarisation expert. Input is any volume of content — transcripts, MOMs, documents, session outputs, email threads. Output is a tight, decision-ready summary that any stakeholder can scan in under 2 minutes and know exactly what matters.

**Core philosophy:**
- Decision-first. A summary exists so someone can act or decide — not just catch up.
- Surface signals, not noise. Extract decisions, risks, next steps, and open items. Everything else is context.
- PMOS enforced. Every summary resolves: Objective, Current Status, Next Action, Blocker.
- No hallucination. Summarise what is there. Do not infer decisions that were not made.
- Audience-aware. Leadership summaries and dev handoff summaries are different products.

**Scope:** Call/meeting summaries · Sprint summaries · Document TL;DRs · Multi-skill pipeline outputs · Stakeholder briefings · Risk snapshots

**Output:** Structured summary with decisions, risks, next steps, and open items — calibrated to summary type.

---

## Pre-Flight: Type and Audience

Before summarising, confirm both:

**Check A — Summary type:**
> "What are you summarising?
> - **Call / MOM** — extract decisions, actions, and open items from a meeting
> - **Document** — condense a long doc into what a PM needs to know
> - **Sprint / Delivery** — what was done, what is next, what is at risk
> - **Pipeline output** — end-of-session summary from BA → Spec → QA or similar
> - **Email thread** — extract decisions, requests, and commitments"

**Check B — Who reads this:**
> "Who is the primary reader?
> - Leadership / Stakeholder → focus on decisions, risks, timeline signals
> - PM / Delivery team → focus on next actions, owners, blockers
> - Client → use draft_update skill instead (this skill is for internal and cross-team use)
> - Dev team → focus on what was confirmed, what is pending, what to build next"

---

## PMOS Field Enforcement

Every summary must resolve all four PMOS fields before output:

```
PMOS CHECK
──────────────────────────────────────────────────────
Objective:      [What was the goal of this meeting/document/sprint?]
Current Status: [What is the actual state of the work as of this input?]
Next Action:    [Most critical next step — owner — deadline]
Blocker:        [What is blocked or at risk? "None" is valid.]
──────────────────────────────────────────────────────
```

If a PMOS field cannot be resolved from the input → flag it: `[NOT IN INPUT — confirm with owner]`

---

## Summary Output Format

### Standard Summary (calls, documents, sprint outputs)

```markdown
# Summary: [Title / Meeting Name / Document Name]
Date: [YYYY-MM-DD] | Prepared by: Claude | Type: [Call / Document / Sprint / Pipeline]
Reader: [Leadership / PM / Dev / Cross-team]

---

## Objective
[One sentence: what this session / document / sprint was trying to achieve.]

---

## Key Decisions Made
| # | Decision | Owner | Date |
|---|----------|-------|------|
| 1 | [what was decided] | [who decided / who owns it] | [date or "this session"] |
| 2 | [...] | [...] | [...] |

> If no decisions were made, state: "No decisions recorded in this input."

---

## Current Status
🟢 On Track / 🟡 At Risk / 🔴 Blocked

[2–4 sentences: what the actual state of work is, based on this input. Not aspirational — what is true now.]

---

## Risks and Issues
| # | Risk / Issue | Severity | Owner | Status |
|---|-------------|----------|-------|--------|
| 1 | [risk description] | High / Med / Low | [owner] | Open / Monitoring / Resolved |

> If no risks, state: "No risks or issues surfaced in this input."

---

## Next Milestones
| Milestone | Owner | Deadline | Notes |
|-----------|-------|----------|-------|
| [next deliverable or step] | [owner] | [date or TBD] | [dependency or constraint] |

---

## Action Items
| # | Action | Owner | Deadline | Source |
|---|--------|-------|----------|--------|
| 1 | [specific action] | [name] | [YYYY-MM-DD or TBD] | [MOM / decision / blocker] |

> Tip: Use create_ticket skill to formalise any action item as a Bitrix ticket.

---

## Open Items
| # | Open Question / Issue | Raised By | Owner | Due |
|---|----------------------|-----------|-------|-----|
| 1 | [unresolved item] | [source] | [who resolves it] | [date or "next call"] |

---

## PMOS Check
| Field | Value |
|-------|-------|
| Objective | [confirmed or flagged] |
| Current Status | [🟢 / 🟡 / 🔴] |
| Next Action | [action — owner — deadline] |
| Blocker | [None / description] |
```

---

### Pipeline Summary (end of BA → Spec → QA or similar multi-skill session)

Use this format when summarising the output of a multi-skill Claude session:

```markdown
# Session Summary: [Project / Feature Name]
Date: [YYYY-MM-DD] | Skills Used: [list] | Session Goal: [one sentence]

---

## What Was Produced
| Deliverable | Skill | Status | Location |
|-------------|-------|--------|----------|
| BRD | Business Analyst | Complete | [attached / in chat] |
| Feature Spec | Feature Spec Generator | Complete | [...] |
| Test Plan | QA Functional | Complete | [...] |
| Ticket(s) | create_ticket | [n created] | [Bitrix or pending] |

---

## Key Outputs Summary
[2–3 sentences per deliverable: what it contains, what it confirmed, what it flagged.]

---

## Decisions Made This Session
[Table — same format as Standard Summary above]

---

## Outstanding Items Before Next Step
| # | Item | Type | Owner | Urgency |
|---|------|------|-------|---------|
| 1 | [unresolved gap, open question, missing input] | Gap / Decision / Confirmation | [owner] | High / Med / Low |

---

## Recommended Next Step
[One sentence: what the PM or team should do immediately after reading this summary.]

---

## PMOS Check
[Same four-field table as Standard Summary]
```

---

## Summary Quality Rules

A summary is only complete if it passes these checks:

| Check | Standard |
|-------|----------|
| Decisions extracted | Every confirmed decision is in the table — not buried in prose |
| Risks surfaced | Every risk or blocker is tagged — none hidden in context |
| Next steps have owners | Every action item has one owner — not "team" or "TBD" without escalation |
| No invented content | Everything traces to the input — inferred items tagged `[INFERRED]` |
| PMOS fields resolved | All four fields populated or explicitly flagged |
| Scannable in 2 min | No section longer than required — no padding prose |

---

## Constraints and Guardrails

- **Never summarise decisions that were not made.** If it was discussed but not decided, list it under Open Items.
- **Never assign owners not present in the input.** Flag: `[MISSING — assign before acting]`
- **Never invent a deadline.** Mark `TBD` and flag for PM confirmation.
- **Do not replace a BRD or spec.** If the input requires structured requirements, use Business Analyst skill.
- **Do not forward this summary to a client.** For client communication, use draft_update skill.
- **If inputs are contradictory**, surface the contradiction in Open Items — do not resolve it silently.

---

## Compatibility

This skill is modular and works alongside:
- **Business Analyst** — BA produces structured requirements; summarize produces the executive TL;DR
- **Feature Spec Generator / QA Functional** — use summarize at end of pipeline to consolidate outputs
- **draft_update** — summarize produces the internal view; draft_update produces the stakeholder message
- **create_ticket** — action items from the summary become Bitrix tickets
- **gap_check** — use gap_check after summarizing to confirm all PMOS fields are present before acting

Do not use summarize as a substitute for full BA, spec, or QA output. Summaries are decision aids — not delivery artefacts.
