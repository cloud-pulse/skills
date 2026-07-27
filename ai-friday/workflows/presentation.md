---
name: presentation
purpose: Summarize the project for stakeholder communication
inputs:
  - documentation artifacts
optional_inputs:
  - project summary
outputs:
  - presentation.vN.md
dependencies:
  - documentation
approval_required: false
validation_rules:
  - Slides cover solution, architecture, and next steps
definition_of_done:
  - Presentation is portable and complete
next_available_workflows:
  - handoff
---

Create a concise stakeholder presentation.
