---
name: handoff
purpose: Build a self-contained continuation package for another assistant
inputs:
  - approved artifacts
  - project state
optional_inputs:
  - open questions
outputs:
  - portable handoff prompt
dependencies:
  - presentation
approval_required: false
validation_rules:
  - Handoff contains all required project context
definition_of_done:
  - Another assistant can continue without chat history
next_available_workflows:
  - analysis
---

Package the project state for deterministic continuation.
