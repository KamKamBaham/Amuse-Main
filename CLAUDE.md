# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

This is the Submersive × Amuse engagement repository — a content and strategy worktree, not a software project. No build/lint/test commands apply. The "codebase" is a structured information architecture for the Submersive client engagement (premium immersive bathhouse, Austin TX, opening Spring 2027).

The workspace-level CLAUDE.md (loaded automatically) has people, terms, and project context. This file covers the repo's information architecture.

## Three-Layer Information Architecture

All information flows through a deliberate structure:

| Layer | Location | Role |
|-------|----------|------|
| **Data Layer** | `analysis/submersive/data/*.yaml` | Canonical facts — single source of truth |
| **Knowledge Base** | `memory/projects/submersive.md` | Quick reference, pulls from YAML, no duplication |
| **Narrative Analysis** | `analysis/submersive/*.md` | Context, reasoning, deep research |

**Output regeneration** is driven by `analysis/submersive/metadata-mapping.yaml`, which maps each output type to its required YAML sources.

## Update Workflow

When a decision is made or information changes:

1. Update the relevant YAML file in `analysis/submersive/data/`
2. Validate syntax: `python3 -c "import yaml; yaml.safe_load(open('data/submersive-business.yaml'))"`
3. Update `memory/projects/submersive.md` to reflect the change
4. Check `metadata-mapping.yaml` to identify which outputs are affected
5. Regenerate affected outputs
6. Commit data layer changes separately from output/presentation changes

## YAML Data Files

| File | Domain | Update When |
|------|--------|-------------|
| `submersive-timeline.yaml` | GTM phases, dates, milestones | After calls, timeline changes |
| `submersive-business.yaml` | Tiers, pricing, revenue model, unit economics | After business model confirmation |
| `submersive-team.yaml` | All stakeholders, RACI | As team composition changes |
| `submersive-strategy.yaml` | Five Ingredients framework, brand positioning | After brand discovery or strategy pivot |
| `submersive-tech-stack.yaml` | Tools, integrations, data flows | As tech stack evolves |

## Key Paths

```
analysis/submersive/data/     ← YAML canonical data layer
analysis/submersive/          ← Narrative analysis (brand discovery, scoping, capacity)
analysis/submersive/metadata-mapping.yaml  ← Output-to-data source map
memory/projects/submersive.md ← Consolidated KB (read this first for context)
deliverables/                 ← Final outputs (proposal, status reports)
HANDOFF.md                    ← Project onboarding and situation brief
```

## Output Generation

New outputs are created by:
1. Defining the output type in `metadata-mapping.yaml` with required data sources
2. Generating the output file pulling from the specified YAML files
3. Linking from `memory/projects/submersive.md`

Existing output types: `deck_slides`. Planned: `one_pager_presale`, `implementation_playbook`, `investor_spec_sheet`, `brand_playbook`, `capacity_and_resource_plan`.

## Git Conventions

- Commit YAML data layer changes separately from output/presentation changes
- This keeps data layer history clean and diffable
- Reference outputs by their data sources in commit messages
