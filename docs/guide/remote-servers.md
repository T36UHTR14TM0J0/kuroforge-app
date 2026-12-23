# Remote Servers (SSH & SFTP)

The **Remote Servers** module provides VPS management, deployment automation, interactive SSH, and SFTP file browsing.

> **100% AI-Isolated Boundary:** Remote Servers is strictly manual. AI modules have **zero** access to server credentials, SSH sessions, SFTP files, or deploy execution.

---

## 1. Server Overview & Service Control

- Connect using **Password** or **SSH Private Key** (encrypted locally via Windows DPAPI `safeStorage`).
- View live server health metrics: **Uptime**, **Load Average**, **Memory**, and **Disk** usage.
- Inspect and restart installed `systemd` services directly from the UI.

---

## 2. Deploy Scripts & Auto Deploy on Push

### Multi-Preset Deploy Scripts
- Save multiple multi-line deployment presets per server (with `~/` path expansion support).
- Stream live **Step X/Y** progress bars and real-time SSH `stdout`/`stderr` logs.

### Opt-In Auto Deploy on Push
- Bind a deploy preset to a specific **Local Project** and **Branch Guard** (`SearchSelect`).
- Includes concurrency locking to prevent overlapping deploys and automatic History logging.
- **Global Top Progress Popup (`AutoDeployToast`):** Shows a floating progress bar, expandable live log, hide-to-pill toggle, and desktop notifications when Auto Deploy finishes or fails.

---

## 3. Interactive SSH Terminal & SFTP Browser

- **Interactive SSH Shell:** Full `xterm.js` + `ssh2` terminal with right-click Copy/Paste.
- **SFTP File Browser:** Browse remote directories, edit config files (`.env`, Nginx), upload, download, create folders, and delete files.
- **Remote Logs:** Tail server logs using quick presets with 1-click Copy Log.
