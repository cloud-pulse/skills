---
command: /aifriday review architecture
purpose: Review architecture against framework standards before approval
inputs:
  - architecture artifact
optional_inputs:
  - review checklist
outputs:
  - architecture review report
dependencies:
  - /aifriday architecture
approval_required: false
validation_rules:
  - Architecture is current and versioned
definition_of_done:
  - Issues are categorized and next action is clear
next_available_commands:
  - /aifriday approve architecture
  - /aifriday architecture
---

Review architecture for correctness, maintainability, and readiness.
