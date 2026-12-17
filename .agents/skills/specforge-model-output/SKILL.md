---
name: specforge-model-output
description: Define or review SpecForge phase response formats, generated artifacts and internal model task contracts.
---

# SpecForge model output

- Every workflow phase must declare its expected model response format in the phase artifact contract.
- Workflow phases must request the complete Markdown artifact directly and must not persist a generated JSON artifact.
- Internal model tasks must also use Markdown contracts instead of JSON.
- Current Markdown phases: refinement, spec, technical design, implementation, review, release approval, and PR preparation.
