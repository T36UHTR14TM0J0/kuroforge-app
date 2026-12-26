# Release Notes

Official Windows installers (`kuroforge-<version>-setup.exe`) and portable executables (`KuroForge <version>.exe`) are published on **[GitHub Releases](https://github.com/T36UHTR14TM0J0/kuroforge-app/releases)**.

---

## v1.3.3 — Latest

### Highlights
**Inline AI Edit (`Ctrl+K`)**, **Smart Context Mentions (`@routes`, `@errors`, `@git`, `@db`)**, built-in **Mailpit** local SMTP catcher, **Trusted Local HTTPS (`.test` via Caddy Local CA)**, native **SQLite** database support, **WebSocket & SSE** streaming in API Client, Git-friendly `.kuroforge/api-collections.json`, and **VSIX TextMate grammar** conversion.

---

## v1.3.2

### Highlights
Integrated **Extension Manager** (OpenVSX search/install + local `.vsix` parser) and **LSP Code Actions** in Monaco.

---

## v1.3.0

### Highlights
Full-screen **New Project Studio**, **Blueprint Roadmap (`PLAN.md`)**, grouped Workspace toolbar, AI Agent file/template attachments, smarter ConPTY Terminal, inline Git Hunk Stage/Revert, and Auto Deploy top progress notifications.

### New Features
- **Full-Screen New Project Studio:** Split-pane Studio with prompt-first idea builder (quick idea chips & auto-growing inputs), live runtime & database service pills with 1-click Start, stack add-ons (`Filament`, `Pest`, `Sanctum`, `shadcn/ui`, `Lucide`, `Docker`), presets, collapsible Git/Docs setup, and AI-generated **Blueprint (`PLAN.md`)** preview/editor with live provisioning timeline.
- **Blueprint Roadmap (`PLAN.md`) in Workspace:** Auto-parsing collapsible milestone strip in `AgentPanel` (`done/total`) with 1-click **Next Milestone** / **Run** execution and seamless kickstart handoff from New Project Studio.
- **Grouped Workspace Toolbar:** Consolidated **`Run ▾`** split-button (`Run`, `Build`, `Open .test`, `Run & Port Config`) and segmented layout pill (`Files`, `Terminal`, `Agent`, `Quick Open`).
- **AI Agent File & Template Input:** Multi-file/template attachment via picker, drag & drop, Explorer clipboard paste, **Active Editor / Selection**, `@file` mention autocomplete, **Send to AI Agent** buttons, and built-in/custom **Prompt Presets**.
- **Workspace QoL & Inline Git Review:** Recursive File Watcher with silent reload for clean tabs, per-project Session Persistence, **Auto-Save**, Image/SVG preview, **Symbol Outline (`Ctrl+Shift+O`)**, inline gutter diff indicators, and **Hunk Stage / Revert** in DiffEditor.
- **Server Auto Run Top Popup & Notifications:** Floating `AutoDeployToast` with step progress bar, expandable live log, hide-to-pill toggle, and desktop notifications on completion/failure.

### Fixes & Improvements
- **Terminal Copy-Paste & Links:** Fixed duplicate `Ctrl+V` paste in xterm.js, added Explorer file/image paste & drag-and-drop path insertion, clickable file paths (`:line:col`) & URLs, **Clear (`Ctrl+L`)**, and **Restart Shell**.

---

## v1.2.2

### Highlights
Navicat-style Database Manager overhaul with sidebar object tree, multi-tab workspace, pooled SSH tunneling, and bundled offline Monaco SQL editor.

- **Sidebar Object Tree & Multi-Tab Workspace:** `Database -> Tables / Views / Functions / Triggers` with per-DB object caching and side-by-side table/SQL tabs.
- **SSH Tunnel Pool & SSL/TLS:** Link saved Remote Servers or custom SSH host/key/password with 60s pooled port-forwarding and SSL/TLS options.
- **Rich Data Grid & Table Designer:** Batch inline cell editing (`Save (N)` / `Discard`), visual multi-rule Filter Bar, bulk delete, CSV/JSON export, and Indexes & Foreign Keys designer.
- **Monaco SQL & Hardening:** Bundled Monaco locally, schema-aware SQL autocomplete, Run Selected, inline toasts, credential redaction in DB errors, and hardened Electron `webPreferences`.

---

## v1.2.1

- **Live Terminal Runtime Switching (`current` Junction):** Zero-UAC directory junctions (`~/KuroForge/runtime/<tool>/current`) so switching PHP, Node.js, Python, Go, MySQL, or PostgreSQL versions immediately takes effect in open terminals without restarting tabs.
- **Cleaner Version Selector UX:** Collapsed secondary version-install dropdown behind **`+ Versi`**.

---

## v1.2.0

- **Dedicated `Services` Control Plane (Laragon-Style):** Full-screen control plane with **Start All / Stop All**, **Open Runtime Folder**, **Service Logs Viewer**, and fast `< 50ms` TCP port monitoring.
- **100% Portable Databases, Redis & pnpm:** Official portable ZIP installers into `~/KuroForge/runtime/` for **MySQL / MariaDB (`11.4`, `10.11`)**, **PostgreSQL (`17`, `16`, `15`, `18`)**, **Redis**, and **pnpm** with isolated `runtime/data/`.
- **GitHub Desktop-Style `Clone Repo`:** HTTPS/SSH cloning with auto folder naming, branch checkout, and live `git clone --progress` streaming.
- **Pure Standalone Focus & Hardening:** Removed Docker dependencies, added 1-click DB start in error banners, enforced HTTPS-only downloads, and switched log tailing to 64 KB chunks.

---

## Older Releases (v1.1.0 – v1.0.1)

See the full history in [CHANGELOG.md](https://github.com/T36UHTR14TM0J0/kuroforge/blob/main/CHANGELOG.md) or browse **[GitHub Releases](https://github.com/T36UHTR14TM0J0/kuroforge-app/releases)**.
