# Guided Upload Experience Overview

Welcome to the UploadTool knowledge hub! This project delivers a guided, dialog-style CLI wizard that walks users through every step of preparing and launching uploads, keeping human-friendly prompts as the primary interface while still honoring automation flags for power users.

---

## 1. Installation & Setup Flow

### Prerequisites
- Bash 5+ (tested on macOS and Linux shells)
- Standard GNU core utilities (`sed`, `awk`, `grep`)
- Optional: Docker or custom upload backends, depending on your integrations

### Steps
1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-org>/UploadTool.git
   cd UploadTool
   ```
2. **Review environment variables**  
   - Copy `.env.example` to `.env` if you maintain secrets for targets or credentials.
   - Export any sensitive values before launching the wizard; it will read them automatically.

3. **Check localization support**  
   - Open `lib/i18n/en.sh` (or other locales) to confirm the default language.
   - Run `./run.sh --lang ru` (or set `UPLOAD_LANG=ru`) to switch languages globally.

4. **Validate dependencies**  
   - Execute `./test.sh deps` (if provided) or simply run the wizard once; it self-checks required binaries and warns when something is missing.

---

## 2. Primary Usage Flow (Interactive Wizard)

1. **Launch**
   ```bash
   ./run.sh
   ```
   The script starts the multi-step questionnaire, ensuring interactive use remains the canonical workflow.

2. **Collect context**
   - Source selection (local path, cloud bucket, etc.)
   - Destination profile (environment, credentials, retention policy)
   - Validation rules and pre-flight checks

3. **Confirm summary**  
   A consolidated recap displays all inputs (with sensitive data masked) so users can verify or revise any section before execution.

4. **Execute upload**  
   - The wizard runs the upload pipeline, surfaces progress, and logs actionable error hints.
   - On failure, it offers to retry with adjusted parameters or drop into flag-based mode.

5. **Post-run guidance**  
   Success messages include artifact locations, tracking IDs, and links to logs or dashboards if configured.

---

## 3. Automation & Flag Interface

While the wizard is the default, every step mirrors a flag for CI/CD pipelines:

| Wizard Step            | Equivalent Flag      | Notes                                   |
|------------------------|----------------------|-----------------------------------------|
| Select source path     | `--source=/path`     | Accepts local paths or URIs             |
| Target environment     | `--target=staging`   | Predefined profiles in `config/targets` |
| Dry-run toggle         | `--dry-run`          | Skips actual transfer                   |
| Language selection     | `--lang=en`          | Overrides `UPLOAD_LANG`                 |
| Non-interactive mode   | `--yes`              | Auto-confirms prompts                   |

**Example CI command:**
```bash
./run.sh \
  --source=/data/export.zip \
  --target=prod \
  --dry-run \
  --lang=en \
  --yes
```

> Tip: keep automation scripts in sync with the wizard prompts so both experiences remain consistent.

---

## 4. Testing & Quality Gates

- `./test.sh` runs smoke tests that simulate the wizard’s branching logic plus the flag-based execution paths.
- Targeted suites (e.g., `./test.sh init_smoke`) ensure that critical flows such as prompt ordering, input validation, and i18n rendering stay intact.
- When adding new prompts, extend the corresponding test cases before merging.

---

## 5. Configuration & Extensibility

- **Prompts & flows:** Adjust `init.sh` and supporting `lib/**/*.sh` helpers to add steps or validation hooks.
- **Localization:** Each string lives in `lib/i18n/<locale>.sh`. Add keys there, then reference them via the i18n helper functions.
- **Backends:** Implement new upload handlers under `lib/backends/`. Provide both interactive questions and flag wiring so the wizard can surface the new options seamlessly.
- **Safety checks:** Centralize guardrails (checksums, size limits, approval gates) under `lib/safety/` and expose them via prompts.

---

## 6. Troubleshooting

| Symptom                                   | Likely Cause                         | Fix |
|-------------------------------------------|-------------------------------------|-----|
| Wizard exits before first prompt          | Missing execute bit on `run.sh`     | `chmod +x run.sh` |
| Prompts show untranslated tokens          | Locale file missing new keys        | Add key to `lib/i18n/<locale>.sh` |
| Flags ignored in CI                       | `--yes` absent, wizard waiting input| Add `--yes` or export `UPLOAD_NON_INTERACTIVE=1` |
| Upload fails with permission errors       | Credentials not exported            | Source `.env` or export required vars before launch |

---

## 7. Contribution Guidelines

1. Preserve the interactive-first philosophy—new features must integrate into the wizard flow before introducing pure flag commands.
2. Update localization files and tests alongside any new prompt or error message.
3. Document new flags and prompts in this wiki plus the CLI help (`./run.sh --help`).
4. Run the full test suite and include logs when opening PRs to keep regression risk low.

---

Use this page as the canonical overview in your wiki, then link out to detailed backend specs, API docs, or troubleshooting playbooks as the project grows.
