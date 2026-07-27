---
command: /aifriday architecture
purpose: Produce a versioned system architecture artifact
inputs:
  - approved requirements artifact
optional_inputs:
  - repository constraints
outputs:
  - architecture.vN.md
  - architecture diagram
dependencies:
  - /aifriday requirements
approval_required: true
validation_rules:
  - Requirements are approved
  - Clean Architecture constraints are satisfied
definition_of_done:
  - Architecture is versioned and ready for explicit approval
next_available_commands:
  - /aifriday approve architecture
  - /aifriday implementation
---

Design the target system using the approved requirements.
