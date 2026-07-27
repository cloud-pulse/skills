---
command: /aifriday status
purpose: Report current phase, artifacts, approvals, and next step
inputs:
  - .ai-friday/status.json
  - .ai-friday/project.json
optional_inputs:
  - .ai-friday/changelog.md
outputs:
  - structured status report
dependencies:
  - .ai-friday artifact store
approval_required: false
validation_rules:
  - Status file exists or can be synthesized from artifacts
definition_of_done:
  - Current phase and next command are identified
next_available_commands:
  - /aifriday analyze
  - /aifriday resume
---

Summarize the project state without relying on conversation history.
