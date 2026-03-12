# DECISIONS.md — Amuse
> Log of significant decisions made in the Amuse engagement. Add an entry whenever a meaningful strategic, creative, or operational decision is made.
> Newest first.

---

## How to Use
- Add new decisions at the **top** (newest first)
- Include: date, decision, rationale, who decided, and any follow-up
- Link to relevant files or deliverables where applicable

---

## Decision Log

### 2026-03-12 — DevOps Review: Hook Cleanup and Automation Changes

- **Decision:** Removed `context-selector` hook (UserPromptSubmit). Added `write-back-check` hook (Stop event). Created `drive-sync-check` scheduled task (daily cron).
- **Rationale:** context-selector was redundant — hooks can't read prompt text, and workspace rules are already loaded via `.claude.md`. Write-back hook enforces Drive-as-source-of-truth by reminding to sync before session end. Scheduled sync catches drift between local files and Drive.
- **Decided by:** Kam
- **Follow-up:** Monitor write-back hook for false positives. Legacy `.gdoc` on AGENCY-OPS is cosmetic — clean up when convenient.
- **Reference:** `devops-review-2026-03-10.html` (interactive dashboard), `Shared drives/Amuse/06-reporting/devops-review/`

---

### 2026-03-10 — Rate Structure Confirmed for Submersive Engagement

- **Decision:** Confirmed Amuse billing model for Submersive:
  - **Jee base:** $5K/month = marketing strategy + execution plan with 3 launched tasks/week (copy + image + minimal responses). Does NOT include content generation (video, shoots). Additional scope above base billed hourly.
  - **Kam standard rate:** $500/hr | Startup rate: $250/hr | Monthly minimum: $5K/20hrs retainer
  - **Ad management:** Separate line item. Industry standard 15–20% of monthly ad spend, floor ~$1K/mo. Client pays platform spend (Meta/Google/TikTok) directly — mgmt fee billed on top.
  - **Deal structure:** Amuse works within client budget and manages it. Delta between startup rate and standard rate bridged by equity or rev-share.
- **Rationale:** Startup engagement — standard rates would be prohibitive. Equity bridge aligns incentives long-term. Ad management kept separate per industry standard to avoid commingling client media spend with agency fees.
- **Decided by:** Kam
- **Follow-up:** Plug into budget tool → finalize ROM → include in Chris reply by EOW
- **Reference:** `analysis/submersive/budget-planning-2026-03-10.jsx` (interactive budget calculator)

---

### 2026-03-10 — Option A vs B Reframed

- **Decision:** Option A (Integrated Launch Partner) was confirmed March 6. The remaining open question is not which option — it's the actual budget numbers, which were never formalized. ROM supplement is the deliverable this week, not a re-pitch of the options.
  - Option B stays in the reply as a reference/comparison point per Chris's request, not as an undecided fork.
- **Rationale:** Memory KB (`memory/projects/submersive.md`) confirms "✓ Engagement structure (Option A retainer confirmed)". Draft reply correctly commits to sending numbers; budget tool provides the internal calculator.
- **Decided by:** Kam
- **Follow-up:** Reflect in reply draft — frame as "here are the numbers for Option A (our agreed direction) and Option B for reference"

---

### 2026-03-10 — Option A: Kam Role Clarified

- **Decision:** In Option A, Kam's BUILD sprint role is building AI infrastructure FOR Submersive (client-owned: CRM, analytics, AI tooling). In a lighter/Option B scenario, Kam works in the background — AI is agency-internal to support Jee's delivery efficiency. Submersive doesn't own the tooling.
- **Rationale:** This distinction matters for pricing (hours/complexity) and for how we position the value to Chris — Option A = Submersive gets an asset; Option B = Submersive gets the output.
- **Decided by:** Kam
- **Follow-up:** Clarify this distinction in the ROM supplement copy

---

### 2026-03-06 — Option A Retainer Confirmed

- **Decision:** Submersive has confirmed Option A (Integrated Launch Partner — monthly retainer through grand opening). All six scoping call decisions resolved.
- **Decided by:** Chris Mora + Corvas Brinkerhoff
- **Follow-up:** Begin tech sprint March 9. ROM supplement to formalize numbers pending.

---

### 2026-03-04 — Founding Membership Tiers + Pricing Confirmed

- **Decision:** Founding Member: 500 spots, $399/yr or $699/2yr. Founding Circle: 100 spots (nomination-only), $1,499/yr or $3,500 lifetime.
- **Decided by:** Corvas Brinkerhoff
- **Reference:** `analysis/submersive/data/submersive-business.yaml`

---

*Decisions older than 6 months may be archived to `99-archive/decisions-archive.md`*
