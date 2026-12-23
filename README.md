# KuroForge — Standalone Multi-Stack Dev Cockpit

**One desktop control plane for multi-version runtimes, local databases & Redis, code editing, Git cloning & source control, API testing, AI workflows, and remote SSH/SFTP servers — 100% standalone with zero external stack or Docker required.**

Built by **Teguh Triatmojo** • `v1.3.0` • Windows 10/11 (x64)

![KuroForge Promo](screenshots/promo.gif)

---

### Product Walkthrough

![KuroForge Demo](screenshots/demo-v2.gif)

---

## Workflow Architecture

```mermaid
flowchart LR
  P["1. Projects (+ New & Clone Repo)"] --> W["2. Workspace (Monaco + LSP + Git)"]
  W --> AI["AI Agent (Secret-Redacted & Commit)"]
  W --> SV["3. Services (Start All, DBs, Redis, Runtimes)"]
  W --> D["4. Database (MySQL & PostgreSQL)"]
  D -. "100% Manual Boundary (Zero AI)" .-> S["5. Remote Servers (SSH, SFTP, Deploy)"]
```

---

## Screenshots

| Projects Dashboard | Workspace & Git Graph |
| :---: | :---: |
| ![Projects Dashboard](screenshots/01-projects-dashboard-v2.png) | ![Workspace & Git Graph](screenshots/02-workspace-git-graph-v2.png) |

| Database Manager | Remote Servers (SSH & SFTP) |
| :---: | :---: |
| ![Database Manager](screenshots/03-database-manager-v2.png) | ![Remote Servers](screenshots/04-servers-ssh.png) |

| Laragon Control | Info & Docs |
| :---: | :---: |
| ![Laragon Control](screenshots/05-laragon-control-v2.png) | ![Info & Docs](screenshots/06-info-docs-v2.png) |

---

## Why KuroForge?

Full-stack developers constantly context-switch between **VS Code**, local stack managers, **Postman**, **Navicat/phpMyAdmin**, and **PuTTY/WinSCP**.  
**KuroForge** unifies that entire workflow into a single, fast, standalone, AI-safe desktop cockpit — from local multi-stack development to production server operations.

---

## What's New

### v1.3.0
- **Full-Screen New Project Studio:** Replaced the single-step modal with a split-pane Studio featuring a prompt-first idea builder (quick idea chips & auto-growing inputs), live runtime & database service pills with 1-click service start, stack add-ons (`Filament`, `Pest`, `Sanctum`, `shadcn/ui`, `Lucide`, `Docker`), presets (`Last Used` + stack presets), collapsible Git/Docs setup, and a live **Blueprint (`PLAN.md`)** preview/editor with AI generation and a real-time provisioning timeline.
- **Blueprint Roadmap (`PLAN.md`) & Grouped Workspace Toolbar:** Added an auto-parsing Blueprint Roadmap strip in `AgentPanel` with milestone progress tracking (`done/total`) and 1-click **Next Milestone** / **Run** execution, plus a cleaner Workspace toolbar with a **`Run ▾`** split-button dropdown and segmented layout toggles (`Files`, `Terminal`, `Agent`, `Quick Open`).
- **AI Agent File & Template Input:** Attach multiple template/code files via file picker, drag & drop, Explorer clipboard paste, or **Active Editor / Selection**, plus `@file` mention autocomplete, **Ask AI / Send to AI Agent** buttons in Explorer & Editor, and built-in + custom **Prompt Presets**.
- **Terminal Copy-Paste Fix, File Paste & Clickable Links:** Fixed duplicate `Ctrl+V` paste in xterm.js, added Explorer file/image clipboard paste & drag-and-drop path insertion, clickable file paths (`:line:col`) & URLs, plus **Clear (`Ctrl+L`)** and **Restart Shell** controls.
- **Workspace QoL & Inline Git Review:** Added recursive project File Watcher with silent reload for clean tabs, per-project Workspace Session Persistence, **Auto-Save** toggle, Image/SVG preview viewer, **Symbol Outline (`Ctrl+Shift+O`)**, inline gutter diff indicators, and **Hunk Stage / Revert** in DiffEditor.
- **Server Auto Run Top Popup & Notifications:** Added a global floating top popup (`AutoDeployToast`) with step progress bar, expandable live log, hide-to-pill toggle, and desktop notifications when Auto Deploy finishes or fails.

### v1.2.2
- **Navicat-Style Sidebar Tree & Multi-Tab Workspace:** Moved databases into a collapsible left sidebar tree (`Database -> Tables / Views / Functions / Triggers`) with per-DB object caching and a unified multi-tab workspace for opening multiple tables and SQL consoles side by side.
- **SSH Tunnel Pool & SSL/TLS:** Added SSH tunnel support (link to saved Remote Servers or custom SSH host/key/password) and SSL/TLS options for MySQL and PostgreSQL, backed by a pooled SSH port-forwarder with 60s idle cleanup.
- **Rich Data Grid & Table Designer:** Added batch inline cell editing (`Save (N)` / `Discard`), a visual multi-rule Filter Bar, multi-row selection with bulk delete, CSV/JSON export, and Indexes & Foreign Keys inspection/management in Structure view.
- **Monaco SQL Editor & Hardening:** Bundled Monaco locally in DatabaseView, added schema-aware SQL autocomplete and Run Selected, replaced native `alert()` dialogs with inline toasts, added form validation, redacted credentials from DB error messages, and hardened Electron `webPreferences` and navigation guards.

<details>
<summary><strong>Previous Releases (v1.2.1 &ndash; v1.0.1)</strong></summary>

### v1.2.1
- **Live Terminal Runtime Switching (`current` Junction):** Added zero-UAC directory junctions (`~/KuroForge/runtime/<tool>/current`) so switching PHP, Node.js, Python, Go, MySQL, or PostgreSQL versions in **Services** immediately takes effect in already-open terminals (including `composer`) without restarting tabs.
- **Cleaner Version Selector UX:** Collapsed the secondary version-install dropdown behind a **`+ Versi`** button once a multi-version runtime is installed, leaving only a single clear **Active Version** selector.

### v1.2.0
- **Dedicated `Services` Sidebar Page (Laragon-Style Control Plane):** Separated local services & runtimes out of Settings into a full-screen control plane with **Start All / Stop All**, **Open Runtime Folder**, **Service Logs Viewer** (with Refresh & Copy), and instant port status indicators.
- **100% Portable Databases, Redis & pnpm (Zero-UAC):** Added official portable ZIP installers directly into `~/KuroForge/runtime/` for **MySQL / MariaDB (`11.4`, `10.11`)**, **PostgreSQL (`17`, `16`, `15`, `18`)**, **Redis (`tporadowski/redis`)**, and **pnpm** — complete with isolated data directories under `runtime/data/`, automatic first-run DB initialization, multi-version switching, and automatic terminal `PATH` injection.
- **GitHub Desktop-Style `Clone Repo`:** Added a **Clone Repo** modal in **Projects** supporting HTTPS and SSH URLs, automatic folder name extraction, Workspace Root / Browse folder selection, optional branch checkout, live `git clone --progress` streaming, and automatic workspace registration.
- **Smart Install UI & Database Quick-Start:** Hides install buttons for already-installed tools/versions, adds a 1-click **Start MySQL / PostgreSQL** action inside the Database error banner with live top-bar status sync, and removes local Docker dependencies for a lighter standalone workflow.
- **Performance & Security Hardening:** Optimized local service status checks from ~4s to `< 50ms` via concurrent TCP port probing, switched log tailing to read only the last 64 KB, enforced HTTPS-only archive downloads with extended 10-minute timeouts, cleaned up incomplete extraction folders on failure, and validated IPC inputs.

### v1.1.0
- **Standalone Multi-Version Runtime Manager:** Zero Laragon or external stack required. Install and switch multiple versions of **PHP (8.1–8.4)**, **Node.js (18–22)**, **Python (3.11–3.13)**, **Go (1.22–1.24)**, **Composer**, **Caddy**, and **Docker Desktop** directly into `~/KuroForge/runtime/`, complete with a visual **PHP Extensions & `php.ini` Editor** and automatic `PATH` injection.
- **Caddy `.test` Local Proxy & Local Services Monitor:** Automatic `Caddyfile` reverse proxy for `.test` domains and a top-bar **Local Services** status pill + popover (MySQL `:3306`, PostgreSQL `:5432`, Redis `:6379`, Caddy `:80`, Docker Engine).
- **Multi-Stack Adapter, LSP & Docker Compose Panel:** Unified stack detection (`stackAdapter.ts`) for Laravel, PHP, Node/Next/React/Vue, Python (`.venv`/Pyright/Ruff), Go, and Rust; LRU server budgeting in LSP; a **Docker Compose** panel per project (**Up / Restart / Down / Logs**); and new **Vue + Vite**, **Hono API**, **FastAPI**, and **Go Gin** project templates.
- **Multi-Framework API Client & Security Hardening:** Live OpenAPI/Swagger sync & static route scanning for Next.js App Router, Express/Hono/Fastify, FastAPI/Flask, and Go Gin/Echo/Fiber; automatic **Secret Redaction** in History and AI events; and hardened workspace path & external URL guards.

### v1.0.6
- **Workspace Git & Source Control:** moved Git Flow into the `Changes` tab with **AI Msg**, **Commit**, **Commit & Push**, and automatic **History** logging, added **Publish Branch** / **Sync Changes**, fixed upstream-mismatch pushes (e.g. `bangga/main`), fixed unpushed commit detection, increased remote Git timeout to 60s, and standardized clean error messages across Workspace.
- **AI Agent Panel:** added clean Markdown rendering (headings, lists, blockquotes, fenced code blocks, copy button), strict anti-overflow panel constraints, and **Resend prompt** / **Retry** buttons.
- **Remote Servers (Live Log & Auto Deploy):** added real-time step-by-step deploy progress & SSH output streaming, plus opt-in **Auto Deploy on Push** with searchable **Local Project** & **Branch Guard** (`SearchSelect`), concurrency locking, and History logging.

### v1.0.5
- **API Client (Mini-Postman + AI):** dedicated sidebar module with Live Server Sync (`prepareLaravelServe`, `prepareProjectProxy`, Laragon `.test`, 1-click **Run** / **Start Server & Send**), Auto-Scan Routes (up to 1,000 routes), **Browser Login** (Laravel Sanctum / Session Cookie / SSO with automatic `Origin`, `Referer`, and `X-XSRF-TOKEN`), `multipart/form-data` file uploads, Multi-Environment manager, `Ignore SSL`, Binary/Image preview & download, Folder grouping, Collection Runner, Assertions, JSON Variable Extractor, Import/Export (cURL, Postman v2.x, OpenAPI/Swagger), Response Diff, AI Fill Body, AI Diagnose, AI Generate Test, AI Docs, and Edge-Case Security Probe.
- **Multi AI CLI Providers (No API Key required):** added **Claude Code (`claude`)**, **Gemini CLI (`gemini`)**, **OpenAI Codex CLI (`codex`)**, and **OpenCode (`opencode`)** alongside **Antigravity (`agy`)** with automatic CLI status checks and AI SQL Helper support.
- **In-App Docs:** added dedicated **Panduan API Client** and **Update & Release Notes** tabs in **Info & Docs**.

### v1.0.4
- **VS Code-style Git & Multi-Remote Branch Switcher:** clicking a remote branch (e.g. `bangga/main`) checks out or creates a local tracking branch (and prompts to create `bangga-main` or checkout detached if `main` already exists), with branch search, quick **Fetch**, `HEAD (detached)` indicator, ahead/behind (`↓N ↑N`) counters, and local branch deletion.
- **Stash & Checkout + Conflict Recovery:** added **Stash & Checkout** when uncommitted changes block branch switching, **Stash Changes** / **Pop Stash**, **Abort Merge**, and multi-remote `Push to...` support.

### v1.0.3
- **Workspace Terminal:** added `Shift+Enter` support for inserting new lines (Kitty keyboard protocol, ConPTY `win32-input-mode`, `modifyOtherKeys`, and newline fallback).
- **Full-page terminal zoom:** added a Maximize/Restore button in the terminal header to zoom the terminal to full page without resetting active sessions, with automatic `ResizeObserver` fitting.
- **Database Manager & Laragon:** friendly offline handling with a **Start Laragon** button and automatic database refresh once local MySQL/PostgreSQL starts.
- **Laragon Error Logs:** no longer shows stale error logs when Laragon is not running yet.

### v1.0.2
- **Code intelligence (LSP)** for PHP (Intelephense, bundled) and Go (`gopls`, must be installed): autocomplete, hover, diagnostics, and Go to Definition (`F12` / `Ctrl+Click`, across files).
- **Emmet** for HTML, PHP, Blade, CSS/SCSS, and JSX/TSX.
- **Search in Files & Replace All** (`Ctrl+Shift+F`) with Match Case and Regex toggles.
- **Format on Save** via Prettier, Laravel Pint, or gofmt, plus **Inline Git Blame**.
- Syntax highlighting for `.blade.php` and `.env`, Laravel/Blade/Go snippets, and editor ergonomics (word wrap, bracket colorization, sticky scroll).
- **Laragon:** automatic per-project reverse proxy (Apache/Nginx) with free-port detection, plus default Laragon path detection.
- Redesigned **New Project** dialog with a tool preflight check.

### v1.0.1
- **Remote Servers:** the service list now shows only systemd services that are actually installed on the server.

</details>

See all releases on the **[Releases](../../releases)** tab.

---
## Core Modules

### 1. Multi-Project Dashboard, `+ New Project` & `Clone Repo`
- Multi-root workspace scanner with live Git status (branch, dirty count, ahead/behind).
- **Clone Repository (GitHub Desktop-Style):** Clone HTTPS/SSH repositories with auto-detected folder names, optional branch checkout, and live `git clone --progress` streaming.
- Built-in `+ New Project` scaffolding for **AI Prompt**, **Laravel**, **Laravel + React**, **Next.js**, **React + Vite**, **Vue + Vite**, **Hono API**, **FastAPI**, **Go**, and **Go Gin**.
- Automatic JS package manager selection, database provisioning (**MySQL / PostgreSQL / SQLite** + auto-migrate), and Gitflow (`dev` branch) setup.

### 2. Zero-Context-Switch Workspace & AI Agent
- **Persistent Multi-Project Tabs & Session Restore**: Keep terminals, dev servers, and AI tasks alive while switching projects, with automatic per-project tab & layout persistence.
- **Monaco Editor + Side-by-Side Diff + Inline Git Review**: Red/green diff highlights, inline gutter diff indicators, **Hunk Stage / Revert**, **Auto-Save**, **File Watcher**, **Image/SVG Preview**, `Ctrl+P` Quick File Search, and `Ctrl+Shift+O` **Symbol Outline**.
- **VS Code-Style Source Control**: Staged & Unstaged changes, Stage/Unstage/Discard, `...` remote menu (**Pull**, **Pull from...**, **Push**, **Push to...**, **Sync**, **Fetch**), SVG **Git Graph** with clickable commit file diffs, and **Merge Flow** (`From -> To`).
- **Code Intelligence (LSP) & Formatting**: PHP (Intelephense, bundled), TypeScript/JS, Python (`.venv` Pyright/Ruff), Go (`gopls`), and Rust with autocomplete, hover, diagnostics, Go to Definition (`F12` / `Ctrl+Click`), Emmet, and **Format on Save**.
- **Smart ConPTY Terminal** (`xterm.js` + `node-pty`): Multi-tab & split-pane terminal with live runtime switching, Explorer file/image paste & drag-and-drop path insertion, clickable file paths (`:line:col`) & URLs, search (`Ctrl+F`), **Clear (`Ctrl+L`)**, and **Restart Shell**.
- **AI Coding Agent**: Supports Antigravity (`agy`), Claude Code, Gemini CLI, Codex CLI, OpenCode, Gemini, OpenAI, and Ollama with **file/template attachments**, `@file` autocomplete, **Prompt Presets**, live tool stream, and Commit & Push automation.

### 3. API Client (Mini-Postman + AI)
- **Project-Aware & Live Server Sync**: Auto-detects active project URLs, shows live running status, and starts local servers on demand.
- **Auto-Scan Routes & AI Fill Body**: Discovers Laravel/API routes and generates realistic JSON payloads from controller validation rules.
- **Complete Auth & Testing**: Bearer Token auto-capture, Browser Login (Sanctum/Cookie/SSO), Form-Data file uploads, Multi-Environment, Assertions, Collection Runner, Import/Export (cURL, Postman, OpenAPI), Response Diff, AI Docs, and Edge-Case Security Probe.

### 4. Database Manager (MySQL & PostgreSQL)
- Navicat-style collapsible sidebar tree (`Database -> Tables / Views / Functions / Triggers`), unified multi-tab workspace, and 1-click `.env` project import.
- Remote **SSH Tunnel** (pooled port-forwarding via `ssh2`) and **SSL/TLS** support, plus Create/Drop Database, Create/Rename/Truncate/Drop Table, and **Table Designer** (Columns, Indexes, Foreign Keys).
- Interactive Data Grid (batch inline cell editing, visual multi-rule Filter Bar, multi-row bulk delete, CSV/JSON export), Monaco SQL Runner with schema-aware autocomplete, Run Selected, AI SQL Helper, and `.sql` Import/Export.

### 5. Remote Servers (SSH & SFTP — 100% AI-Isolated)
- **Overview & Service Control**: Uptime, Load Average, Memory, Disk, and systemd service status/restart.
- **Multi Deploy Scripts & Auto Run Top Popup**: Save multiple multi-line deployment presets per server (with `~/` path support) and opt-in **Auto Deploy on Push** with a global floating **top progress popup, expandable live log, hide-to-pill toggle, and desktop notifications**.
- **Interactive SSH Terminal**: Full `xterm.js` + `ssh2` shell with right-click Copy/Paste.
- **SFTP File Browser**: Browse directories, edit config files (`.env`, Nginx), upload, download, create folders, and delete.
- **Remote Logs**: Tail server logs with presets and 1-click Copy Log.

### 6. Dedicated `Services` Control Plane & Caddy `.test` Proxy
- **Start All / Stop All & Service Logs:** Manage **MySQL / MariaDB (`:3306`)**, **PostgreSQL (`:5432`)**, and **Redis (`:6379`)** with 1-click portable ZIP installation, automatic data initialization under `~/KuroForge/runtime/data/`, version switching, and live log viewing.
- **Multi-Version Runtime Manager (`~/KuroForge/runtime/`):** 1-click install & active version switching for PHP (`8.1–8.4`), Node.js (`18–22`), pnpm, Python (`3.11–3.13`), Go (`1.22–1.24`), Composer, and Caddy.
- **PHP Extensions & `php.ini` Editor:** Toggle extensions (`curl`, `gd`, `intl`, `mbstring`, `pdo_mysql`, `pdo_pgsql`, `pdo_sqlite`, `zip`, etc.) and edit INI directives visually.
- **Caddy `.test` Local Proxy & Quick-Toggle Popover:** Automatic reverse proxy for `.test` domains and a top-bar **Services** popover for instant Start/Stop from anywhere in the app.

---

## Security & Architecture

- **AI-Isolated Server Boundary**: All SSH keys, server passwords, remote logs, SFTP operations, and deploy scripts are strictly manual — **AI modules have zero access to server credentials or execution**.
- **Windows DPAPI Encryption**: Database passwords, SSH passwords, and AI API keys are encrypted locally using Electron `safeStorage`.
- **Local-First Storage**: All configurations stay on your machine (`%APPDATA%\kuroforge`).

---

## Prerequisites & Preparation

KuroForge runs standalone on **Windows 10/11 (64-bit x64)** — you do **not** need to install Node.js or Electron just to launch the app.

Depending on which modules you use, prepare these tools:

| Tool | Required For | Notes |
| :--- | :--- | :--- |
| **Git for Windows** | Source Control, Clone Repo, Git Graph, Merge Flow, Pull/Push | Ensure `git` is available in `PATH` |
| **Standalone Services & Runtimes** (`MySQL/MariaDB`, `PostgreSQL`, `Redis`, `PHP`, `Node`, `pnpm`, `Python`, `Go`, `Caddy`) | Local databases & execution | 100% Portable ZIP — 1-click install inside the **Services** sidebar page |
| **Antigravity (`agy` CLI)** | AI Agent using Antigravity provider | Optional — you can also use Claude Code, Gemini CLI, Codex, OpenCode, Gemini, OpenAI, or Ollama |

---

## Download & Installation (Windows x64)

Download the latest release from the **[Releases](../../releases)** tab:
- **Installer (Recommended):** `kuroforge-1.3.0-setup.exe`
- **Portable (No Install):** `KuroForge 1.3.0.exe`

### Windows SmartScreen Note
Because KuroForge is currently distributed without a paid EV Code Signing certificate, Windows SmartScreen may show *"Windows protected your PC"* on first launch. Click **More info** -> **Run anyway** to proceed.

### Migrating Between Devices
Use **Settings -> Backup & Restore Config** to export a `.json` backup (optionally including credentials) and import it on your new machine so secrets are re-encrypted with the new machine's Windows DPAPI key.

---

## FAQ & Troubleshooting

- **How do I install or switch PHP, Node.js, Python, Go, MySQL, PostgreSQL, or Redis versions?**  
  Open the **Services** sidebar page and click **Install** on any runtime/service. Active version switches take effect immediately in open terminals via `~/KuroForge/runtime/<tool>/current`.
- **`agy` CLI is not detected in AI Agent.**  
  Verify `agy models` works in CMD/PowerShell and you are signed in, or switch AI Provider in **Settings** to Claude Code, Gemini CLI, Codex, OpenCode, Gemini, OpenAI, or Ollama.
- **How do I pass template files or code snippets to AI Agent?**  
  Click **File** or **Editor Aktif** in the AI Agent composer, drag & drop files, paste copied files from Explorer, or type `@` to autocomplete files from your project.

---

## Tech Stack
- **Desktop & IPC:** Electron, Vite, TypeScript
- **UI & Editors:** React, Tailwind CSS v4, Monaco Editor, xterm.js
- **Native Drivers:** `node-pty`, `mysql2`, `pg`, `ssh2`
