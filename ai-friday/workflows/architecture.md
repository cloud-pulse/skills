---
name: architecture
purpose: Design the target system structure and constraints
inputs:
  - approved requirements artifact
optional_inputs:
  - analysis notes
outputs:
  - architecture.vN.md
dependencies:
  - requirements
approval_required: true
validation_rules:
  - Clean Architecture and stack constraints are satisfied
definition_of_done:
  - Architecture is versioned and ready for approval
next_available_workflows:
  - approvals
  - implementation
---

Design the approved solution structure.
