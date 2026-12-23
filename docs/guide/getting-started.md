# Getting Started

KuroForge runs standalone on **Windows 10/11 (64-bit x64)** — you do **not** need Node.js, Electron, Laragon, or Docker pre-installed to launch the app.

---

## 1. Download & Installation

Download the latest build from the **[GitHub Releases](https://github.com/T36UHTR14TM0J0/kuroforge-app/releases)** page:

| Package | File | Notes |
| --- | --- | --- |
| **Windows Installer (Recommended)** | `kuroforge-<version>-setup.exe` | Standard installer with Start Menu shortcut & automatic in-app update support |
| **Portable Executable** | `KuroForge <version>.exe` | Run directly from any folder without installation |

### Windows SmartScreen Note
Because KuroForge is distributed without a paid EV Code Signing certificate, Windows SmartScreen may show *"Windows protected your PC"* on first launch. Click **More info** -> **Run anyway** to continue.

---

## 2. Standard Directory Layout (`~/KuroForge/`)

On first launch, KuroForge initializes a clean, UAC-free home directory under your user profile:

```text
~/KuroForge/
├── projects/    # Default multi-root project workspace
└── runtime/     # Managed standalone binaries & isolated data
    ├── php/
    ├── node/
    ├── python/
    ├── go/
    ├── bin/     # composer, pnpm, caddy
    ├── mysql/
    ├── postgres/
    ├── redis/
    └── data/    # Isolated database & service data directories
```

> **Tip:** You can add extra project folders (such as `D:\Projects` or `C:\Code`) anytime under **Settings → Workspace Roots**.

---

## 3. Recommended Prerequisites

| Tool | Required For | How to Set Up |
| --- | --- | --- |
| **Git for Windows** | Source Control, Clone Repo, Git Graph, Pull/Push | Install Git for Windows and ensure `git` is in `PATH` |
| **Services & Runtimes** | Local PHP, Node, Python, Go, MySQL, PostgreSQL, Redis, Caddy | 1-click install inside the **Services** sidebar page |
| **AI Providers** | AI Coding Agent & AI SQL Helper | Sign in via CLI (`agy`, `claude`, `gemini`, `codex`, `opencode`) or add an API key in **Settings** |

---

## 4. Migrating Between Devices

Use **Settings → Backup & Restore Config** to export a `.json` configuration backup (optionally including credentials). When imported on another Windows machine, secrets are automatically re-encrypted using that machine's Windows DPAPI (`safeStorage`) key.
