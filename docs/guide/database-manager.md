# Database Manager (Navicat-Style)

KuroForge includes a native **MySQL / MariaDB**, **PostgreSQL**, and **SQLite** administration client — replacing phpMyAdmin, HeidiSQL, or Navicat for both local and remote databases.

---

## 1. Sidebar Object Tree & Multi-Tab Workspace

- **Collapsible Object Tree:** Browse `Database -> Tables / Views / Functions / Triggers` with per-database object caching.
- **Unified Multi-Tab Workspace:** Open multiple table data grids, structure designers, and SQL consoles side by side.
- **1-Click `.env` Import:** Automatically import host, port, database, username, and password (or `DB_CONNECTION=sqlite` file path) from any detected project's `.env` file.
- **Native SQLite Support (`.sqlite` / `.db`):** Select **SQLite** in **Add Connection**, browse to any local `.sqlite` or `.db` file, and inspect tables, structure, indexes, foreign keys, data grid, and SQL queries powered by Node's built-in `node:sqlite`.
- **Quick-Start Banner:** If local MySQL or PostgreSQL is stopped, click **Start MySQL / PostgreSQL** directly in the error banner to boot the service and auto-refresh.

---

## 2. SSH Tunnel Pool & SSL/TLS

Connect securely to production or staging databases behind a firewall:
- **SSH Tunnel:** Link an existing saved **Remote Server** or enter a custom SSH host, port, username, password, or private key.
- **Pooled Port-Forwarding:** Backed by a pooled `ssh2` tunnel manager with automatic 60-second idle cleanup.
- **SSL/TLS:** Configurable SSL/TLS options for both MySQL and PostgreSQL (`rejectUnauthorized: true` by default, with an explicit **Allow Self-Signed** toggle when needed).

---

## 3. Data Grid & Table Structure Designer

### Interactive Data Grid
- **Batch Inline Cell Editing:** Double-click cells to edit in place; pending edits are tracked cleanly until you click **`Save (N)`** or **`Discard`**.
- **Visual Multi-Rule Filter Bar:** Build filter rules visually without writing SQL `WHERE` clauses.
- **Bulk Delete & Export:** Select multiple rows for bulk deletion, paginate through large tables, or export to **CSV**, **JSON**, and **`.sql`**.

### Table Structure Designer
- **Database & Table Operations:** Create/Drop Database, **1-Click Clone DB** (`MySQL`, `PostgreSQL`, `SQLite`), Create/Rename/Truncate/Drop Table.
- **Columns, Indexes & Foreign Keys:** Add, modify, or drop columns, inspect/manage **Indexes**, and configure **Foreign Keys**.

---

## 4. Offline Monaco SQL Runner & AI SQL Helper

- **Bundled Monaco SQL Editor:** Works 100% offline with schema-aware table and column autocomplete plus **Run Selected**.
- **`.sql` Import & Export:** Import SQL dumps or export schemas and data (including full SQLite `.sql` dump and restore).
- **AI SQL Generator & Quick Seeder:** Describe what you want to query in natural language or click **AI Seed** to generate realistic sample rows.
- **Credential Redaction:** Database passwords and connection secrets are automatically redacted from error messages.
