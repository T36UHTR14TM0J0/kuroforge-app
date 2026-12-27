# KuroForge — Standalone Multi-Stack Dev Cockpit

**One desktop control plane for multi-version runtimes, local databases, Redis & Mailpit, code editing, Git workflows, API testing, AI coding agents, and remote SSH/SFTP servers — 100% standalone with zero external stack required.**

Built by **Teguh Triatmojo** • `v1.0.3` • Windows 10/11 (x64)

**[Landing Page](https://t36uhtr14tm0j0.github.io/kuroforge-app/)** • **[Full Documentation](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/)** • **[Download Latest Release](../../releases)**

![KuroForge Showcase — Overview, Comparison & Advantages](docs/assets/kuroforge-showcase.gif)

---

## Product Walkthrough

![KuroForge Demo](screenshots/demo-v2.gif)

| Architecture &amp; Data Flow | Daily Developer Workflow |
| :---: | :---: |
| ![KuroForge Architecture](docs/assets/flow-architecture.gif) | ![KuroForge Workflow](docs/assets/flow-workflow.gif) |

### Module Previews

| Projects Dashboard &amp; Studio | Workspace IDE, LSP &amp; Git Graph |
| :---: | :---: |
| ![Projects Dashboard](screenshots/01-projects-dashboard-v2.png) | ![Workspace & Git Graph](screenshots/02-workspace-git-graph-v2.png) |

| Database Manager (MySQL / PG / SQLite) | Remote Servers (SSH / SFTP) |
| :---: | :---: |
| ![Database Manager](screenshots/03-database-manager-v2.png) | ![Remote Servers](screenshots/04-servers-ssh.png) |

| Services &amp; Portable Runtimes (Mailpit &amp; HTTPS) | API Client (HTTP / SSE / WebSocket) |
| :---: | :---: |
| ![Services Control Plane](screenshots/05-services-v2.png) | ![API Client](screenshots/07-api-client-v2.png) |

| In-App Documentation &amp; Release Notes | |
| :---: | :---: |
| ![Info & Docs](screenshots/06-info-docs-v2.png) | |

---

## Core Modules

| Module | Highlights | Docs |
| --- | --- | --- |
| **Projects & New Project Studio** | Multi-root Git scanner, **Clone Repo**, split-pane **New Project Studio** with live **Blueprint (`PLAN.md`)**, stack presets, and 1-click DB provisioning. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/projects-studio) |
| **Services & Standalone Runtimes** | Laragon-style **Start All / Stop All**, portable ZIP installers (`MySQL/MariaDB`, `PostgreSQL`, `Redis`, `Mailpit`, `PHP`, `Node`, `pnpm`, `Python`, `Go`, `Composer`, `Caddy`), live `current` junction switching, visual `php.ini` editor, and `.test` HTTP/HTTPS (`tls internal` + Local CA) proxy. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/services-runtimes) |
| **Workspace, Editor & Terminal** | Multi-project tabs, Monaco + LSP, VSIX Extension Manager & TextMate grammars, Inline AI Edit (`Ctrl+K`), Format-on-Save, File Watcher, Session Persistence, Symbol Outline (`Ctrl+Shift+O`), inline **Hunk Stage / Revert**, Git Graph, and smart ConPTY Terminal. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/workspace-terminal) |
| **AI Coding Agent** | Supports `agy`, Claude CLI, Gemini CLI, Codex CLI, OpenCode, Gemini, OpenAI, and Ollama with Blueprint Roadmap, file/template attachments, `@file` & smart context (`@routes`, `@errors`, `@git`, `@db`) mentions, and Prompt Presets. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/ai-agent) |
| **API Client** | Live OpenAPI sync, multi-framework route scan, **HTTP / SSE / WebSocket** streaming, **Sanctum/SSO Browser Login**, Environments, Assertions, Collection Runner, Git-friendly `.kuroforge/api-collections.json`, cURL/Postman/OpenAPI import/export, and AI helpers. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/api-client) |
| **Database Manager** | Navicat-style object tree, multi-tab workspace, **MySQL / PostgreSQL / SQLite (`node:sqlite`)**, **SSH Tunnel Pool & SSL/TLS**, batch inline grid edit, visual Filter Bar, Structure Designer, and offline Monaco SQL + AI SQL. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/database-manager) |
| **Remote Servers (SSH/SFTP)** | 100% AI-isolated VPS manager with health monitoring, interactive SSH, SFTP browser, deploy scripts, and **Auto Deploy on Push** top progress popup & notifications. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/remote-servers) |

---

## Quick Start (Windows 10/11 x64)

1. Download the latest release from **[Releases](../../releases)**:
   - **Installer (Recommended):** `kuroforge-1.0.3-setup.exe`
   - **Portable (No Install):** `KuroForge 1.0.3.exe`
   *(If Windows SmartScreen appears, click **More info** -> **Run anyway**.)*
2. On first launch, KuroForge initializes `~/KuroForge/projects/` and `~/KuroForge/runtime/`.
3. Open **Services** to install & start your runtimes/databases, or open **Projects -> + New Project** to scaffold a new app.

---

## What's New in v1.0.3

- **Full Test Suite Execution (`tests/` + `src/`):** Updated `vitest.config.mts` to include `tests/**/*.test.ts` alongside `src/**/*.test.ts`, enabling all 30 test suites (93 tests) under `pnpm test` and aligning `changelogParser.test.ts` with dynamic version checks.
- **Modularized API Client Modals & Helpers:** Extracted `ApiClientModals` (`Environment Variables`, `Import cURL / Collection`, `Extract JSON Variable`, `Collection Runner`) and shared request/cURL helpers into `src/renderer/src/components/apiclient/`.
- **Desktop Identity & Lint Cleanup:** Updated `electronApp.setAppUserModelId` in `src/main/index.ts` to `com.kuroforge.app` (matching `electron-builder.yml`) and resolved all `no-useless-assignment` ESLint errors across main and renderer services.

---

## What's New in v1.0.2

- **VS Code-Style 3-Zone Workspace Topbar:** Redesigned the Workspace toolbar into a compact 3-zone layout (navigation & Git on the left, Command Center in the center, Run/Layout/Tools on the right).
- **Editor History Navigation (`Go Back` / `Go Forward`):** Added back/forward history buttons in the Workspace topbar to jump between recently opened files.
- **Command Palette (`Ctrl+Shift+P` / `>`):** Upgraded the Quick Open modal (`Ctrl+P`) to support `>` command mode with quick actions for View toggles, Zen Mode, Terminal, Search, Editor Format/Symbols, Git Sync, and Workspace refresh.
- **Zen Mode & Expanded Tools Menu:** Added one-click **Zen Mode** (focus editor) and expanded the `⋯` Workspace Tools menu with Command Palette, New Terminal, Problems Panel, and Format Document.

---

## What's New in v1.0.1

- **Persistent Terminal Sessions on Collapse:** Collapsing or hiding the Workspace terminal panel keeps PTY sessions and background servers (`php artisan serve`, etc.) running until the tab or workspace is closed, with automatic re-fit on expand.
- **Resizable Workspace Sidebar & AI Agent Panel:** Drag-to-resize handles (with persisted widths) for both the left Workspace sidebar and the right AI Agent panel.
- **AI Agent Input & Command Copy:** Auto-resizing prompt textarea, one-click **Copy** button on code/command blocks, click-to-copy on inline commands, and a cleaner wrapped Quick Action Toolbar with an interactive `@ Context` trigger.
- **Source Control Quick Discard All:** Added a direct **Discard All Changes** button in the `Changes` header alongside Refresh and Stage All.

---

## Release v1.0.0

- **Services & Local HTTPS:** Portable `MySQL/MariaDB`, `PostgreSQL`, `Redis`, `Mailpit` (`:1025` SMTP / `:8025` Inbox UI), multi-version `PHP/Node/pnpm/Python/Go/Composer`, live `current` junction switching, visual `php.ini` editor, and Caddy `.test` HTTP/HTTPS (`tls internal` + Local CA).
- **Projects & Workspace IDE:** Split-pane **New Project Studio** with AI **Blueprint (`PLAN.md`)**, Monaco + bundled LSP + code actions, OpenVSX/VSIX Extension Manager with TextMate grammar conversion, Inline AI Edit (`Ctrl+K`), File Watcher, Session Persistence, Symbol Outline, inline **Hunk Stage / Revert**, Git Graph, and ConPTY Terminal.
- **AI Agent, API Client & Database Manager:** Multi-CLI AI Agent with `@file` & `@routes`/`@errors`/`@git`/`@db` smart context, **HTTP / SSE / WebSocket** API Client with `.kuroforge/api-collections.json` repo sync, and Navicat-style **MySQL / PostgreSQL / SQLite** manager with SSH tunneling.
- **Security Hardening:** Electron Fuses (`build/afterPack.cjs`), OS `safeStorage` keyring encryption, automatic secret redaction, and 100% AI-isolated Remote Servers (SSH/SFTP).

See **[Release Notes](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/releases)** or **[GitHub Releases](../../releases)** for full details.
