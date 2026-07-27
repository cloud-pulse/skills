---
command: /aifriday requirements
purpose: Produce or refine requirements artifacts
inputs:
  - problem statement
  - imported requirements sources
optional_inputs:
  - product notes
outputs:
  - requirements.vN.md
  - requirements analysis notes
dependencies:
  - /aifriday analyze
approval_required: true
validation_rules:
  - Problem statement is present or inferred from imports
  - Open questions are listed
definition_of_done:
  - Requirements are versioned and ready for approval
next_available_commands:
  - /aifriday architecture
---

Convert raw intent into a versioned requirements artifact.
