# Submersive × Amuse — Project Handoff
**Prepared for:** COO, Amuse Marketing (canyou@amuse.us)
**Prepared by:** Kam Kafi (k@amuse.us) · Jee Jung (jee@amuse.us)
**Date:** March 5, 2026
**Status:** Active client engagement — decision week underway

---

## What This Is

Amuse's first major client engagement of 2026. Submersive is a premium immersive bathhouse opening at 901 Barton Springs, Austin TX in early 2027. We've been engaged to lead the full go-to-market — from waitlist infrastructure through founding membership presale through grand opening.

This repo is the single source of truth for everything: strategy, data, deliverables, tasks, and analysis. Spend 20–30 minutes with the four files below and you'll be fully current.

---

## Reading Order (Start Here)

| # | File | What It Gives You | Time |
|---|------|-------------------|------|
| 1 | `CLAUDE.md` | People, terms, project index | 5 min |
| 2 | `TASKS.md` | What's active, blocked, and done right now | 3 min |
| 3 | `analysis/submersive/DATA_ARCHITECTURE.md` | How the information system is organized | 10 min |
| 4 | `memory/projects/submersive.md` | Full project KB — strategy, model, decisions | 10 min |

Everything else (YAML data files, analysis documents, deliverables) is referenced from those four.

---

## The Situation in Three Paragraphs

Submersive is a novel category — part thermal bathhouse, part immersive art experience, part neuroaesthetic wellness destination. The founder is Corvas Brinkerhoff, who co-founded Meow Wolf. The COO is Chris Mora. The venue is a 25,000 sq ft buildout in Austin; soft open is March 2027.

Amuse delivered our proposal on March 4 (see `deliverables/Amuse_x_Submersive_Proposal_v2_2026-03-04.docx`). The engagement structure is Option A (Integrated Launch Partner — monthly retainer through grand opening) or Option B (Sprint fee + retainer). We prefer Option A. The decision-week scoping call is happening March 5–6, and Submersive commits by March 9.

The GTM Spine has five phases: **BUILD → SEED → SELL → OPEN → AMPLIFY**. We are in BUILD right now. The waitlist launches March 30. The founding membership presale launches mid-April. The entire sprint hinges on six decisions from the scoping call — primarily: confirmed engagement structure, confirmed membership tiers + pricing (Corvas), and confirmed presale date.

---

## Key People

| Who | Role | Contact |
|-----|------|---------|
| **Jee** | Amuse strategy lead — all content, brand, community | jee@amuse.us |
| **Kam** | Amuse tech + BD — client relationship, infrastructure | k@amuse.us |
| **Chris Mora** | Submersive COO — primary day-to-day contact | chris@submersive.com · 650-740-4121 |
| **Corvas Brinkerhoff** | Submersive Founder/CEO — creative decisions, membership pricing | corvas@submersive.com |
| **Eoghan / Nikolai** | Submersive designers — we brief them; they execute |  |
| **Didi** | Former Meow Wolf CMO — Submersive PR advisor (1–3 hrs/month) | |
| **Fever** | Submersive's general admissions marketing partner — separate from our scope | |

---

## The Business Model We're Building Toward

**Founding Membership (proposed — awaiting Corvas confirmation):**
- Founding Member: 500 spots · $399/yr
- Founding Circle: 100 spots · nomination-only · $1,499/yr
- Target presale revenue: $349,400 before opening day

**Unit Economics (from investor materials):**
- Break-even: 11% capacity (27K guests, $3.9M revenue)
- Conservative case: 45% capacity → $13.7M revenue, 56% EBITDA
- Target CAC: $11 | Marketing budget: $550K

---

## Tech Stack We're Building (Cam's Sprint: March 9–23)

| Tool | Purpose |
|------|---------|
| Webflow | Landing page + waitlist capture |
| Klaviyo | CRM + email automation (waitlist flows, founding sequences) |
| Beehiiv | Waitlist newsletter |
| Stripe + Memberful | Founding membership purchases |
| GA4 + Segment | Analytics + attribution |
| Geneva | Founding member community platform |
| Tock | Pre-opening ticketing |

---

## What's Blocked Right Now

Everything downstream of the scoping call is paused pending six open decisions:

1. **Engagement structure** — Option A or B (Chris + Corvas, end of call)
2. **Membership tiers + pricing confirmed** — (Corvas, 48 hrs post-call = March 7)
3. **Visual brand system access** — or "build as we go" green light (Chris, end of call)
4. **Meow Wolf positioning** — foreground / background / phased (Corvas, end of call)
5. **March 30 waitlist date** — hard confirmed (Chris, end of call)
6. **Presale date** — mid-April hard or June contingent (Chris + Corvas, 48 hrs)

If membership tiers + pricing are not confirmed by March 7, Cam's tech sprint is compressed. That's the single most time-sensitive dependency.

---

## Where Everything Lives

```
/
├── CLAUDE.md                          ← Memory index (people, terms, projects)
├── TASKS.md                           ← Active / backlog / completed tasks
├── HANDOFF.md                         ← This file
├── deliverables/
│   ├── Amuse_x_Submersive_Proposal_v2_2026-03-04.docx   ← Delivered proposal
│   └── status-report-2026-03-05.md   ← Week of March 1–5 internal status
├── analysis/submersive/
│   ├── DATA_ARCHITECTURE.md           ← How the info system works (read this)
│   ├── brand-discovery-report-2026-03-04.md
│   ├── amuse-system-mapping-2026-03-04.md
│   ├── capacity-plan-2026-03-04.md
│   ├── scoping-call-agenda-2026-03-05.md
│   ├── metadata-mapping.yaml          ← Maps outputs to data sources
│   └── data/
│       ├── submersive-timeline.yaml   ← GTM phases, critical dates
│       ├── submersive-business.yaml   ← Tiers, pricing, revenue model
│       ├── submersive-team.yaml       ← All stakeholders, RACI
│       ├── submersive-strategy.yaml   ← Five Ingredients, positioning
│       └── submersive-tech-stack.yaml ← Tools, data flows, timeline
└── memory/projects/
    └── submersive.md                  ← Full project knowledge base
```

---

## How to Update This System

When decisions are made from the scoping call, update the relevant YAML file in `analysis/submersive/data/`. For example, when Corvas confirms membership pricing, update `submersive-business.yaml`. The knowledge base in `memory/projects/submersive.md` references the YAML files — no duplication needed.

See `analysis/submersive/DATA_ARCHITECTURE.md` for the full maintenance workflow.

---

## Immediate Next Actions (By March 9)

- [ ] Read the four orientation files above
- [ ] Review the proposal (deliverables folder)
- [ ] Confirm scoping call outcomes once Kam/Jee debrief (watch TASKS.md for updates)
- [ ] Understand tech sprint scope (capacity-plan-2026-03-04.md, Week 2–3 detail)

---

*Questions? → Kam at k@amuse.us or Jee at jee@amuse.us*
*Last updated: March 5, 2026*
