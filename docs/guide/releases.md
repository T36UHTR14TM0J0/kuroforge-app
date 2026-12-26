# Release Notes

Official Windows installers (`kuroforge-<version>-setup.exe`) and portable executables (`KuroForge.<version>.exe`) are published on **[GitHub Releases](https://github.com/T36UHTR14TM0J0/kuroforge-app/releases)**.

---

## v1.0.0 — Latest

### Highlights
Initial public release of **KuroForge** — a 100% standalone multi-stack developer cockpit unifying portable runtimes & databases, **New Project Studio (`PLAN.md`)**, **Monaco + LSP + VSIX Extensions**, **Inline AI Edit (`Ctrl+K`) & Smart Context Agent**, **API Client (HTTP / SSE / WebSocket)**, **Database Manager (MySQL / PostgreSQL / SQLite)**, and **Remote Servers (SSH / SFTP)**.

### What's Included
- **Services & Standalone Runtimes:** Portable ZIP installers for `PHP (8.1–8.4)`, `Node.js (18–22)`, `pnpm`, `Python (3.11–3.13)`, `Go (1.22–1.24)`, `Composer`, `Caddy`, `MySQL / MariaDB`, `PostgreSQL`, `Redis`, and `Mailpit` (`:1025` SMTP / `:8025` Inbox UI) with instant `current` junction switching, visual `php.ini` editor, and `.test` HTTP/HTTPS (`tls internal` + Local CA) proxy.
- **Projects & Workspace IDE:** Split-pane **New Project Studio** with AI-generated **Blueprint (`PLAN.md`)**, recursive File Watcher, Session Persistence, Auto-Save, Symbol Outline (`Ctrl+Shift+O`), inline gutter diff & **Hunk Stage / Revert**, `--all` SVG Git Graph, **Extension Manager (OpenVSX / VSIX + TextMate grammars)**, and smart ConPTY Terminal.
- **AI Coding Agent & Inline AI Edit:** Multi-provider AI CLI & API agent with Blueprint Roadmap execution, `@file` and smart context (`@routes`, `@errors`, `@git`, `@db`) mentions, plus `Ctrl+K` **Inline AI Edit** with side-by-side `DiffEditor` preview.
- **API Client:** Live server sync, multi-framework route & OpenAPI discovery, **HTTP / SSE / WebSocket** streaming, **Sanctum/SSO Browser Login**, Environments, Assertions, Collection Runner, Git-friendly `.kuroforge/api-collections.json`, and AI helpers.
- **Database Manager & Remote Servers:** Navicat-style **MySQL / PostgreSQL / SQLite (`node:sqlite`)** manager with SSH Tunnel Pool, plus 100% AI-isolated Remote Servers (SSH, SFTP, live deploy logs, and Auto Deploy on Push).
- **Security Hardening:** Electron Fuses (`EnableEmbeddedAsarIntegrityValidation`, `OnlyLoadAppFromAsar`, `EnableCookieEncryption`, disabled `RunAsNode` / `NODE_OPTIONS` / inspect), OS `safeStorage` encryption, and automatic secret redaction.
