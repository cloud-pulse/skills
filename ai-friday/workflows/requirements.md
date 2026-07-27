---
name: requirements
purpose: Define or refine project requirements
inputs:
  - normalized artifacts
optional_inputs:
  - business constraints
outputs:
  - requirements.vN.md
dependencies:
  - normalization
approval_required: true
validation_rules:
  - Problem statement and user needs are explicit
definition_of_done:
  - Requirements are versioned and ready for approval
next_available_workflows:
  - analysis
  - architecture
---

Create the canonical requirements artifact.
