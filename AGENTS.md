# SpecForge.AI

Read [.wiki/index.md](.wiki/index.md) before broad exploration. Apply
[shared rules](../ai-skills-shared/AGENTS.md) at their source. Keep only
explicit local differences here.

Track repository work in GitHub Issues. Never create, import, advance, approve,
regress or maintain this project's development stories in `.specs/**`.
Those files are engine data, fixtures or evidence. Only `specforge-ai-central`
may host SpecForge workflow artifacts for developing SpecForge itself.

## Select by operation

Read each matching skill before its step. Reuse unchanged instructions when
the task spans several steps.

- Issue creation or update, backlog cache or tracker references → [SpecForge backlog](.agents/skills/specforge-backlog/SKILL.md).
- SDD engineering workflow → [phase agents](.codex/skills/sdd-phase-agents/SKILL.md).
- Phase outputs or internal model tasks → [response contracts](.agents/skills/specforge-model-output/SKILL.md).
- VS Code, webviews, portal, other interactive flows, workflow rendering, browser bridges or runtime entrypoints → [frontend and runtime guardrails](.codex/skills/specforge-frontend-runtime-guardrails/SKILL.md). Keep UI evidence for interactive changes or explain why it is unavailable.
- Compilation, equivalent validation milestones or functional task/subtask completion → [functional commit and version bump](.codex/skills/functional-commit-version-bump/SKILL.md).
  Apply `compilation-count` before compiling. Never defer the separate bump.

For production changes add or adjust tests where feasible, explain omissions
and run the narrowest meaningful validation. Local runtime variables come
from the `.env` referenced by `.vscode/launch.json`. Duplicate them in launch
settings, tasks or tracked config only for an explicit exceptional need.
Write technical articles for GitHub Pages or public docs in English unless
the user requests otherwise.

## Priority Order

1. System or tool-session instructions.
2. Provider-specific instructions (`CLAUDE.md`, `COPILOT.md`, `CODEX.md`, `.codex/AGENTS.md`).
3. This `AGENTS.md` file.
4. `../ai-skills-shared/AGENTS.md`.
5. Applicable shared skills in `../ai-skills-shared/.shared-skills/skills/*`.
6. The user prompt for the current task.

<!-- ai-skills-bootstrap:begin -->
## Shared skills

Read `.skills/index.md` to discover the shared skills selected for this repository.
Load only the adapter relevant to the current task.
Canonical source: `../ai-skills-shared`.
<!-- ai-skills-bootstrap:end -->
