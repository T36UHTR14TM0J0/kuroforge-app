# Services & Standalone Runtimes

The **Services** sidebar page is a Laragon-style control plane for managing local databases, caching, reverse proxies, and multi-version language runtimes — **100% portable and zero-UAC** inside `~/KuroForge/runtime/`.

---

## 1. Services Control Plane

- **Start All / Stop All:** Boot or stop your local stack with one click.
- **Fast Port Monitoring:** Concurrent TCP port probing (`< 50ms`) keeps status indicators responsive in both **Services** and the top-bar **Services** popover.
- **Service Logs Viewer:** Inspect the tail of service logs (Refresh & Copy) without opening external log files.
- **Open Runtime Folder:** Jump straight to `~/KuroForge/runtime/` in File Explorer.

### Supported Portable Services

| Service | Default Port | Notes |
| --- | --- | --- |
| **MySQL / MariaDB** | `3306` | Portable `11.4` / `10.11` with isolated `runtime/data/` & auto-init |
| **PostgreSQL** | `5432` | Portable `15` / `16` / `17` / `18` with isolated `runtime/data/` & auto-init |
| **Redis** | `6379` | Portable Windows build (`tporadowski/redis`) |
| **Caddy** | `80` | Local `.test` domain reverse proxy |

---

## 2. Multi-Version Runtime Manager

Install and switch versions inside **Services** without touching Windows System `PATH` or requiring Administrator privileges:

- **PHP:** `8.1`, `8.2`, `8.3`, `8.4`
- **Node.js:** `18`, `20`, `22`
- **Python:** `3.11`, `3.12`, `3.13`
- **Go:** `1.22`, `1.23`, `1.24`
- **Tooling:** `Composer`, `pnpm`, `Caddy`

### Instant Live Terminal Switching (`current` Junction)
When you switch an active version in **Services**, KuroForge updates a zero-UAC directory junction at:

```text
~/KuroForge/runtime/<tool>/current
```

Already-open terminals in **Workspace** (including `composer`, `php`, `node`, `python`, `go`, `mysql`, and `psql`) pick up the new version **immediately** without restarting terminal tabs.

---

## 3. PHP Extensions & `php.ini` Editor

For PHP runtimes, **Services** provides a visual editor to:
- Toggle common extensions (`curl`, `gd`, `intl`, `mbstring`, `pdo_mysql`, `pdo_pgsql`, `pdo_sqlite`, `zip`, etc.).
- Edit key INI directives (`memory_limit`, `upload_max_filesize`, `post_max_size`, `max_execution_time`, `display_errors`, `date.timezone`).

---

## 4. Caddy `.test` Local Proxy

KuroForge automatically manages a `Caddyfile` for local `.test` domains so your projects can be accessed cleanly at `http://<project>.test` alongside automatic project Run & Build detection.
