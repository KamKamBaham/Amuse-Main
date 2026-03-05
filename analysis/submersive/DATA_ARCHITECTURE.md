# Submersive Information Architecture

## Overview

This directory contains a three-layer information system for the Submersive engagement:

1. **Data Layer (YAML)** — Canonical, structured facts
2. **Knowledge Base (Memory)** — Quick reference and memory search
3. **Narrative Analysis** — Context, reasoning, deep research

All outputs (deck slides, one-pagers, playbooks, specs) are generated from the data layer using the metadata mapping.

---

## Layer 1: Data Layer (YAML Files)

### Purpose
Canonical, machine-readable facts that can be queried, versioned, and reused across multiple outputs.

### Files
Located in `/analysis/submersive/data/`:

| File | Contains | Owner | Update Frequency |
|------|----------|-------|------------------|
| `submersive-timeline.yaml` | GTM phases, critical dates, milestones, decision points | Kam | After calls/timeline changes |
| `submersive-business.yaml` | Founding tiers, pricing, revenue model, unit economics, CAC | Kam | After business model confirmation |
| `submersive-team.yaml` | Amuse team, Submersive core team, advisors, external partners, RACI | Kam | As team composition changes |
| `submersive-strategy.yaml` | Five Ingredients framework, brand positioning, phase alignment | Jee | After brand discovery or strategy pivot |
| `submersive-tech-stack.yaml` | Tools, integrations, data flows, implementation timeline, metrics | Kam | As tech stack evolves |

### Usage
```yaml
# To reference in output generation:
load(data/submersive-timeline.yaml)  → extract gmt_spine.phases
load(data/submersive-business.yaml)  → extract founding_membership.tiers
```

### Version Control
- All YAML files are committed to git
- Diffs show exactly what changed and when
- Historical versions available via git log

---

## Layer 2: Knowledge Base (Memory)

### Purpose
Single hub for quick reference, memory search, and session handoff.

### File
`/memory/projects/submersive.md`

### What It Does
- **Pulls** structured facts from YAML files (no duplication)
- **Summarizes** narrative findings from analysis files
- **Stays scannable** as a 168-line quick-reference card
- **Feeds** memory_search queries for discovery

### Update Protocol
After calls, decisions, or phase completions:
1. Update relevant YAML file(s) in `/data/`
2. Regenerate `/memory/projects/submersive.md` to reflect changes
3. Commit both

### Example
```markdown
# Founding Membership Tiers (Confirmed)

| Tier | Quantity | Price | Benefits |
...

*Full business model: See `data/submersive-business.yaml`.*
```

---

## Layer 3: Narrative Analysis (Markdown Documents)

### Purpose
Context, reasoning, deep research — sources of truth for understanding decisions.

### Files
Located in `/analysis/submersive/`:

| File | Contains | Status |
|------|----------|--------|
| `amuse-system-mapping-2026-03-04.md` | Five Ingredients framework applied to Submersive | Reference document |
| `brand-discovery-report-2026-03-04.md` | Brand voice, positioning, messaging themes | Reference document |
| `scoping-call-agenda-2026-03-05.md` | Call structure, decision points, next actions | Completed |
| `capacity-plan-2026-03-04.md` | Resource allocation across phases | Amuse internal |

### Usage
- Read for understanding and context
- Referenced from memory KB with `See X.md`
- Updated after calls/discoveries
- Not duplicated into YAML (YAML is source of truth for facts)

---

## Metadata Mapping

### Purpose
Maps output types to their required data sources, enabling reuse and regeneration.

### File
`metadata-mapping.yaml`

### How It Works

**Current Outputs:**
- `deck_slides` → requires timeline.yaml + business.yaml + strategy.yaml

**Future Outputs:**
- `one_pager_presale` → requires timeline.yaml + business.yaml + strategy.yaml
- `implementation_playbook` → requires timeline.yaml + strategy.yaml + tech-stack.yaml + team.yaml
- `investor_spec_sheet` → requires business.yaml + timeline.yaml + team.yaml + strategy.yaml
- `brand_playbook` → requires strategy.yaml + timeline.yaml + team.yaml
- `capacity_and_resource_plan` → requires timeline.yaml + strategy.yaml + tech-stack.yaml

### Refresh Triggers
When updating YAML files, check which outputs depend on them and regenerate if needed.

Example:
```
Update: submersive-business.yaml (presale tiers finalized)
Affects:
  - deck_slides (Slide 3: Membership Tiers)
  - one_pager_presale (tier table)
  - investor_spec_sheet (revenue section)
Regenerate: All three
```

---

## Workflow: Adding/Updating Information

### Scenario 1: Tiers Get Finalized
1. Update `data/submersive-business.yaml` with confirmed tiers, pricing, benefits
2. Run YAML validation: `python3 -c "import yaml; yaml.safe_load(open('data/submersive-business.yaml'))"`
3. Update `memory/projects/submersive.md` → Founding Membership Tiers section
4. Regenerate `deck_slides` (Slide 3)
5. Regenerate `one_pager_presale` (if exists)
6. Commit: `git add data/submersive-business.yaml memory/projects/submersive.md analysis/submersive/deck-viewer.html`

### Scenario 2: New Decision in Call
1. Update relevant YAML file(s)
2. Update corresponding analysis file with context/reasoning
3. Update memory KB with summary
4. Identify which outputs are affected (check metadata-mapping.yaml)
5. Regenerate affected outputs
6. Commit all changes

### Scenario 3: New Output Needed
1. Define the output type in `metadata-mapping.yaml`
2. Specify required data sources
3. Create output from YAML sources
4. Commit output file
5. Link from memory KB

---

## File Organization

```
analysis/submersive/
├── data/                          ← YAML canonical data layer
│   ├── submersive-timeline.yaml
│   ├── submersive-business.yaml
│   ├── submersive-team.yaml
│   ├── submersive-strategy.yaml
│   └── submersive-tech-stack.yaml
├── deck-viewer.html               ← Slide output (generated from data)
├── amuse-system-mapping-2026-03-04.md    ← Narrative context
├── brand-discovery-report-2026-03-04.md  ← Brand research
├── scoping-call-agenda-2026-03-05.md     ← Call planning
├── metadata-mapping.yaml          ← Output-to-data mapping
├── DATA_ARCHITECTURE.md           ← This file
└── capacity-plan-2026-03-04.md    ← Resource planning
memory/
└── projects/submersive.md         ← Consolidated KB (pulls from data/)
deliverables/
├── Amuse_x_Submersive_Proposal_2026-03-04.docx
└── Amuse_x_Submersive_Proposal_v2_2026-03-04.docx
```

---

## Benefits of This Structure

| Benefit | How It Works |
|---------|-------------|
| **Single Source of Truth** | Update YAML → all outputs using that data are regenerated |
| **No Duplication** | Memory KB references YAML, doesn't duplicate it |
| **Reusability** | Create new outputs by just writing the metadata mapping |
| **Auditability** | Git history shows exactly what changed and when |
| **Scalability** | Add new outputs without touching existing files |
| **Handoff-Friendly** | New team member reads this doc + memory KB to get up to speed |
| **Automation-Ready** | Clear structure for future script-based output generation |

---

## FAQ

**Q: Where do I add new information about Submersive?**
A: Determine which domain it belongs to (timeline, business, team, strategy, tech), update the corresponding YAML file, then update memory KB.

**Q: How do I know if a change affects other outputs?**
A: Check `metadata-mapping.yaml`. Find your YAML file, see which outputs depend on it.

**Q: Can I edit the narrative analysis files?**
A: Yes. They're living documents. Update after calls, add context, reference from them in memory KB.

**Q: What if the YAML structure needs to change?**
A: Update the YAML file, validate syntax, update affected outputs and metadata mapping, commit together.

**Q: How do I create a new output type?**
A: (1) Add entry to `metadata-mapping.yaml` specifying required data; (2) Create the output file pulling from YAML sources; (3) Update memory KB to reference it.

---

## Next Steps

1. ✅ Data layer created (5 YAML files)
2. ✅ Memory KB consolidated and updated
3. ✅ Metadata mapping defined
4. ⏳ Generate first set of outputs (one-pager, playbook, spec sheet)
5. ⏳ Build automation script (optional future)

---

*Last updated: 2026-03-05*
*Maintained by: Kam Kafi*
