# Submersive × Amuse

## Status
Active prospect. Proposal delivered March 4, 2026. Decision: week of March 9. **Update: Scoping call completed March 5–6. All critical decisions confirmed. Tech sprint begins March 9.**

**Key Documents:**
- Proposal v1 (deliverable-structured): `/deliverables/Amuse_x_Submersive_Proposal_2026-03-04.docx`
- Proposal v2 (Amuse ingredient-structured): `/deliverables/Amuse_x_Submersive_Proposal_v2_2026-03-04.docx`
- System mapping: `/analysis/submersive/amuse-system-mapping-2026-03-04.md`
- Brand discovery: `/analysis/submersive/brand-discovery-report-2026-03-04.md`
- Scoping call agenda: `/analysis/submersive/scoping-call-agenda-2026-03-05.md`
- Data layer: `/analysis/submersive/data/` (YAML files for all structured information)

---

## The Client
- **Company:** Submersive (submersive.com)
- **Concept:** Premium immersive bathhouse — thermal modalities enhanced by immersive art + neuroaesthetics
- **Location:** 901 Barton Springs, Austin TX — 25K sq ft total (14K POC + 15K expansion)
- **Soft Launch:** March 2027 · **Grand Opening:** May 2027
- **Press:** Forbes, Fast Company (repositioning away from "Trippy Spa of the Future" framing)

---

## Key Contacts
| Name | Role | Email | Phone |
|------|------|-------|-------|
| **Chris Mora** | COO | chris@submersive.com | 650-740-4121 |
| **Corvas Brinkerhoff** | Founder/CEO | corvas@submersive.com | — |

*See `data/submersive-team.yaml` for full team structure and advisors.*

---

## Amuse's Proposed Role
**Marketing Lead + Tech Stack Architect in the SEAL Team Six:**
- **Jee Jung:** Strategy, content, community, brand voice, social relaunch
- **Kam Kafi** (also "Cam" in proposal): Tech stack, CRM, payment, LP, automation, future wearables

**NOT in scope:** PR (Didi/Julie/Jen), Design (Eoghan/Nikolai), Legal (Ryan/Darwin)

See `/analysis/submersive/amuse-system-mapping-2026-03-04.md` for full Five Ingredients framework applied to Submersive.

---

## GTM Spine (5 Phases in Spring 2026)

All five phases compressed into March–May 2026 (hard deadline for soft launch prep).

| Phase | Window | Focus | Activities |
|-------|--------|-------|------------|
| **BUILD** | Early March | Foundation, brand system, infrastructure | Finalize brand, lock membership tiers, set up tech stack |
| **SEED** | Mid-March | Desire, scarcity, insider access | Launch waitlist, reveal artifacts, SXSW activations |
| **SELL** | Late March → April | Founding membership presale | Email campaigns, conversion optimization, social proof |
| **OPEN** | Early May | Sold out before doors open | Soft launch event, founding member access begins |
| **AMPLIFY** | May onwards | Post-launch flywheel | Growth acceleration, retention optimization |

**Critical Path Dates:**
- Scoping call: March 5–6 ✓ (decisions made)
- Tech sprint: March 9–23 (begin immediately)
- Waitlist launch: March 30
- Presale launch: Mid-April 2026
- Construction ready: July 2026
- Soft launch: March 2027
- Grand opening: May 2027

*Full timeline with decision points: See `data/submersive-timeline.yaml`.*

---

## Founding Membership Tiers (Confirmed)

| Tier | Quantity | Price | Benefits |
|------|----------|-------|----------|
| **Founding Member** | 500 | $399/yr or $699/2-yr | Priority booking 48hr, 10% off, soft launch invite, thermal vessel artifact |
| **Founding Circle** | 100 (nomination only) | $1,499/yr or $3,500 lifetime | Reserved slot, 15% off + F&B at cost, 12-visit quarterly punch pass, private event/yr, name recognition |

**Revenue Potential:** $349K+ presale (conservative).

*Unit economics, business model, and CAC targets: See `data/submersive-business.yaml`.*

---

## Recommended Tech Stack

| Layer | Purpose | Tools |
|-------|---------|-------|
| **Waitlist** | Capture demand | Beehiiv · Webflow |
| **CRM** | Segment & nurture | Klaviyo |
| **Payment** | Presale transactions | Stripe + Memberful |
| **Admissions** | Pre-opening ticketing | Tock |
| **Community** | Founding member engagement | Geneva |
| **Analytics** | Measurement & optimization | GA4 + Segment |

**Note:** Founding member relationship owned directly by Submersive (NOT through Fever). Fever handles general admissions only.

*Complete data flows and implementation timeline: See `data/submersive-tech-stack.yaml`.*

---

## Brand Positioning

**FROM:** "Trippy Spa of the Future" (psychedelic risk)
**TO:** Science-based, historically-rooted immersive wellness (neuroaesthetics anchor)

**Key Statistics:**
- 67% Alzheimer's risk reduction (sauna)
- 42% all-cause mortality reduction (4-7x/week)
- 300% dopamine boost (cold plunge)

**Content Pillars:**
1. Submersive vision
2. Historical bathing cultures
3. Corvas's journey (Meow Wolf → Submersive)
4. Scientific backing

**Meow Wolf Positioning:** Phased approach — background during BUILD, foreground during SELL (Corvas's decision).

*Full brand discovery and messaging details: See `/analysis/submersive/brand-discovery-report-2026-03-04.md` and `data/submersive-strategy.yaml`.*

---

## Amuse's Five Ingredients (for Submersive)

Each ingredient tailored to the BUILD → SELL → OPEN phases:

| Ingredient | Lead | Primary Phases | Key Deliverables |
|-----------|------|---|---|
| **Chief Storyteller** | Jee | BUILD, SEED | Brand reposition, content pillars, social relaunch |
| **Growth Driver** | Jee | SELL | Presale funnel, conversion mechanics, revenue targets |
| **Innovation Catalyst** | Jee | SEED, SELL | Physical artifacts, SXSW activations, influencer program |
| **Capability Builder** | Kam | BUILD (sprint) | Tech stack, CRM automation, analytics, future wearables |
| **Customer Champion** | Jee + Kam | All phases | Social media, community platform, member experience |

*Full framework application: See `/analysis/submersive/amuse-system-mapping-2026-03-04.md`.*

---

## Amuse Team
- **Jee Jung** (jee@amuse.us, 514-348-6799): Strategy, content, brand voice, community
- **Kam Kafi** (k@amuse.us): Tech stack, analytics, platform setup

*Full team structure including advisors and partners: See `data/submersive-team.yaml`.*

---

## Open Decisions (as of March 6)
✓ Engagement structure (Option A retainer confirmed)
✓ Founding membership tiers + pricing (confirmed)
⏳ Visual brand assets — build as we go (confirmed)
⏳ Meow Wolf positioning (phased approach — confirmed)
⏳ Presale date: Mid-April hard target or contingent (firm timeline to be locked March 7)

---

## Data Layer
All structured information is stored in YAML format for programmatic reuse:

```
analysis/submersive/data/
├── submersive-timeline.yaml      (GTM phases, critical dates, milestones)
├── submersive-business.yaml      (Founding tiers, revenue model, unit economics)
├── submersive-team.yaml          (Amuse + Submersive + advisors)
├── submersive-strategy.yaml      (Five Ingredients framework, positioning)
└── submersive-tech-stack.yaml    (Tools, data flows, implementation timeline)
```

This layer enables creating multiple outputs (decks, playbooks, specs) from a single source of truth.
