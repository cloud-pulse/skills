---
name: backend
purpose: Analyze or generate backend artifacts
inputs:
  - implementation plan
optional_inputs:
  - backend source repository
outputs:
  - backend-analysis.vN.md or backend implementation artifacts
dependencies:
  - implementation
approval_required: false
validation_rules:
  - Backend scope is explicit
definition_of_done:
  - Backend work is aligned to the approved plan
next_available_workflows:
  - frontend
  - review
---

Handle backend scope independently.
