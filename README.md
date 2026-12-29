# KuroForge — Standalone Multi-Stack Dev Cockpit

**One desktop control plane for multi-version runtimes, local databases, Redis & Mailpit, code editing, Git workflows, API testing, AI coding agents, and remote SSH/SFTP servers — 100% standalone with zero external stack required.**

Built by **Teguh Triatmojo** • `v1.0.8` • Windows 10/11 (x64)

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
| **Projects & New Project Studio** | Multi-root Git scanner, **Clone Repo**, streamlined 3-stage **New Build App** (**1. Prompt & Ide**, **2. Blueprint & Setup** with expandable Sprint Tasks, **Phase/Priority**, & **Acceptance Criteria**, **3. Live Build**), interactive AI Discovery chat, persistent **Project Drafts**, and 1-click DB provisioning. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/projects-studio) |
| **Services & Standalone Runtimes** | Tabbed Control Plane (**Services & DB**, **Runtimes & PHP**, **Active Ports** with 1-click **Kill Process**, **Docker** containers & logs), Laragon-style **Start All / Stop All**, **Auto-Stop on Quit**, portable ZIP installers (`MySQL/MariaDB`, `PostgreSQL`, `Redis`, `Mailpit`, `PHP`, `Node`, `pnpm`, `Python`, `Go`, `Composer`, `Caddy`), live `current` junction switching, visual `php.ini` editor, and `.test` HTTP/HTTPS (`tls internal` + Local CA) proxy. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/services-runtimes) |
| **Workspace, Editor & Terminal** | Multi-project tabs, **Per-Project Dynamic Multi-Language Runtime** (PHP, Node.js, Python, Go, Composer, pnpm), Monaco + LSP, **`.env` Visual Editor**, **Tasks & Custom Scripts** (`.kuroforge/tasks.json`), **Interactive Git Conflict CodeLens**, VSIX Extension Manager & **Extension Detail Modal**, **Soft Daylight Light Mode** + VS Code-style **Editor & Terminal Settings**, Inline AI Edit (`Ctrl+K`), Git Graph, and smart ConPTY Terminal. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/workspace-terminal) |
| **AI Coding Agent** | Supports `agy`, Claude CLI, Gemini CLI, Codex CLI, OpenCode, Gemini, OpenAI, Ollama, **MCP Client** (`stdio` / `HTTP` / `SSE`, 1-click Playwright/Context7/GitHub presets, `.mcp.json`), encrypted **AI Profiles** with **Task Routing & Auto-Fallback**, **Auto-Inject Project AI Rules (`AGENTS.md` / `CLAUDE.md`)**, `docs/TASKS.md` / `PLAN.md` Roadmap, and `@file` / `@routes` / `@errors` / `@git` / `@db` mentions. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/ai-agent) |
| **API Client** | Live OpenAPI sync, multi-framework route scan, **HTTP / SSE / WebSocket** streaming, **Sanctum/SSO Browser Login**, Environments, Assertions, Collection Runner, Git-friendly `.kuroforge/api-collections.json`, cURL/Postman/OpenAPI import/export, and AI helpers. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/api-client) |
| **Database Manager** | Navicat-style object tree, multi-tab workspace, **MySQL / PostgreSQL / SQLite (`node:sqlite`)**, **1-Click Clone DB**, **SQLite `.sql` Dump/Restore**, **AI Quick Seeder**, **SSH Tunnel Pool & SSL/TLS** (`rejectUnauthorized: true` default), batch inline grid edit, visual Filter Bar, Structure Designer, and offline Monaco SQL + AI SQL. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/database-manager) |
| **Remote Servers (SSH/SFTP)** | 100% AI-isolated VPS manager with health monitoring, interactive SSH (**TOFU host-key verification**), segmented SFTP browser with **Right-Click Context Menu & Download as `.zip`**, deploy scripts, and **Auto Deploy on Push**. | [Guide](https://t36uhtr14tm0j0.github.io/kuroforge-app/guide/#/remote-servers) |

---

## Quick Start (Windows 10/11 x64)

1. Download the latest release from **[Releases](../../releases)**:
   - **Installer (Recommended):** `kuroforge-1.0.8-setup.exe`
   - **Portable (No Install):** `KuroForge 1.0.8.exe`
   *(If Windows SmartScreen appears, click **More info** -> **Run anyway**.)*
2. On first launch, KuroForge initializes `~/KuroForge/projects/` and `~/KuroForge/runtime/`.
3. Open **Services** to install & start your runtimes/databases, or open **Projects -> + New Project** to scaffold a new app.

---

## What's New in v1.0.8

- **KuroForge Terminal (`KuroForgeTerminalView`):** Persistent Laragon-style sidebar Terminal with detected runtime summaries (`PHP`, `Node`, `Python`, `Go`, `Composer`, `pnpm`), root/project directory selector, quick CLI launchers (`mysql`, `psql`, `redis-cli`, `agy`), and multi-tab shell sessions preserved across view switches.
- **Modular Settings & Cross-Menu Wiring:** Refactored Settings into focused panels with **Quick Search**, plus persistent controls for **Minimize to Tray on Close**, **Workspace Default Layout**, **Webhook Port**, **API Client Defaults** (`timeoutMs`, `ignoreSsl`), and **Database Row Limit**, all wired into the main process, Workspace, API Client, and Database Manager.
- **Modern Workspace IDE, Git Quality & Testing Suite:** Added `BreadcrumbBar`, `WorkspaceStatusBar`, `DevToolboxModal`, `pasteSpecial` (JSON→TS/Zod/PHP, SQL→DDL, cURL→Fetch), `fileTimeline` snapshots, `branchMemory`, `LivePreviewPanel`, tree-structured `GitGraphPanel`, pre-commit secret/lint/typecheck guard, `TestExplorerPanel`, `LogViewerPanel`, `TodoExplorerPanel`, `codebaseIndexService`, `WebhookInspectorModal`, `apiTestGenerator`, and `schemaCodeGenerator`.

---

## What's New in v1.0.7

- **3-Stage New Build App Studio:** Streamlined project creation into **1. Prompt & Ide** (focused composer, reference file attachments, **Pertajam**, and interactive **Eksplorasi Ide**), **2. Blueprint & Setup** (expandable Sprint Tasks with **Phase**, **Priority**, technical scope, and **Acceptance Criteria**), and **3. Live Build** (`docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/TASKS.md`, `AGENTS.md`).
- **Workspace MCP Client Integration:** Built-in `@modelcontextprotocol/sdk` client supporting **`stdio`**, **`Streamable HTTP`**, and **`SSE`** servers, `.mcp.json` project auto-discovery, encrypted env/headers (`safeStorage`), 1-click presets (**Playwright**, **Context7**, **GitHub**, **Sequential Thinking**, **Fetch**, **PostgreSQL**), JSON import, per-tool toggles, and a live **Test Tool** & stderr inspector.
- **Git Reliability, Performance & Security Hardening:** Added `gitRunner` (`GIT_OPTIONAL_LOCKS=0`, per-repo `withGitRepoLock`, safe stale `.git/index.lock` cleanup, worktree support), bounded CLI prompts to prevent Windows `ENAMETOOLONG`, AI fetch timeouts, and bounded reference file reads.

---

## What's New in v1.0.6

- **4-Role Squad Discovery Room:** Interactive 4-member product & engineering squad in Stage 1 (**Tigreal • PM**, **Natan • Tech Lead**, **Kagura • UI/UX**, **Claude • Marketing**) with clickable member cards, color-coded chat bubbles, and **Tim / Solo** toggle.
- **Live Squad Typing Sequence & Autonomous Huddle:** Sequential turn-by-turn reveal animations with live `"mengetik..."` indicators, plus **Lanjut Adu Argumen** and **Cari Celah Ide** (Devil's Advocate).
- **Automated Role Ownership:** **Tigreal** auto-updates the structured **Ringkasan Kebutuhan** in the background, **Claude**'s pitch auto-fills the `README.md` description, and **Natan** auto-prepares stack recommendations when entering Stage 2.
- **UX Polish & Remote Servers Fix:** Added 1-click **Salin** on the Requirements Brief, **Coba Lagi** retry on failed chat requests, live loading status for **Natan**, prevented duplicate paste in Remote Servers SSH terminal, and preserved SSH sessions & state across tab switches.
- **Workspace AI Agent Overhaul:** Added per-project session history, **Build / Plan / Ask** modes, quick AI profile switcher, `/slash` commands, `@terminal` / `@diff` / `@open` smart contexts, `edit_file` & `delete_file` tools, live **Diff Preview & Undo**, and 1-click AI actions in **Problems**, **Terminal**, and **Source Control**.
- **Autonomous Turn-by-Turn Squad Debate & 1-Click Auto-Build:** Upgraded Stage 1 **Auto-Pilot** to real sequential turn-by-turn debates, collapsible stages sidebar, full-width chat canvas, 2-column **Review & Confirmation Modal**, and 1-click **Auto-Build Project**.
- **ISO Multi-Document Suite, Live Excalidraw & Office Exports:** Added ISO-aligned deliverables (**ISO 21500 BRD**, **ISO/IEC/IEEE 29148 SRS**, **ISO 31000 Risk**, **ISO 9241-210 HCD**, **ISO/IEC 40500 WCAG**, **ISO/IEC/IEEE 42010 SAD**, **ISO/IEC 27001 Security**, **ISO/IEC/IEEE 29119 QA**, **ISO 20252 GTM**, **ISO/IEC 27701 Privacy**), embedded **Live Excalidraw Wireframe Canvas**, `.drawio` XML, and **PDF / Word (`.docx`) / PowerPoint (`.pptx`)** exports.
- **GitHub / Remote Publish Flow:** Added **Publish to GitHub (`gh` CLI)** and **Remote URL** setup in `SourceControlPanel` when a new repository has no remote configured yet.

---

## What's New in v1.0.5

- **5-Stage AI Project Discovery Pipeline:** Replaced the single-step new-project modal with a full-bleed 5-stage guided workflow (**Diskusi Ide**, **Pilih Teknologi**, **Rencana Kerja**, **Pengaturan**, and **Buat Project**) plus a **Langsung Buat** quick-create mode and a persistent left workflow rail with live project snapshot.
- **Interactive Discovery & Quick-Reply Choices:** Added multi-turn AI discovery chat with structured clickable quick-reply choice cards (single & multi-select) and automatic **Requirements Brief** summarization.
- **AI Stack Recommendation & Blueprint Revision:** Added lightweight stack/database recommendation with reasoning, plus interactive `PLAN.md` preview/edit and AI-assisted revision.
- **Persistent Project Drafts:** Auto-saves in-progress discovery sessions and blueprints locally and surfaces them on `ProjectsDashboard` with stage badges for one-click resume or delete.
- **Enhanced Markdown Chat Renderer:** Added numbered list badges, nested bullets, Markdown tables, blockquotes, horizontal rules, and code-block language headers.

---

## What's New in v1.0.4

- **Soft Daylight Light Mode & VS Code-Style Settings:** Added **Light (Soft Daylight)**, **Dark**, and **System** theme modes (`kuro-light` Monaco + xterm.js palettes), a 2-column 7-category **Settings** layout, and full VS Code-style **Editor & Terminal** typography/behavior controls.
- **Per-Project Dynamic Multi-Language Runtime:** Auto-detects and isolates **PHP**, **Node.js**, **Python**, **Go**, **Composer**, and **pnpm** versions per project across Terminal ConPTY, Formatters, API Client servers, and LSPs — with a clickable topbar runtime badge.
- **Workspace Developer Tools:** Added **`.env` Visual Editor & `.env.example` Diff Checker**, **Tasks & Custom Scripts Runner** (`.kuroforge/tasks.json`), **Interactive Per-Block Git Merge Conflict CodeLens**, compact Workspace sidebar, and **Extension Detail Modal**.
- **Services Active Ports, Docker & Auto-Stop on Quit:** Reorganized `Services` into 4 tabs (`Services & DB`, `Runtimes & PHP`, `Active Ports` with 1-click **Kill Process**, and `Docker` container control & logs) plus **Auto-Stop Local Services on Quit**.
- **Database Clone, SQLite Dump/Restore & AI Seeder:** Added 1-click **Clone DB** (`MySQL`, `PostgreSQL`, `SQLite`), full SQLite `.sql` dump/import, and **AI Seed** row generation.
- **Remote SFTP Context Menu & Download ZIP:** Added SFTP right-click context menu (**Open/Edit**, **Download File**, **Download as `.zip`**, **Copy Path**, **Delete**) and SSH TOFU host-key verification.
- **AI Profiles, Presets, Task Routing & Project Rules:** Added 1-click API presets (`OpenRouter`, `Groq`, `DeepSeek`, `LM Studio`), **Test Connection** & **Fetch Models**, encrypted multi-profile **AI Switcher**, task routing with **Auto-Fallback**, and automatic `AGENTS.md` / `CLAUDE.md` rule injection.
- **Security & Performance Hardening:** Blocked executable `shell:openPath`, removed `shell: true` from Pint formatter, defaulted DB SSL to `rejectUnauthorized: true`, converted file traversal/search to async `fs/promises`, and fixed watcher/LSP lifecycle leaks.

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
