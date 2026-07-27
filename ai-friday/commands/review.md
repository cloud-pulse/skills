---
command: /aifriday review
purpose: Run the quality review against generated artifacts and standards
inputs:
  - generated artifacts
  - review checklist
optional_inputs:
  - architecture review report
outputs:
  - review.vN.md
dependencies:
  - /aifriday backend
  - /aifriday frontend
approval_required: false
validation_rules:
  - Review checklist is current
definition_of_done:
  - Issues are classified and dispositioned
next_available_commands:
  - /aifriday docs
  - /aifriday architecture
---

Evaluate the project against the operating standards.
