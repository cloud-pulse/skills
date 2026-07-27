---
command: /aifriday analyze
purpose: Detect the active engineering phase from available artifacts
inputs:
  - .ai-friday artifacts
optional_inputs:
  - source repository files
outputs:
  - phase detection report
  - recommended next command
dependencies:
  - /aifriday import
approval_required: false
validation_rules:
  - Artifact dependency graph is readable
  - Phase precedence rules are deterministic
definition_of_done:
  - Current phase and reasoning are explained
next_available_commands:
  - /aifriday requirements
  - /aifriday architecture
  - /aifriday implementation
---

Determine the most logical next engineering step.
