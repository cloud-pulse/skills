---
name: intake
purpose: Identify available artifacts and normalize the starting point
inputs:
  - user-provided problem statement
  - uploaded files
optional_inputs:
  - existing repository files
outputs:
  - artifact inventory
  - phase detection summary
dependencies: []
approval_required: false
validation_rules:
  - Available artifacts are classified
definition_of_done:
  - Starting point is known without conversation history
next_available_workflows:
  - normalization
  - requirements
  - analysis
---

Detect what exists and where the project should begin.
