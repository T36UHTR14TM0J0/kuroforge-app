# Getting Started

**KuroForge** runs 100% standalone on **Windows 10 / 11 (64-bit x64)** — you do **not** need to install Node.js, Electron, Laragon, XAMPP, or Docker to launch or use the app.

---

## 1. Download & Installation

Download the latest release from **[GitHub Releases](https://github.com/T36UHTR14TM0J0/kuroforge-app/releases)**:

| Package | Filename Pattern | Best For |
| --- | --- | --- |
| **Windows Installer (Recommended)** | `kuroforge-<version>-setup.exe` | Standard desktop installation with Start Menu shortcut & automatic in-app update support |
| **Portable Executable** | `KuroForge <version>.exe` | USB drives or zero-install setups — run directly from any folder |

### Bypassing Windows SmartScreen (First Launch)
Because KuroForge is currently distributed without a paid EV Code Signing certificate, Windows Defender SmartScreen may display *"Windows protected your PC"* on first launch:
1. Click **More info** on the SmartScreen dialog.
2. Click **Run anyway** to launch KuroForge.

---

## 2. Standard Directory Layout (`~/KuroForge/`)

On first launch, KuroForge displays a **First-Run Onboarding** modal and initializes a clean, UAC-free directory structure under your Windows user profile (`%USERPROFILE%\KuroForge\`):

```text
~/KuroForge/
├── projects/            # Default multi-root project workspace
└── runtime/             # Managed standalone binaries & isolated data (Zero-UAC)
    ├── php/             # Multi-version PHP (8.1–8.4) + current/ junction
    ├── node/            # Multi-version Node.js (18–22) + current/ junction
    ├── python/          # Multi-version Python (3.11–3.13) + current/ junction
    ├── go/              # Multi-version Go (1.22–1.24) + current/ junction
    ├── bin/             # Composer, pnpm, Caddy
    ├── mysql/           # Portable MySQL / MariaDB (11.4, 10.11) + current/
    ├── postgres/        # Portable PostgreSQL (15–18) + current/
    ├── redis/           # Portable Redis
    └── data/            # Isolated database & service data directories (survives version switches)
```

### App Configuration Storage
All app settings, workspace roots, server presets, API collections, and encrypted credentials are stored locally in:
```text
%APPDATA%\kuroforge\
```

---

## 3. First-Run Setup Checklist

Follow these 4 steps to get a complete local-to-prod environment ready in minutes:

1. **Add Workspace Roots (Optional):**
   - By default, KuroForge scans `~/KuroForge/projects/`.
   - If your existing projects live in `D:\Projects` or `C:\Code`, open **Settings → Workspace Roots** and add those folders.
2. **Install Git for Windows:**
   - Ensure `git` is installed and available in your Windows `PATH` (required for Clone Repo, Source Control, Git Graph, and Merge Flow).
3. **Install & Start Local Services:**
   - Open the **Services** page in the left sidebar.
   - Install your preferred **PHP**, **Node.js**, **MySQL/MariaDB** or **PostgreSQL**, **Redis**, and **Caddy** with 1 click, then press **Start All**.
4. **Configure an AI Provider (Optional):**
   - Open **Settings → AI Providers** to verify CLI agents (`agy`, `claude`, `gemini`, `codex`, `opencode`) or add an API key (Gemini, OpenAI, Ollama, Custom).

---

## 4. In-App Updates & Device Migration

### Checking for Updates
- Open **Info & Docs** in the sidebar and click **Check for Updates**.
- KuroForge checks `T36UHTR14TM0J0/kuroforge-app` for the latest non-draft release and displays a direct **Download** button when a newer version is available.

### Migrating to Another PC
1. On your old machine, go to **Settings → Backup & Restore Config** and export a `.json` backup (choose whether to include credentials).
2. On your new machine, install KuroForge and import that `.json` file under **Settings → Backup & Restore Config**.
3. KuroForge automatically re-encrypts imported credentials using the new machine's Windows DPAPI (`safeStorage`) key.
