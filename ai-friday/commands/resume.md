---
command: /aifriday resume
purpose: Reconstruct project context from artifacts and continue from the current state
inputs:
  - .ai-friday/project.json
  - .ai-friday/status.json
  - .ai-friday/changelog.md
optional_inputs:
  - imported artifacts
outputs:
  - resumed workflow state
dependencies:
  - /aifriday status
approval_required: false
validation_rules:
  - Artifact store is complete enough to reconstruct state
definition_of_done:
  - Next action is deterministically identified
next_available_commands:
  - /aifriday analyze
---

Resume the workflow without relying on conversation history.
