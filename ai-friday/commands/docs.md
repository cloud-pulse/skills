---
command: /aifriday docs
purpose: Generate or update documentation artifacts
inputs:
  - approved implementation artifacts
  - review report
optional_inputs:
  - README source material
outputs:
  - docs artifacts
dependencies:
  - /aifriday review
approval_required: false
validation_rules:
  - Documentation reflects current artifact versions
definition_of_done:
  - Core documentation is complete and linked
next_available_commands:
  - /aifriday presentation
---

Create publication-ready project documentation.
