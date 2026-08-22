# Dimas Vidillah Christian

**Defensive Security Operation Support · SOC Automation · Privacy Engineering · AI-Assisted Security Operations**

I design and build operational cybersecurity automation focused on consistent alert handling, privacy-preserving AI workflows, observability, controlled automated response, and secure software distribution.

My featured portfolio project is **SOC Automation Platform**, a Python-based Security Operations Center automation system integrating Jira, SIEM evidence processing, deterministic sanitization, Local AI sensitive-data detection, Gemini analysis behind a privacy gate, threat-intelligence enrichment, Telegram notifications, operational dashboards, transactional updates, rollback, and verified release packaging.

---

## Featured Project — SOC Automation Platform

**Latest stable release:** v5.27.0  
**Manager/TUI:** v1.27.8  
**Documentation:** Bahasa Indonesia and English  
**Release channel:** Stable

### Project Links

- **Portfolio & Documentation:** https://christiandimasvidillah.github.io/soc-automation-docs/
- **Latest Stable Release:** https://github.com/christiandimasvidillah/soc-automation-releases/releases/latest
- **Release Repository:** https://github.com/christiandimasvidillah/soc-automation-releases
- **Documentation Repository:** https://github.com/christiandimasvidillah/soc-automation-docs

### What the Platform Does

- Orchestrates Jira ticket intake, assignment, workflow transitions, locking, retries, and processing history.
- Retrieves SIEM evidence only when the effective feature state permits it.
- Applies deterministic Python sanitization before external AI processing.
- Uses Local AI to detect residual sensitive data.
- Sends evidence to Gemini only after the privacy gate passes.
- Enriches eligible indicators with threat-intelligence context.
- Supports controlled Background Auto-FP and Manual False-Incident reconciliation.
- Provides a curses-based operations TUI and read-only web viewers.
- Supports transactional updates, backup verification, rollback, diagnostics, and maintenance.
- Builds verified Full Installers using explicit source allowlisting, secret scanning, checksums, manifests, compilation checks, and ZIP-integrity validation.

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
- False Positive decision guardrails
- Controlled automated response
- Operational runbooks and recovery
- Audit, retention, and observability

### Privacy & AI Safety

- Deterministic data sanitization
- Local AI residual-sensitive-data detection
- Privacy-gate enforcement
- External AI boundary control
- Fail-closed provider behavior
- Provider and model health monitoring

### Platform Engineering

- Python
- Linux and WSL
- Curses TUI development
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
- Designed a Local AI and Gemini pipeline that separates sensitive-data detection from sanitized external analysis.
- Implemented configurable operating profiles, including Jira Intake Only and Full Automation.
- Built controlled Auto-FP modes: Disabled, Shadow, Approval, Limited, and Global.
- Added operational visibility for workers, services, feature states, AI providers, ticket processing, and history.
- Built a Safe Full Installer workflow with release scanning and integrity gates.
- Published complete bilingual operational documentation and public-safe release assets.

---

## Release Security

The published SOC Automation v5.27.0 Full Installer passed:

- Active-source scan
- Installer-package scan
- Zero-secret-finding gate
- Python compilation for the complete payload
- Internal SHA256SUMS verification
- Manifest integrity validation
- External package checksum verification
- ZIP integrity validation
- Backup and obsolete-source exclusion
- Production-state exclusion
- Installation simulation

Full Installer SHA-256:

```text
8c07e00097fd0758c95a9cc59ed249a874dc74055026302663dcc2915359cb71
```

---

## Portfolio Boundary

Public repositories contain only public-safe documentation, release metadata, and verified release packages.

Production credentials, raw SIEM evidence, operational databases, internal allowlists, audit logs, production backups, and environment-specific configuration remain outside the public repositories.

---

## About Me

I work in cybersecurity operations and focus on building practical automation that improves consistency, privacy, visibility, and operational safety.

**Designed, built, and maintained by Dimas Vidillah Christian.**
