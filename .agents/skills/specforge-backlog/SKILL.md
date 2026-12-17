---
name: specforge-backlog
description: Apply SpecForge issue codes and fields when writing GitHub issues, referencing them locally or refreshing the generated backlog.
---

# SpecForge backlog

## Create or update an issue

Apply [github-issue-authoring](../../../.skills/github-issue-authoring/SKILL.md)
and its matching canonical final template. No local issue templates.
Keep titles short. Use the actual issue number padded to at least three
digits (`SFT-NNN: Short title` for debt) after the local prefix (`SFB` bug, `SFF` feature, `SFT` debt,
`SFD` documentation, `SFI` investigation). Keep details in the body.

Use `bug`, `enhancement` and `tech-debt` for defects, features and debt
respectively. Every open bug requires `Severity` (critical, high, medium or
low). All other open items require `Priority` (P0–P3).

## Reference or cache

Include the issue number and full GitHub URL in local file references.
Keep `doc/` for roadmaps, architecture, reference and planning. The only
local open-work cache is `doc/github-backlog.md`. Generate it on demand
with `node tools/sync-github-backlog.js`. Never edit it by hand or create
separate registries by type or state. Keep the [generator](../../../tools/sync-github-backlog.js)
aligned with the [shared template](../../../../ai-skills-shared/rules/conventions/sync-github-backlog.js).
