---
command: /aifriday export
purpose: Package artifacts for handoff outside the current assistant session
inputs:
  - approved artifacts
  - changelog
optional_inputs:
  - deployment notes
outputs:
  - export package
  - handoff prompt
dependencies:
  - /aifriday presentation
approval_required: false
validation_rules:
  - Export includes current artifact versions and state
definition_of_done:
  - Package can be consumed without prior chat history
next_available_commands:
  - /aifriday resume
---

Package the project for transfer to another assistant.
