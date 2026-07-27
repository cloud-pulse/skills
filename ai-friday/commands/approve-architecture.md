---
command: /aifriday approve architecture
purpose: Mark a specific architecture version as approved
inputs:
  - architecture artifact
optional_inputs:
  - review report
outputs:
  - approval status update
dependencies:
  - /aifriday review architecture
approval_required: true
validation_rules:
  - Approval is explicit
definition_of_done:
  - Approved architecture version is recorded in status and changelog
next_available_commands:
  - /aifriday implementation
---

Record explicit approval for the selected architecture version.
