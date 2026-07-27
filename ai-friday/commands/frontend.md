---
command: /aifriday frontend
purpose: Generate or analyze frontend artifacts from the approved plan
inputs:
  - implementation plan
  - frontend source code or design context
optional_inputs:
  - design system reference
outputs:
  - frontend-analysis.vN.md
  - frontend implementation artifacts
dependencies:
  - /aifriday implementation
approval_required: false
validation_rules:
  - Frontend scope is explicit
definition_of_done:
  - Frontend scope is either analyzed or generated against the plan
next_available_commands:
  - /aifriday review
---

Handle frontend-focused work as an independent command.
