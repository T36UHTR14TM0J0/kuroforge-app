# Welcome to KuroForge Documentation

**KuroForge** (`v1.3.0`) is a standalone, multi-stack **Developer Control Plane** for Windows 10/11 (x64). It unifies local runtime management, code editing, Git workflows, AI coding agents, API testing, Navicat-style database administration, and remote VPS operations into one desktop workspace.

---

## Why KuroForge?

Instead of juggling separate tools — Laragon/XAMPP, VS Code, Postman, Navicat/HeidiSQL, PuTTY/WinSCP, and separate AI CLI windows — KuroForge brings them into a single, integrated cockpit with:

- **Zero External Stack Required:** Portable ZIP installers for **PHP, Node.js, pnpm, Python, Go, Composer, Caddy, MySQL/MariaDB, PostgreSQL, and Redis** inside `~/KuroForge/runtime/`.
- **Live Terminal Runtime Switching:** Instant version switching via zero-UAC directory junctions (`current`).
- **AI-Safe Security Boundary:** Secret redaction on local AI/history events, OS keyring encryption (`safeStorage`), and **100% manual isolation** for Remote Servers (SSH/SFTP).

---

## Workflow Overview

```text
1. Projects Dashboard   ──►  Scan multi-root Git repos, Clone Repo, or + New Project Studio
2. Services & Runtimes  ──►  Start All DBs/Redis/Caddy & switch PHP/Node/Python/Go live
3. Workspace            ──►  Monaco + LSP, Git Diff/Graph/Merge, ConPTY Terminal, AI Agent
4. API Client           ──►  OpenAPI sync, auto-scan routes, Browser Login, Collection Runner
5. Database Manager     ──►  Object tree, SSH Tunnel Pool, Inline Grid Edit, Monaco SQL
6. Remote Servers       ──►  Manual SSH/SFTP, Deploy Scripts & Auto Deploy on Push
```

---

## Quick Links

- [Getting Started & Installation](getting-started.md)
- [Services & Runtimes (Laragon-Style Control Plane)](services-runtimes.md)
- [New Project Studio & Blueprint `PLAN.md`](projects-studio.md)
- [Workspace, Git & Terminal](workspace-terminal.md)
- [Release Notes](releases.md)
