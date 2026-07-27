---
name: review
purpose: Evaluate generated artifacts against standards and checklist items
inputs:
  - generated artifacts
  - review checklist
optional_inputs:
  - architecture review report
outputs:
  - review.vN.md
dependencies:
  - backend
  - frontend
approval_required: false
validation_rules:
  - All checklist sections are evaluated
definition_of_done:
  - Issues are classified and next action is clear
next_available_workflows:
  - documentation
  - architecture
---

Review quality, compliance, and readiness.
