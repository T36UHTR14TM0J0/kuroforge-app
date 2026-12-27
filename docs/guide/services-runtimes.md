# Services & Standalone Runtimes

The **Services** sidebar page is a Laragon-style control plane for local databases, caching, reverse proxies, and multi-version language runtimes. Everything installs as **100% portable ZIPs** into `~/KuroForge/runtime/` with **zero Administrator/UAC prompts**.

---

## 1. Services Control Plane (4-Tab Layout)

- **Tabbed Control Plane:** Organized into **Services & DB**, **Runtimes & PHP**, **Active Ports** (inspect listening processes with 1-click **Kill Process**), and **Docker** (container status, start/stop/restart, and live logs).
- **Start All / Stop All:** Boot or shut down all installed local services (MySQL/MariaDB, PostgreSQL, Redis, Mailpit, Caddy) in one click.
- **Auto-Stop Local Services on Quit:** Optionally shut down all KuroForge-managed local services cleanly when closing the app (configurable in **Settings → Services & Runtime**).
- **Open Runtime Folder:** Opens `~/KuroForge/runtime/` in Windows File Explorer.
- **Rescan:** Re-detects installed runtimes and active ports.
- **Top-Bar Services Popover:** Check port status (`< 50ms` concurrent TCP probing) and start/stop services from anywhere in KuroForge without leaving your current view.
- **Service Logs Modal:** Inspect the last 64 KB of any service's log file with **Refresh** and **Copy** buttons.

---

## 2. Portable Databases, Redis & Caddy

| Service | Default Port | Available Versions | Data Directory |
| --- | --- | --- | --- |
| **MySQL / MariaDB** | `3306` | `11.4`, `10.11` | `~/KuroForge/runtime/data/mysql` |
| **PostgreSQL** | `5432` | `18`, `17`, `16`, `15` | `~/KuroForge/runtime/data/postgres` |
| **Redis** | `6379` | Portable Windows (`tporadowski/redis`) | `~/KuroForge/runtime/data/redis` |
| **Mailpit** | `1025` / `8025` | Latest portable binary (`axllent/mailpit`) | `~/KuroForge/runtime/data/mailpit` |
| **Caddy** | `80` / `443` | Latest portable binary | `~/KuroForge/runtime/caddy/` |

### Automatic First-Run Initialization & Quick-Start
- On first install, MySQL/MariaDB and PostgreSQL automatically initialize their isolated `runtime/data/` directories.
- If you open **Database Manager** while MySQL or PostgreSQL is stopped, the error banner includes a **1-click Start MySQL / Start PostgreSQL** button that boots the service and refreshes your connection automatically.

---

## 3. Multi-Version Runtimes & Live Switching

Install and manage multiple versions side by side:
- **PHP:** `8.1`, `8.2`, `8.3`, `8.4`
- **Node.js:** `18`, `20`, `22`
- **Python:** `3.11`, `3.12`, `3.13`
- **Go:** `1.22`, `1.23`, `1.24`
- **Tooling:** `Composer`, `pnpm`, `Caddy`

### Installing Additional Versions (`+ Versi`)
Once a runtime is installed, the secondary install dropdown collapses behind a **`+ Versi`** button, keeping only a single **Active Version** selector visible.

### How Live Terminal Switching Works (`current` Junction)
When you change the active version in **Services**, KuroForge updates a zero-UAC directory junction:

```text
~/KuroForge/runtime/<tool>/current  ──►  ~/KuroForge/runtime/<tool>/<version>/
```

Because integrated terminals inject `~/KuroForge/runtime/<tool>/current` into `PATH`, switching PHP, Node.js, Python, Go, MySQL, or PostgreSQL **takes effect immediately in already-open terminals** (including `composer`) without restarting tabs.

---

## 4. Visual PHP Extensions & `php.ini` Editor

Click **Configure PHP** inside **Services** to manage PHP visually:
- **Toggle Extensions:** Enable or disable `curl`, `gd`, `intl`, `mbstring`, `pdo_mysql`, `pdo_pgsql`, `pdo_sqlite`, `zip`, `openssl`, `fileinfo`, and more without manually editing INI lines.
- **Edit Key Directives:** Adjust `memory_limit`, `upload_max_filesize`, `post_max_size`, `max_execution_time`, `display_errors`, and `date.timezone`.

---

## 5. Built-in Mailpit (Local SMTP Catcher)

KuroForge includes a 1-click portable **Mailpit** installer and service controller for testing emails locally without sending real emails:
1. Click **Install** on the **Mailpit** card inside **Services**, then click **Start**.
2. Mailpit listens on SMTP `127.0.0.1:1025` and serves its web inbox on `http://127.0.0.1:8025` (accessible directly via the **Inbox UI** button).
3. Configure your project's `.env` with `MAIL_HOST=127.0.0.1` and `MAIL_PORT=1025` to capture registration, password reset, and notification emails.

---

## 6. Caddy `.test` Local Proxy & Trusted Local HTTPS

KuroForge automatically generates and reloads `Caddyfile` rules so local projects can be served via clean `.test` URLs (e.g., `http://my-app.test` or `https://my-app.test`):
1. Ensure **Caddy** is installed in **Services**.
2. **(Optional) Trusted Local HTTPS:** Toggle **HTTPS: On (`tls internal`)** on the Caddy card and click **Trust Local CA** (`caddy trust`) so browsers trust `https://*.test` certificates automatically (ideal for Sanctum cookies, OAuth callbacks, PWA, and WebAuthn).
3. Open your project in **Workspace** and use **`Run ▾ → Open .test`** (or configure custom port/proxy rules under **`Run ▾ → Run & Port Config`**).
