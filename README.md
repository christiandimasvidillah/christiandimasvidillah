# Dimas Vidillah Christian

**Defensive Security Operation Support · SOC Automation · Privacy Engineering · AI-Assisted Security Operations**

I design and build operational cybersecurity automation focused on consistent alert handling, privacy-preserving AI workflows, deterministic non-AI playbooks, observability, controlled automated response, and secure software distribution.

My featured portfolio project is **SOC Automation Platform**, a Python-based Security Operations Center automation system integrating Jira, SIEM evidence processing, deterministic sanitization, Local AI sensitive-data detection, strict non-AI False Positive playbooks, multi-model Gemini analysis behind a privacy gate, model-aware Telegram notifications, a read-only Web SIEM Console, transactional blue/green updates, rollback, and verified release packaging.

---

## Featured Project — SOC Automation Platform

**Latest stable release:** v1.4.1 (Minor Release · `epoch: 2`)  
**Unified Manager / TUI / Web Console:** v1.4.1  
**Edition:** Gemini · Antigravity Edition  
**Documentation:** Bahasa Indonesia and English  
**Release channel:** Stable

### Project Links

- **Portfolio & Documentation:** https://christiandimasvidillah.github.io/soc-automation-docs/
- **Latest Stable Release:** https://github.com/christiandimasvidillah/soc-automation-releases/releases/latest
- **Release Repository:** https://github.com/christiandimasvidillah/soc-automation-releases
- **Documentation Repository:** https://github.com/christiandimasvidillah/soc-automation-docs

### What the Platform Does

- Orchestrates Jira ticket intake, race-safe assignment with an Option A unified strict `jira_assignee_takeover` (ON/OFF, default `OFF`) analyst guard across Intake, Disposition (`False Incident`, `False Positive`, `Valid Threat`, `Valid Incident`), and Auto-FP (`Waiting`), workflow transitions, SQLite locking, retries, and processing history.
- Retrieves SIEM evidence only when the effective feature state permits it.
- Applies deterministic Python sanitization (including positional credential redaction) before external AI processing.
- Uses Local AI to detect residual sensitive data and enforces a fail-closed privacy gate.
- Evaluates strict, analyst-approved Non-AI False Positive Playbooks and Shared Allowlists to close routine alerts with zero AI token usage, backed by a scheduled Autonomous Playbook Miner (`soc-playbook-miner.service`) and 100% interactive fail-closed Telegram inline approvals (**Aktifkan / Ulas Lagi / Tolak**).
- Routes remaining sanitized alerts through an 18-model Gemini fallback rotation featuring 24-hour persistent `404` model auto-quarantine (`0600`, automatic expiry recovery, `0-write` `ai_health` visibility, and 1x deduped sanitized operational alerts), automatic cooldown, recovery, and thread-safe per-ticket model tracking.
- Sends source- and model-labeled Telegram notifications (`AI Analysis (Gemini) · <model>`, `Playbook (Non-AI)`, `Shared Allowlist (Non-AI)`) across dedicated operational topics.
- Includes a consolidated Telegram Remote Control Panel (`soc-control-bot`) featuring a mobile-friendly `4 × 2` inline dashboard, live `Takeover: ON/OFF` switching, synchronized shift Auto-Start (`ALL_ENABLED` on Start/Restart, `ALL_DISABLED` on Stop), and an exception-only `systemd` Watchdog.
- Provides a curses-based operations TUI and a read-only Web SIEM Console (`127.0.0.1` loopback-only, strict CSP) featuring live in-flight queue hygiene with dead-PID filtering, per-model Gemini output analytics (`/api/ai-models`), playbook telemetry, and sanitized diagnostic inspection.
- Supports atomic blue/green online and offline stopped-safe deployments, pre-deploy backups, automatic rollback, diagnostics, and maintenance.
- Builds verified release packages and Full Installers using explicit source allowlisting, secret scanning, SHA-256 checksums, manifests, compilation checks, and ZIP-integrity validation.

### Design Principles

- Privacy before AI
- Fail closed
- Deterministic sanitization
- Human-controlled automation
- Idempotent ticket processing
- Observable and auditable operations
- Transactional deployment and rollback
- Secure, reproducible release distribution
- Bilingual operational documentation

---

## Technical Focus

### Security Operations

- Alert triage workflow automation
- Jira and SIEM integration
- Strict Non-AI False Positive playbooks & decision guardrails
- Controlled automated response
- Operational runbooks and recovery
- Audit, retention, and observability

### Privacy & AI Safety

- Deterministic data sanitization
- Local AI residual-sensitive-data detection
- Privacy-gate enforcement
- External AI boundary control
- Fail-closed provider behavior
- Multi-model rotation, health probing, and per-model output telemetry

### Platform Engineering

- Python
- Linux and WSL
- Curses TUI & Read-Only Web SIEM Console
- REST API integration
- SQLite state management
- Background workers
- systemd user services
- tmux runtime management
- Blue/green runtime operations
- Transactional updates and rollback

### Secure Release Engineering

- Explicit active-file allowlisting
- Secret-pattern scanning
- Production-state exclusion
- Backup and obsolete-source exclusion
- Manifest integrity validation
- SHA-256 verification
- Python compilation validation
- ZIP integrity validation
- GitHub Pages and GitHub Releases

---

## Current Portfolio Highlights

- Built a privacy-first SOC automation workflow from ticket intake through analysis and controlled response.
- Designed a Local AI and 18-model Gemini fallback pipeline with 24-hour persistent `404` model auto-quarantine (`0600`, `0-write` `ai_health` exposure, and 1x deduped operational alerts) that separates sensitive-data detection from sanitized external analysis, complete with per-model Telegram attribution and Web Dashboard outcome analytics.
- Implemented a strict Non-AI Playbook Engine with scheduled autonomous pattern mining, 5-layer 0-TP adversarial dry-run verification, fail-closed `TELEGRAM_APPROVER_USER_IDS` interactive Telegram approvals, and safety guardrails to reduce external AI quota usage.
- Built a Telegram Remote Control Panel (`soc-control-bot`) with an Option A unified strict `jira_assignee_takeover` analyst guard across Intake, Disposition, and Auto-FP, synchronized On-Shift/Off-Shift `systemd` Auto-Start control, and exception-only Watchdog alerting.
- Implemented configurable operating profiles, including Jira Intake Only and Full Automation.
- Added operational visibility for workers, services, feature states, AI providers, ticket processing, and sanitized log diagnostics.
- Built a Safe Release & Full Installer workflow with security scanning and integrity gates.
- Added a stdlib-only Unified Regression Suite (`run_regression_suite.py`, `socctl.py verify`), read-only Gemini 404 quarantine telemetry across Telegram Control Panel and Web SIEM Console, and a 3-Repo Release Orchestrator (`release_orchestrator.py`).
- Added an edge-triggered CSV Shift Scheduler (`shift_scheduler.py`, `socctl.py schedule`, `soc-shift-scheduler.timer`) with TUI Hub `[2]` atomic CSV import/merge (Windows & WSL paths), `HARD_STOP`/`SOFT_IDLE` off-shift policies, decoupled post-shift automation hooks, and read-only Telegram/Web schedule visibility.
- Published complete bilingual operational documentation and public-safe release assets.

---

## Release Security

Published SOC Automation `v1.4.1` release packages are verified against:

- Active-source scan
- Package security scan
- Zero-secret-finding gate
- Python compilation for the complete payload
- Internal `SHA256SUMS` verification
- Manifest integrity validation
- External package checksum verification
- ZIP integrity validation
- Backup and obsolete-source exclusion
- Production-state exclusion
- Isolated regression testing

Checksums and release metadata are published alongside each release in [`soc-automation-releases`](https://github.com/christiandimasvidillah/soc-automation-releases/releases/latest).

---

## Portfolio Boundary

Public repositories contain only public-safe documentation, release metadata, and verified release packages.

Production credentials, raw SIEM evidence, operational databases, internal allowlists, audit logs, production backups, and environment-specific configuration remain outside the public repositories.

---

## About Me

I work in cybersecurity operations and focus on building practical automation that improves consistency, privacy, visibility, and operational safety.

**Designed, built, and maintained by Dimas Vidillah Christian.**
