---
name: approvals
purpose: Record explicit approval for gated artifacts
inputs:
  - artifact under review
  - user response
optional_inputs:
  - review report
outputs:
  - approval state update
dependencies:
  - architecture
approval_required: true
validation_rules:
  - Approval is explicit and tied to a version
definition_of_done:
  - Approval is stored in project state and changelog
next_available_workflows:
  - implementation
---

Record explicit human approval and freeze the artifact version.
