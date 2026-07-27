---
command: /aifriday import
purpose: Normalize external inputs into versioned AI-Friday artifacts
inputs:
  - problem statement
  - markdown documents
  - source code
  - OpenAPI
  - SQL schema
  - README files
optional_inputs:
  - existing .ai-friday artifacts
outputs:
  - normalized artifact files
  - updated .ai-friday/changelog.md
dependencies:
  - /aifriday init
approval_required: false
validation_rules:
  - Input artifact type is recognized
  - Normalized artifact includes metadata
definition_of_done:
  - Source input is converted to canonical markdown or schema artifacts
next_available_commands:
  - /aifriday analyze
  - /aifriday status
---

Normalize supported input into the canonical artifact model.
