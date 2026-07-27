---
command: /aifriday init
purpose: Bootstrap the AI-Friday project state and canonical artifact store
inputs:
  - workspace root
optional_inputs:
  - existing repository files
outputs:
  - .ai-friday/project.json
  - .ai-friday/status.json
  - .ai-friday/changelog.md
dependencies: []
approval_required: false
validation_rules:
  - Workspace is writable
  - Canonical artifact directory can be created
definition_of_done:
  - Project state exists and initial inventory is captured
next_available_commands:
  - /aifriday import
  - /aifriday analyze
---

Initialize the operating system and record the first project state.
