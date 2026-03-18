# Guided Upload Experience Overview

Welcome to the UploadTool knowledge hub! This project delivers a guided, dialog-style CLI wizard that walks users through every step of preparing and launching uploads, keeping human-friendly prompts as the primary interface while still honoring automation flags for power users.

## Why UploadTool stands out

- **Conversational onboarding:** The wizard clarifies context, validates input, and prevents common mistakes before uploads even start.
- **Automation-aware:** Optional `--flag` switches mirror every wizard choice, enabling CI pipelines without sacrificing the interactive flow.
- **Localization-ready:** All prompts flow through the i18n layer, making multilingual CLI sessions effortless.
- **Test-backed reliability:** Shell-based smoke tests guard against regressions in both the wizard and the flag-driven pathways.

## Core workflow

1. Run `run.sh` (or the equivalent entry point) to launch the interactive session.
2. Answer the sequential prompts to configure sources, destinations, and safety checks.
3. Review the automatically generated summary before confirming execution.
4. Track progress in real time, with clear guidance on next steps or remediation if something goes wrong.

## Getting started

- Clone the repository and install any prerequisites documented in the main README.
- Execute `run.sh` for the interactive flow, or `test.sh` to verify the shell-based test suite.
- Consult the `lib/i18n` directory to customize language packs or add new locales.

## Extending the tool

Whether you are adding new upload backends, integrating additional validation steps, or crafting more robust automation scripts, keep the CLI wizard experience front and center. Define new prompts, wire them into the validation hooks, and mirror the behavior through dedicated flags so both interactive and scripted users benefit.

---

Use this page as the canonical overview in your wiki, then link out to detailed guides, API references, and troubleshooting notes as your project grows.