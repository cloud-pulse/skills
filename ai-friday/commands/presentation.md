---
command: /aifriday presentation
purpose: Produce a portable stakeholder presentation artifact
inputs:
  - documentation artifacts
optional_inputs:
  - project summary
outputs:
  - presentation.vN.md
dependencies:
  - /aifriday docs
approval_required: false
validation_rules:
  - Slides cover problem, solution, architecture, and next steps
definition_of_done:
  - Presentation is ready to export or share
next_available_commands:
  - /aifriday export
---

Generate a concise stakeholder-ready presentation.
