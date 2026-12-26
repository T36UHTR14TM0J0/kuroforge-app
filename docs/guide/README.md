# Welcome to KuroForge Documentation

**KuroForge** (`v1.3.3`) is a standalone, multi-stack **Developer Control Plane** for Windows 10/11 (x64). It unifies local runtime management, code editing, Git workflows, AI coding agents, API testing, Navicat-style database administration, and remote VPS operations into one desktop workspace.

---

## Why KuroForge?

Instead of juggling separate tools — Laragon/XAMPP, VS Code, Postman, Navicat/HeidiSQL, PuTTY/WinSCP, and separate AI CLI windows — KuroForge brings them into a single, integrated cockpit with:

- **Zero External Stack Required:** Portable ZIP installers for **PHP, Node.js, pnpm, Python, Go, Composer, Caddy, MySQL/MariaDB, PostgreSQL, Redis, and Mailpit** inside `~/KuroForge/runtime/`.
- **Live Terminal Runtime Switching:** Instant version switching via zero-UAC directory junctions (`current`).
- **AI-Safe Security Boundary:** Secret redaction on local AI/history events, OS keyring encryption (`safeStorage`), and **100% manual isolation** for Remote Servers (SSH/SFTP).

---

## Overview, Comparison & Key Advantages

<video controls playsinline preload="metadata" style="width:100%;border-radius:12px;border:1px solid #27272a">
  <source src="../assets/kuroforge-showcase.webm" type="video/webm" />
</video>

![KuroForge Showcase](../assets/kuroforge-showcase.gif)

---

## Quick Links

- [Getting Started & Installation](getting-started.md)
- [Projects & New Project Studio (`PLAN.md`)](projects-studio.md)
- [Services & Runtimes (Mailpit, Caddy HTTPS, PHP)](services-runtimes.md)
- [Workspace, Editor, Extensions, Git & Terminal](workspace-terminal.md)
- [AI Coding Agent (Smart Context & Inline AI)](ai-agent.md)
- [API Client (HTTP, SSE, WebSocket & Repo Sync)](api-client.md)
- [Database Manager (MySQL, PostgreSQL & SQLite)](database-manager.md)
- [Remote Servers (SSH & SFTP)](remote-servers.md)
- [Release Notes (`v1.3.3`)](releases.md)
