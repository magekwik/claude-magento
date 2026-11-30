# Changelog

## 1.2.1 — 2026-11-30

### Changed
- Docs show no inline install or fetch commands: the conventions rules (A7, A8) and the rules templates describe Composer steps in words, the PHPCS reference points to the coding standard's own README for installing it, the GraphQL testing examples are plain HTTP requests, and the DDEV notes describe the `create-project` step in words.

## 1.2.0 — 2026-11-07

### Added
- `/magekwik-magento:audit cron`: inventories every cron job (the `crontab.xml` files plus `config:show` overrides when the store runs), takes run times from the local `cron_schedule` history (the environment's own database command, or a CSV/TSV export via `--history`), works out the week the way 2.4 core's `cron:run` handles it, and writes `var/cron-audit/report.html` (current and proposed week calendars, findings in plain language, optional agency brand and logo) and `summary.md` (the exact `crontab.xml`, `cron_groups.xml`, regroup plugin and `config:set` changes). A proposed schedule is offered only when it is checked as no worse on peak load and worst wait and better on at least one figure; jobs whose timing matters are never moved. Script-free, read-only, never connects to a live store.
- `cron-auditor` agent and `skills/ops/references/cron-audit.md`.

### Fixed (found by live runs on a production-shaped store and a fresh DDEV install)
- Cron audit: `crontab.xml` is parsed as XML, so jobs whose `<job>` attributes span several lines are no longer lost; only modules `config.php` enables are read, which skips test fixtures under `vendor/*/tests/`; a `config_path` schedule falls back to the module's `config.xml` default when the database has none; config-only jobs (scheduled import/export operations) are included; job names suggest a heavy class only for jobs that run hourly or less often; hourly load counts seconds of work, so dozens of every-minute jobs no longer hide the real peaks.
- `/magekwik-magento:local-setup`: on DDEV, `create-project` runs through `ddev exec` into a temp folder (the `ddev composer` wrapper accepts only `.`); on Mage-OS, `MageOS_PasskeyAuth` is disabled with 2FA; the ignore check works in a folder with no git repo; a full search-engine disk names Docker's VM disk and explains that OpenSearch's `create_index` block must be cleared after space is freed.

## 1.1.4 — 2026-11-07

### Changed
- The plugin ships no scripts: the claude.ai directory accepts only Markdown, text, JSON, YAML and images from organizations it has not verified. The eight bash scripts are gone.
- `/magekwik-magento:init` detects the project with Claude's own read-only tools (reading `app/etc/env.php` only for the `MAGE_MODE` line) and copies a pre-rendered rules file from `templates/` (Luma, Hyvä, or both). Output is unchanged.
- `/magekwik-magento:local-setup` handles no secrets. The database and admin logins are the local development defaults Warden, DDEV and docker-magento ship with (editable in the ledger before the install), `setup:install` generates the encryption key, and the ledger is a plain settings file Claude writes itself. Ports, media import and the docker-magento template (now pinned to release 53.2.0) are done with ordinary commands. The verifier reads the ledger directly.

## 1.1.3 — 2026-11-07

### Changed
- `/magekwik-magento:local-setup` no longer checks for `auth.json` at all: it runs Composer, and when Composer answers 401 for `repo.magento.com` the step stops with the command for you to set your Marketplace keys. On DDEV that command writes them straight into the project's git-ignored `.ddev/homeadditions/.composer/` (no copy of your global file).
- API docs show the token flow as plain HTTP requests with placeholders instead of shell pipelines that capture a token; the PHPCS reference describes the `Superglobal` sniff without listing the variables.

## 1.1.2 — 2026-10-25

### Changed
- `/magekwik-magento:local-setup` never reads, copies or moves `auth.json`: it only checks that the file exists. On DDEV, which does not mount `~/.composer`, the run stops and gives you the command to put a copy in the project's `.ddev/homeadditions/.composer/` yourself (git-ignored); DDEV copies it into the container, where `composer create-project` can use it.
- Commands that need a local password or `CRYPT_KEY` run through the new `local-setup-env.sh run <dir> -- <command>`, which fills `@{KEY}` from `.magento-local.env`, instead of inline shell reads of the ledger.

## 1.1.1 — 2026-10-17

### Added
- `/magekwik-magento:local-setup`: guided, resumable local environment setup on Warden, DDEV, docker-magento or Valet, for a new Magento Open Source or Mage-OS install or an existing git repository, with optional sanitised DB dump and media archive import. Nine steps recorded in a git-ignored `.magento-local.env` that also holds the generated local credentials; when a step needs the user it stops with exact instructions and resumes there. Picks free ports for DDEV and docker-magento when 80/443 are taken. Never runs `sudo` or global installers, never connects to a live store, and keeps passwords and the encryption key out of the chat.
- `local-setup-verifier` agent: read-only health check at the end of a setup.
- Scripts: `local-setup-detect.sh`, `local-setup-env.sh`, `local-setup-docker-magento.sh` (replaces upstream's `curl | bash`), `local-setup-media.sh`, `local-setup-ports.sh` — bash 3.2-safe and unit-tested.
- Eval scenario `local-setup-ddev-missing`.

### Fixed
- CI content check no longer flags the plugin's `icon.svg`.

## 1.0.2 — 2026-10-07

### Fixed
- `/magekwik-magento:init` recognises Mage-OS projects. `detect-project.sh` refused a Mage-OS root whose `composer.json` has no `magento/*` require (a fresh `mage-os/project-community-edition` install) and reported every other one as edition `unknown`. It now reports edition `mage-os` with the Mage-OS release as `version` and the Magento release it tracks (`extra.magento_version`) as the new `magento.base` key; for Magento editions `base` equals `version`. Reported on LinkedIn.

### Changed
- Licence holder stated as 4KTechnologies Ltd (trading as Magekwik); no code changes.
- CI content check allows the `magekwik-magento:` / `magekwik-magento@` namespace.

## 1.0.1 — 2026-09-21

### Changed
- Plugin slug renamed from `magento` to `magekwik-magento` (directory naming policy: brand names you do not own may not be the plugin name). Commands are now `/magekwik-magento:init` and `/magekwik-magento:review`; skills `magekwik-magento:*`. The marketplace carries a `renames` entry so existing installs migrate. `CLAUDE.md` markers and `.claude/rules/magento.md` are unchanged.

## 1.0.0 — 2026-09-21

### Added
- Skills: conventions, module, data, api, frontend-luma, frontend-hyva, ops, quality.
- `/magekwik-magento:init` — writes a project-facts block to CLAUDE.md and `.claude/rules/magento.md`.
- `/magekwik-magento:review` — Magento-aware review of a diff, branch or PR via the `code-reviewer` agent.
- Eval suite and CI.
