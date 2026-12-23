# Projects & New Project Studio

The **Projects** dashboard scans all configured Workspace Roots and displays live Git status (active branch, modified/untracked file count, and ahead/behind counters) across your repositories.

---

## 1. Clone Repository (GitHub Desktop-Style)

Click **Clone Repo** on the Projects dashboard to clone any repository:
- Supports **HTTPS** and **SSH** URLs with automatic folder name extraction.
- Choose a registered **Workspace Root** or browse to any custom destination folder.
- Optionally specify a target **branch** to checkout.
- Displays live `git clone --progress` output and automatically registers the project in your workspace.

---

## 2. Full-Screen New Project Studio

Click **+ New Project** to open the split-pane **New Project Studio** (`v1.3.0`):

### Prompt-First Idea Builder
- Describe what you want to build (with quick idea chips and auto-growing inputs).
- **Live Blueprint (`PLAN.md`)**: Generate an AI-powered project roadmap directly in the Studio, preview or edit it before provisioning, and watch the real-time provisioning timeline.

### Stack Presets & Add-Ons
- **Supported Stacks:** AI Prompt, **Laravel**, **Laravel + React**, **Next.js**, **React + Vite**, **Vue + Vite**, **Hono API**, **FastAPI**, **Go**, and **Go Gin**.
- **Stack Add-Ons:** Toggle extras like `Filament`, `Pest`, `Sanctum`, `shadcn/ui`, `Lucide`, and `Docker`.
- **Presets:** Reuse `Last Used` settings or pick stack-specific presets.

### Live Runtime & Database Pills
- See active runtime and database service status right inside the Studio, with **1-click Start** if MySQL or PostgreSQL is not running yet.
- Configure JS package manager (`pnpm` / `npm`), database provisioning (**MySQL / PostgreSQL / SQLite** + auto-create DB & migrate), and collapsible **Git / Docs setup** (`AGENTS.md`, `README.md`, `dev` branch, remote URL).

### Kickstart Handoff
Once provisioning finishes, KuroForge opens the project in **Workspace** and hands off your `PLAN.md` milestones directly into the **AI Agent Blueprint Roadmap**.
