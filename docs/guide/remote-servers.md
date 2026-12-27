# Remote Servers (SSH & SFTP)

The **Remote Servers** module gives you full VPS control, deployment automation, interactive SSH, and SFTP file management.

> **100% AI-Isolated Security Boundary:** Remote Servers is strictly manual. AI modules have **zero** access to server credentials, SSH sessions, SFTP files, or deploy execution.

---

## 1. Server Setup & Health Monitoring

- **Authentication & Host Verification:** Connect via **Password** or **SSH Private Key** (encrypted locally using Windows DPAPI `safeStorage`), with a **Test SSH** button before saving and **TOFU (Trust On First Use)** SSH host-key verification.
- **Overview & Health:** Monitor **Uptime**, **Load Average**, **Memory**, and **Disk** usage.
- **Systemd Service Control:** Lists only `systemd` services actually installed on the server (e.g., `nginx`, `apache2`, `mysql`, `mariadb`, `postgresql`, `redis-server`, `docker`) with 1-click **Restart**.

---

## 2. Deploy Scripts & Auto Deploy on Push

### Multi-Preset Deploy Scripts
- Save multiple multi-line deployment presets per server.
- Supports `~/` project paths (automatically expanded to `$HOME`) and chains commands safely.
- Streams real-time **Step X/Y** progress bars and live SSH `stdout`/`stderr` output with auto-scroll.

### Opt-In Auto Deploy on Push
1. Enable **Auto Deploy on Push** on a deploy preset.
2. Select the **Local Project** and **Branch Guard** using searchable `SearchSelect` dropdowns (so pushes to other branches never trigger production deploys).
3. Built-in concurrency locking prevents overlapping deploy runs, and every run is logged to **History**.
4. **Global Top Progress Popup (`AutoDeployToast`):** Appears at the top of KuroForge with a step progress bar, expandable live log, hide-to-pill toggle, and Windows desktop notifications when a deploy succeeds or fails.

---

## 3. Interactive SSH Terminal, SFTP & Remote Logs

- **Interactive SSH Terminal:** Full `xterm.js` + `ssh2` shell with right-click Copy/Paste (`Ctrl+Shift+C` / `Ctrl+V`).
- **SFTP File Browser:** Segmented server layout with file filter and **Right-Click Context Menu** (**Open/Edit**, **Download File**, **Download as `.zip`**, **Copy Path**, **Delete**), plus upload and folder creation.
- **Remote Logs:** Tail server logs with quick presets (Nginx/Apache or custom paths) and a 1-click **Copy Log** button.
