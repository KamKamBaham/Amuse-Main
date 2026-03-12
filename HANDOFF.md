# Submersive × Amuse — Project Handoff
**Prepared for:** COO, Amuse Marketing (canyou@amuse.us)
**Prepared by:** Kam Kafi (k@amuse.us) · Jee Jung (jee@amuse.us)
**Date:** March 12, 2026
**Status:** Active client engagement — ROM supplement week (numbers due to Chris by EOW March 14)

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

Amuse delivered our proposal on March 4 (see `deliverables/Amuse_x_Submersive_Proposal_v2_2026-03-04.docx`). **Option A (Integrated Launch Partner) was confirmed March 6** — all six scoping call decisions resolved. What remains is formalizing the actual budget numbers into a ROM supplement for Chris by end of week March 14.

The GTM Spine has five phases: **BUILD → SEED → SELL → OPEN → AMPLIFY**. We are in BUILD right now. The waitlist launches March 30. The founding membership presale launches mid-April. The tech sprint is confirmed but paused pending ROM delivery — once Chris has numbers and signs off, Kam resumes full build.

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

## What's Resolved (Scoping Call March 5–6)

All six original open decisions from the scoping call are resolved:

1. ✅ **Engagement structure** — Option A confirmed
2. ✅ **Membership tiers + pricing** — Founding Member: 500 × $399/yr; Founding Circle: 100 × $1,499/yr (confirmed by Corvas)
3. ✅ **Visual brand system access** — resolved
4. ✅ **Meow Wolf positioning** — resolved
5. ✅ **March 30 waitlist date** — confirmed
6. ✅ **Presale date** — mid-April confirmed

## What's Open Right Now

Four variables need Chris's answers before the ROM is final:

1. **Tech in-house post-BUILD?** — Does Submersive intend to bring any tech stack ops in-house after the BUILD sprint?
2. **Content volume in SELL?** — Rough target for frequency and channel mix during SELL phase
3. **Ad spend budget?** — Monthly paid media budget range (affects ad management fee line)
4. **Budget ceiling?** — Is there a hard cap we should design around?

The tech sprint (Webflow/Klaviyo/Stripe build) is confirmed in principle but paused pending ROM delivery and Chris sign-off on numbers.

---

## DevOps Review (March 12, 2026)

A full infrastructure audit of the Amuse workspace was completed. Interactive dashboard with findings and resolution status is on the Amuse Shared Drive.

**What was done:**
- Audited all worktrees, hooks, skills, Drive sync state, and git configuration
- Identified 11 issues across architecture, automation, and Drive consistency
- Resolved 10 of 11 — one remaining (legacy `.gdoc` file on AGENCY-OPS, cosmetic only)

**New automations added:**
- **write-back-check hook** (Stop event) — reminds to sync local changes back to Drive before ending a session
- **drive-sync-check scheduled task** — daily cron comparing local files against Drive, flags drift

**Removed:**
- context-selector hook — was redundant (couldn't read prompt text; rules already loaded via `.claude.md`)

**Dashboard:** `Shared drives/Amuse/06-reporting/devops-review/devops-review-2026-03-10.html`

**Git note:** GitHub PAT was rotated as part of cleanup. If `git push` fails with auth errors, run `gh auth login` to re-authenticate.

---

## Where Everything Lives

```
/
├── CLAUDE.md                          ← Memory index (people, terms, projects)
├── TASKS.md                           ← Active / backlog / completed tasks
├── HANDOFF.md                         ← This file
├── DECISIONS.md                       ← Decision log (newest first)
├── deliverables/
│   ├── Amuse_x_Submersive_Proposal_v2_2026-03-04.docx   ← Delivered proposal
│   ├── status-report-2026-03-05.md    ← Week of March 1–5 internal status
│   ├── chris-reply-draft-2026-03-10.md ← Draft reply to Chris (AI + ROM)
│   ├── submersive-budget-2026-03-10.html ← Budget supplement (rates, options, breakdowns)
│   ├── submersive-supplement-2026-03-10.html ← Combined budget + AI supplement
│   ├── submersive-ai-2026-03-10.html  ← AI resourcing model
│   ├── ai-touchpoints-submersive-2026-03-10.pdf ← AI touchpoints one-pager
│   └── budget-planning-2026-03-10.jsx ← Interactive budget calculator (React)
├── Clients/Submersive/
│   ├── 01-proposals/                  ← Proposals + supplements
│   ├── 02-budget-planning/            ← Budget tools + ROM docs
│   ├── 03-reply-drafts/              ← Client correspondence
│   └── Lets Amuse_Submersive.pdf     ← Original deck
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

## Immediate Next Actions (By March 14)

- [ ] Finalize ROM supplement — plug confirmed rates into budget tool, produce sendable numbers for Option A + Option B reference
- [ ] Get Chris's answers on 4 open variables (tech in-house? content volume? ad spend? budget ceiling?)
- [ ] Draft AI one-pager: near-term automation touchpoints across SEED + SELL phases
- [ ] Send finalized package to Chris: ROM numbers + AI one-pager + call scheduling ask
- [ ] Schedule call with Chris + Corvas to walk through ROM before final sign-off

---

*Questions? → Kam at k@amuse.us or Jee at jee@amuse.us*
*Last updated: March 12, 2026*
