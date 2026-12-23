# Database Manager

KuroForge includes a native **MySQL / MariaDB** and **PostgreSQL** client styled after Navicat — removing the need for phpMyAdmin, HeidiSQL, or separate desktop clients.

---

## 1. Object Tree & Multi-Tab Workspace

- **Collapsible Sidebar Tree:** Browse `Database -> Tables / Views / Functions / Triggers` with per-database object caching.
- **Multi-Tab Workspace:** Open multiple table grids, structure designers, and SQL consoles side by side.
- **1-Click `.env` Import & Quick-Start:** Automatically import connection details from a project's `.env`, and start local MySQL/PostgreSQL directly from the error banner if offline.

---

## 2. SSH Tunnel Pool & SSL/TLS

- Connect securely to remote databases via **SSH Tunnel** (reuse saved **Remote Servers** or enter custom SSH host/key/password).
- Backed by a pooled `ssh2` port-forwarder with automatic 60-second idle cleanup.
- Supports **SSL/TLS** connection options for both MySQL and PostgreSQL.

---

## 3. Data Grid & Table Structure Designer

### Interactive Data Grid
- **Batch Inline Cell Editing:** Edit multiple cells in place and apply with `Save (N)` or `Discard`.
- **Visual Multi-Rule Filter Bar:** Filter rows without writing raw `WHERE` clauses.
- **Bulk Actions & Export:** Multi-row selection with bulk delete, pagination, plus **CSV**, **JSON**, and **`.sql`** export/import.

### Structure Designer
- Create/Drop Databases and Create/Rename/Truncate/Drop Tables.
- Add, modify, or drop **Columns**, **Indexes**, and **Foreign Keys**.

---

## 4. Monaco SQL Runner & AI SQL Helper

- **Bundled Monaco SQL Editor:** Works 100% offline with schema-aware table/column autocomplete and **Run Selected**.
- **AI SQL Generator:** Describe the query you need in natural language and insert/run the generated SQL.
- Credentials are automatically redacted from database error messages.
