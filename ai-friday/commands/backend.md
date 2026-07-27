---
command: /aifriday backend
purpose: Generate or analyze backend artifacts from the approved plan
inputs:
  - implementation plan
  - backend source code or design context
optional_inputs:
  - API contract
outputs:
  - backend-analysis.vN.md
  - backend implementation artifacts
dependencies:
  - /aifriday implementation
approval_required: false
validation_rules:
  - Backend scope is explicit
definition_of_done:
  - Backend scope is either analyzed or generated against the plan
next_available_commands:
  - /aifriday frontend
  - /aifriday review
---

Handle backend-focused work as an independent command.
