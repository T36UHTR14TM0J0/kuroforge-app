# KuroForge — Standalone Multi-Stack Dev Cockpit

**One desktop control plane for multi-version runtimes, local databases & Redis, code editing, Git cloning & source control, API testing, AI coding agents, and remote SSH/SFTP servers — 100% standalone with zero external stack required.**

Built by **Teguh Triatmojo** • `v1.3.3` • Windows 10/11 (x64)

**[Landing Page](https://t36uhtr14tm0j0.github.io/kuroforge-app/)** • **[Full Documentation](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/)** • **[Download Latest Release](../../releases)**

![KuroForge Showcase — Overview, Comparison & Advantages](docs/assets/kuroforge-showcase.gif)

---

### Product Walkthrough

![KuroForge Demo](screenshots/demo-v2.gif)

---

## Core Modules

| Module | Highlights | Docs |
| --- | --- | --- |
| **Projects & New Project Studio** | Multi-root Git scanner, **Clone Repo**, split-pane **New Project Studio** with live **Blueprint (`PLAN.md`)**, stack presets, and 1-click DB provisioning. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/projects-studio) |
| **Services & Standalone Runtimes** | Laragon-style **Start All / Stop All**, portable ZIP installers (`MySQL/MariaDB`, `PostgreSQL`, `Redis`, `Mailpit`, `PHP`, `Node`, `pnpm`, `Python`, `Go`, `Composer`, `Caddy`), live `current` junction switching, visual `php.ini` editor, and `.test` HTTP/HTTPS (`tls internal` + Local CA) proxy. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/services-runtimes) |
| **Workspace, Editor & Terminal** | Multi-project tabs, Monaco + LSP, VSIX TextMate grammars, Inline AI Edit (`Ctrl+K`), Format-on-Save, File Watcher, Session Persistence, Symbol Outline (`Ctrl+Shift+O`), inline **Hunk Stage / Revert**, Git Graph, and smart ConPTY Terminal. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/workspace-terminal) |
| **AI Coding Agent** | Supports `agy`, Claude CLI, Gemini CLI, Codex CLI, OpenCode, Gemini, OpenAI, and Ollama with Blueprint Roadmap, file/template attachments, `@file` & smart context (`@routes`, `@errors`, `@git`, `@db`) mentions, and Prompt Presets. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/ai-agent) |
| **API Client** | Live OpenAPI sync, multi-framework route scan, **HTTP / SSE / WebSocket** streaming, **Sanctum/SSO Browser Login**, Environments, Assertions, Collection Runner, Git-friendly `.kuroforge/api-collections.json`, cURL/Postman/OpenAPI import/export, and AI helpers. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/api-client) |
| **Database Manager** | Navicat-style object tree, multi-tab workspace, **MySQL / PostgreSQL / SQLite (`node:sqlite`)**, **SSH Tunnel Pool & SSL/TLS**, batch inline grid edit, visual Filter Bar, Structure Designer, and offline Monaco SQL + AI SQL. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/database-manager) |
| **Remote Servers (SSH/SFTP)** | 100% AI-isolated VPS manager with health monitoring, interactive SSH, SFTP browser, deploy scripts, and **Auto Deploy on Push** top progress popup & notifications. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/remote-servers) |

---

## Quick Start (Windows 10/11 x64)

1. Download the latest release from **[Releases](../../releases)**:
   - **Installer (Recommended):** `kuroforge-1.3.3-setup.exe`
   - **Portable (No Install):** `KuroForge.1.3.3.exe`
   *(If Windows SmartScreen appears, click **More info** -> **Run anyway**.)*
2. On first launch, KuroForge initializes `~/KuroForge/projects/` and `~/KuroForge/runtime/`.
3. Open **Services** to install & start your runtimes/databases, or open **Projects -> + New Project** to scaffold a new app.

---

## What's New in v1.3.3

- **Inline AI Edit (`Ctrl+K`) & Smart Context Mentions:** Added Inline AI Edit with side-by-side `DiffEditor` preview and LSP diagnostic awareness, plus `@routes`, `@errors`, `@git`, and `@db` smart context mentions in `AgentPanel`.
- **Built-in Mailpit & Trusted Local HTTPS:** Added portable **Mailpit** (`:1025` SMTP / `:8025` Inbox UI) and 1-click **HTTPS (`tls internal`)** + **Trust Local CA** (`caddy trust`) for `.test` domains in **Services**.
- **Native SQLite Support:** Added SQLite (`.sqlite` / `.db`) support in **Database Manager** (`node:sqlite`) with `.env` auto-import (`DB_CONNECTION=sqlite`).
- **WebSocket & SSE Streaming + Git-Friendly API Collections:** Added **HTTP / SSE / WS** streaming modes and secret-sanitized `.kuroforge/api-collections.json` repo sync in **API Client**.
- **VSIX TextMate Grammars & Architecture Polish:** Added `.tmLanguage.json` to Monaco Monarch grammar conversion, modularized main IPC & Workspace components, and added Vitest unit tests.

### Previous: v1.3.2

- **Extension Manager (OpenVSX / VSIX):** Added an integrated Extension Manager panel in the Workspace supporting OpenVSX marketplace search/install, local `.vsix` package parsing and installation, and extension management.
- **LSP Code Actions & Monaco Integration:** Extended Language Server support with code actions and extension-contributed editor capabilities.

### Previous: v1.3.1

- **Electron Fuses Hardening:** Enforced `EnableEmbeddedAsarIntegrityValidation`, `OnlyLoadAppFromAsar`, `EnableCookieEncryption`, and disabled `RunAsNode`, `NODE_OPTIONS`, and Node CLI inspect arguments in packaged builds.
- **Proprietary Freeware License (EULA):** Added `LICENSE` and `UNLICENSED` metadata clarifying free end-user usage while prohibiting unauthorized modification, reverse engineering, rebranding, or resale.

### Previous: v1.3.0

- **Full-Screen New Project Studio:** Prompt-first idea builder, live runtime/database pills, stack add-ons, and AI-generated **Blueprint (`PLAN.md`)** preview/editor.
- **Blueprint Roadmap & Grouped Toolbar:** Milestone progress tracker in `AgentPanel` with 1-click **Next Milestone** execution, **`Run ▾`** split-button, and segmented layout toggles.
- **AI Agent File & Template Attachments:** Picker, drag & drop, Explorer paste, Active Editor/Selection, `@file` mentions, and custom **Prompt Presets**.
- **Workspace & Terminal QoL:** Fixed duplicate `Ctrl+V`, Explorer file/image paste & clickable `:line:col` links, File Watcher, Session Persistence, Auto-Save, Symbol Outline (`Ctrl+Shift+O`), and **Hunk Stage / Revert**.
- **Server Auto Run Top Popup:** Floating progress bar, expandable live log, and desktop notifications for Auto Deploy.

See **[Release Notes](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/releases)** or **[GitHub Releases](../../releases)** for full history (`v1.0.1` – `v1.3.3`).

---

## Security & Tech Stack

- **AI-Isolated Server Boundary:** Remote Servers (SSH/SFTP/Deploy) are 100% manual — AI has zero access to server credentials or execution.
- **Encryption & Redaction:** Credentials are encrypted via Windows DPAPI (`safeStorage`), and secrets are automatically redacted from History and AI events.
- **Built With:** Electron, Vite, TypeScript, React, Tailwind CSS v4, Monaco Editor, xterm.js, `node-pty`, `mysql2`, `pg`, `ssh2`.

---

## License

Copyright (c) 2026 Teguh Triatmojo. All rights reserved.

KuroForge is distributed as **proprietary freeware** under the terms of the [LICENSE](LICENSE) file: free to download and use for personal or work purposes, **not** permitted to be modified, reverse-engineered, rebranded, or resold.
