# Release Notes

Official Windows installers (`kuroforge-<version>-setup.exe`) and portable executables (`KuroForge.<version>.exe`) are published on **[GitHub Releases](https://github.com/T36UHTR14TM0J0/kuroforge-app/releases)**.

---

## v1.0.6 — Latest

### Interactive Squad Brainstorming, Role Ownership & Remote Servers Stability
- **4-Role Squad Discovery Room:** Upgraded Stage 1 (**Diskusi Ide**) with an interactive 4-member product & engineering squad — **Tigreal (PM)**, **Natan (Tech Lead)**, **Kagura (UI/UX)**, and **Claude (Marketing)** — with clickable member cards to focus questions, distinct color-coded chat bubbles, and a **Tim / Solo** mode toggle.
- **Live Squad Typing Sequence & Autonomous Huddle:** Added sequential turn-by-turn reveal animations with live `"mengetik..."` indicators, plus **Lanjut Adu Argumen** (autonomous 1-round squad debate) and **Cari Celah Ide** (Devil's Advocate stress-testing).
- **Automated Role Ownership:** **Tigreal** automatically updates the structured **Ringkasan Kebutuhan** in the background, **Claude**'s pitch auto-fills the `README.md` description, and **Natan** automatically prepares stack recommendations when entering Stage 2.
- **UX Polish & Remote Servers Fix:** Added 1-click **Salin** on the Requirements Brief, **Coba Lagi** retry on failed chat requests, prevented duplicate paste in the Remote Servers SSH terminal, and preserved active SSH sessions & state across sidebar/tab switches.

---

## v1.0.5

### 5-Stage AI Project Discovery & Planning Pipeline
- **New Project Studio (`NewProjectView`):** Replaced the single-step new-project modal with a full-bleed 5-stage guided workflow (**Diskusi Ide**, **Pilih Teknologi**, **Rencana Kerja**, **Pengaturan**, and **Buat Project**) alongside a **Langsung Buat** quick-create mode and a persistent left workflow rail with live project snapshot.
- **Interactive Discovery & Quick-Reply Choices:** Added multi-turn AI discovery chat with clickable quick-reply choice cards (**Pilih Jawaban Cepat**) and automatic **Requirements Brief** summarization.
- **AI Stack Recommendation & Blueprint Revision:** Added lightweight stack/database recommendation with reasoning, plus interactive `PLAN.md` preview/edit and AI-assisted revision.
- **Persistent Project Drafts & Rich Markdown Chat:** Auto-saves in-progress discovery drafts to `ProjectsDashboard` with stage badges, and adds numbered list badges, nested bullets, Markdown tables, and code-block language headers in chat.

---

## v1.0.4

### Appearance, Editor & Settings Overhaul
- **Soft Daylight Light Mode & System Theme:** Added **Light (Soft Daylight)**, **Dark**, and **System** theme modes (`AppConfig.theme`) with WCAG AA contrast-tuned accent tokens, zero-flash startup, quick header switcher, and synchronized Monaco (`kuro-light`) + xterm.js palettes.
- **VS Code-Style Editor & Terminal Settings:** Added full `EditorSettings` (`fontFamily` presets, `fontSize`, `lineHeight`, `tabSize`, `insertSpaces`, `fontLigatures`, `wordWrap`, `minimap`, `lineNumbers`, `cursorStyle`, `renderWhitespace`, `stickyScroll`, `bracketPairColorization`, `smoothScrolling`, `autoSaveDefault`) and `TerminalSettings` (`fontFamily`, `fontSize`, `cursorBlink`, `scrollback`) with live previews.
- **Modern 2-Column Settings Layout:** Redesigned `SettingsView` with a sticky `Save & Rescan` header, 7-category navigation rail (`Appearance`, `Editor & Font`, `Terminal`, `AI & Profiles`, `Workspace`, `Services & Runtime`, `Backup & Data`), and `Reset UI & Editor Defaults`.

### Workspace, Multi-Language Runtime & Extensions
- **Per-Project Dynamic Multi-Language Runtime:** Auto-detects and isolates runtime versions per project for **PHP** (`composer.json`, `.php-version`), **Node.js** (`.nvmrc`, `.node-version`, `package.json`), **Python** (`.python-version`, `pyproject.toml`), **Go** (`go.mod`, `.go-version`), **Composer**, and **pnpm** across Terminal ConPTY, Formatters, API Client servers, and LSPs — with a clickable topbar runtime badge and **Project Runtime Versions** modal.
- **`.env` Visual Editor & `.env.example` Diff Checker:** Structured `.env*` manager with secret masking, missing-key diff detection, 1-click **Sync Missing Keys**, and `APP_KEY` / hex secret generators.
- **Tasks & Scripts Runner (+ Custom Tasks):** Sidebar tab discovering `package.json`, `composer.json`, `artisan`, `Makefile`, and Python tasks, plus per-project **Custom Tasks** stored in `.kuroforge/tasks.json`.
- **Interactive Per-Block Git Merge Conflict Resolver:** Added Monaco `CodeLens` (`Accept Current`, `Accept Incoming`, `Accept Both`) above each conflict block and **Jump to Next** navigation.
- **Compact Workspace Sidebar & Extension Details:** Redesigned the Workspace sidebar into a non-wrapping VS Code-style Icon Tab Bar + Section Header, and added an **Extension Detail Modal** for curated, installed, VSIX, and OpenVSX extensions.

### Services, Database, Remote SFTP & AI Provider Innovations
- **Control Plane Services Layout, Active Ports & Docker Panel:** Reorganized `ServicesView` into 4 tabs (`Services & DB`, `Runtimes & PHP`, `Active Ports` with 1-click **Kill Process**, and `Docker` container control & logs). Added **Auto-Stop Local Services on Quit** (configurable in Settings).
- **Database Clone, SQLite Dump/Restore & AI Quick Seeder:** Added 1-click **Clone DB** (`MySQL`, `PostgreSQL`, `SQLite`), full SQLite `.sql` dump/import, and **AI Seed** row generation.
- **Remote Servers SFTP Right-Click & Download ZIP:** Added SFTP right-click context menu (**Open/Edit**, **Download File**, **Download as `.zip`**, **Copy Path**, **Delete**), file filter, and modern segmented server tabs.
- **AI Profiles, Presets, Task Routing & Project Rules:** Added 1-click API presets (`OpenRouter`, `Groq`, `DeepSeek`, `LM Studio`), **Test Connection** & **Fetch Models**, encrypted multi-profile storage with a topbar **AI Switcher**, task-based routing (`Agent` vs `Quick Tasks`) with **Auto-Fallback**, and automatic injection of `AGENTS.md` / `CLAUDE.md` / `.kuroforge/ai-rules.md`.

### Security & Performance Hardening
- **Security & Lifecycle:** Added `shell:openPath` executable blocking, removed `shell: true` from Pint formatter, defaulted DB SSL to `rejectUnauthorized: true` (with opt-in *Allow Self-Signed*), added SSH TOFU host-key verification, stripped `sshPassword` on secretless backup exports, and ensured full cleanup of API-spawned servers, file watchers, and local services on exit.
- **Performance:** Converted `listAllProjectFiles`, `searchInProjectFiles`, and `replaceInProjectFiles` to async `fs/promises`, capped file watcher burst queues, memoized conflict counting, and made Monaco conflict CodeLens registration a singleton across multi-project tabs.

---

## v1.0.3

- **Full Test Suite Execution (`tests/` + `src/`):** Enabled all 30 test suites (93 tests) under `pnpm test` and aligned `changelogParser.test.ts` with dynamic version checks.
- **Modularized API Client Modals & Helpers:** Extracted `ApiClientModals` and shared request/cURL helpers into `src/renderer/src/components/apiclient/`.
- **Desktop Identity & Lint Cleanup:** Aligned `AppUserModelId` with `com.kuroforge.app` and resolved all `no-useless-assignment` ESLint errors.

---

## v1.0.2

- **VS Code-Style 3-Zone Workspace Topbar:** Redesigned the Workspace toolbar into a compact 3-zone layout with navigation & Git on the left, Command Center in the center, and Run/Layout/Tools on the right.
- **Editor History Navigation (`Go Back` / `Go Forward`):** Jump between recently opened files directly from the topbar.
- **Command Palette (`Ctrl+Shift+P` / `>`):** Upgraded Quick Open (`Ctrl+P`) to support `>` command mode.
- **Zen Mode & Expanded Workspace Tools:** Added one-click **Zen Mode** and expanded the `⋯` Workspace Tools menu.

---

## v1.0.1

- **Persistent Terminal Sessions on Collapse:** Hiding or collapsing the Workspace terminal panel keeps PTY sessions and background servers running until the tab or workspace is closed.
- **Resizable Workspace Sidebar & AI Agent Panel:** Drag-to-resize handles (with persisted widths) for both the left Workspace sidebar and the right AI Agent panel.
- **AI Agent Input & Command Copy:** Auto-resizing prompt textarea, one-click **Copy** button on code/command blocks, and an interactive `@ Context` trigger.
- **Source Control Quick Discard All:** Added a direct **Discard All Changes** button in the `Changes` header.

---

## v1.0.0

### Highlights
Initial public release of **KuroForge** — a 100% standalone multi-stack developer cockpit unifying portable runtimes & databases, **New Project Studio (`PLAN.md`)**, **Monaco + LSP + VSIX Extensions**, **Inline AI Edit (`Ctrl+K`) & Smart Context Agent**, **API Client (HTTP / SSE / WebSocket)**, **Database Manager (MySQL / PostgreSQL / SQLite)**, and **Remote Servers (SSH / SFTP)**.

### What's Included
- **Services & Standalone Runtimes:** Portable ZIP installers for `PHP (8.1–8.4)`, `Node.js (18–22)`, `pnpm`, `Python (3.11–3.13)`, `Go (1.22–1.24)`, `Composer`, `Caddy`, `MySQL / MariaDB`, `PostgreSQL`, `Redis`, and `Mailpit` (`:1025` SMTP / `:8025` Inbox UI) with instant `current` junction switching, visual `php.ini` editor, and `.test` HTTP/HTTPS (`tls internal` + Local CA) proxy.
- **Projects & Workspace IDE:** Split-pane **New Project Studio** with AI-generated **Blueprint (`PLAN.md`)**, recursive File Watcher, Session Persistence, Auto-Save, Symbol Outline (`Ctrl+Shift+O`), inline gutter diff & **Hunk Stage / Revert**, `--all` SVG Git Graph, **Extension Manager (OpenVSX / VSIX + TextMate grammars)**, and smart ConPTY Terminal.
- **AI Coding Agent & Inline AI Edit:** Multi-provider AI CLI & API agent with Blueprint Roadmap execution, `@file` and smart context (`@routes`, `@errors`, `@git`, `@db`) mentions, plus `Ctrl+K` **Inline AI Edit** with side-by-side `DiffEditor` preview.
- **API Client:** Live server sync, multi-framework route & OpenAPI discovery, **HTTP / SSE / WebSocket** streaming, **Sanctum/SSO Browser Login**, Environments, Assertions, Collection Runner, Git-friendly `.kuroforge/api-collections.json`, and AI helpers.
- **Database Manager & Remote Servers:** Navicat-style **MySQL / PostgreSQL / SQLite (`node:sqlite`)** manager with SSH Tunnel Pool, plus 100% AI-isolated Remote Servers (SSH, SFTP, live deploy logs, and Auto Deploy on Push).
- **Security Hardening:** Electron Fuses (`EnableEmbeddedAsarIntegrityValidation`, `OnlyLoadAppFromAsar`, `EnableCookieEncryption`, disabled `RunAsNode` / `NODE_OPTIONS` / inspect), OS `safeStorage` encryption, and automatic secret redaction.
