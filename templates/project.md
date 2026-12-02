---
title: "{{PROJECT_NAME}} Project Index"
tags: [project]
status: initializing
last_reviewed: "{{DATE}}"
---

# {{PROJECT_NAME}}

- Engineering OS version: `{{OS_VERSION}}`

## Product intent

- Outcome: Pending discovery
- Users/actors: Unknown
- Current phase: Initialization
- Evolution: Vision -> coherent MVP -> evidence-driven later phases

## Product owner

- Technical background: Unknown (assume non-technical; explain by product
  consequence)

## Scale and quality profile

Derived during initialization from plain-language answers; see `system-design`.

- Expected users (launch / one year): Unknown
- Peak pattern: Unknown
- Data stored and growth: Unknown
- Tolerable downtime / data loss: Unknown
- Sensitive data, compliance, or customer security reviews: Unknown
- Hosting budget: Unknown (human-owned)
- AI usage budget: Unknown (human-owned; for example monthly plan or spend limit)
- Design headroom: ~10x expected load
- First likely bottleneck: Unknown
- Product type(s): Unknown
- Devices and usage conditions: Unknown
- Delivery pipeline (checks, previews, deploy approval): Not set up
- People with access (code, hosting, accounts): Unknown
- Controls in force: Not set (derived from the facts above; see system-design project foundation)

## Sources of truth

| Topic | Authority | Status |
| --- | --- | --- |
| Product intent | Human product owner | pending |
| Current behavior | Code and executable configuration | inspect |
| Original artifacts | `source/` | inspect |

## Current state

- Readiness: Not assessed
- Active objective: Initialize from repository and source artifacts
- Known blockers: Unknown

## Technical map

- Stack: Unknown
- Code locations: Unknown
- Build/test commands: Unknown
- Environments: Unknown
- Deployment/rollback: Unknown

## Durable records

- Requirements: create in `docs/requirements/` only when useful
- Decisions: create in `docs/decisions/` for consequential choices
- Lessons: create in `docs/lessons/` for durable, non-obvious learning
- Debt: create in `docs/debt/` for material compromises
- Project constitution: create from `templates/constitution.md` only when the
  project has important non-negotiable invariants beyond `AGENTS.md`
- UI foundation: create from `templates/ui-foundation.md` only for a user-facing
  product where a compact design-system index will prevent inconsistency
- Services and accounts: [SERVICES](SERVICES.md) (owner-owned; costs; renewals)
- Glossary: create `GLOSSARY.md` from `templates/glossary.md` when terms recur
- Runbook: create `RUNBOOK.md` from `templates/runbook.md` before launch
- Current handoff: [CURRENT](../handoffs/CURRENT.md)

## Capabilities relevant to this project

| Capability | Evidence | Approval/limits |
| --- | --- | --- |
| Repository files | Current agent can inspect workspace | Follow host sandbox |

## Open decisions

- Complete project initialization and readiness assessment.
