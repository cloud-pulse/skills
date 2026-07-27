---
name: implementation
purpose: Decompose approved architecture into executable tasks
inputs:
  - approved architecture artifact
optional_inputs:
  - scope constraints
outputs:
  - implementation-plan.vN.md
dependencies:
  - approvals
approval_required: true
validation_rules:
  - Tasks are concrete and dependency ordered
definition_of_done:
  - Implementation plan is versioned and ready for approval
next_available_workflows:
  - backend
  - frontend
---

Translate architecture into work items.
