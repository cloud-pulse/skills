---
name: frontend
purpose: Analyze or generate frontend artifacts
inputs:
  - implementation plan
optional_inputs:
  - frontend source repository
outputs:
  - frontend-analysis.vN.md or frontend implementation artifacts
dependencies:
  - implementation
approval_required: false
validation_rules:
  - Frontend scope is explicit
definition_of_done:
  - Frontend work is aligned to the approved plan
next_available_workflows:
  - review
---

Handle frontend scope independently.
