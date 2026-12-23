# Projects & New Project Studio

The **Projects** view is your entry point for managing existing repositories, cloning remote repos, and scaffolding new full-stack applications with AI-assisted blueprints.

---

## 1. Projects Dashboard

KuroForge automatically scans every folder registered in **Settings → Workspace Roots**:
- **Live Git Badges:** Each project card shows its active branch, dirty file count (modified/untracked), and ahead/behind commit counters relative to upstream.
- **Instant Workspace Launch:** Click any project to open it in **Workspace** (projects already open in tabs keep their running terminals, dev servers, and AI tasks alive).

---

## 2. Clone Repository (GitHub Desktop-Style)

Click **Clone Repo** on the Projects toolbar to clone any remote repository:

1. **Repository URL:** Paste an **HTTPS** or **SSH** URL. KuroForge automatically extracts the repository folder name.
2. **Destination:** Pick one of your registered **Workspace Roots** or click **Browse** to choose a custom folder.
3. **Branch (Optional):** Specify a branch to checkout immediately after cloning.
4. **Live Progress:** Watch real-time `git clone --progress` output. Once complete, the repository is automatically registered and ready to open in **Workspace**.

---

## 3. Full-Screen New Project Studio (`v1.3.0`)

Click **+ New Project** to launch the split-pane **New Project Studio**.

### Left Pane — Project & Stack Configuration
1. **Prompt-First Idea Builder:**
   - Describe what you want to build in plain language, or click **quick idea chips** to populate a starting prompt (inputs auto-grow as you type).
2. **Live Runtime & Database Status Pills:**
   - See whether `PHP`, `Node`, `Python`, `Go`, `MySQL`, and `PostgreSQL` are installed and running right inside the Studio.
   - If a database service is stopped, click the **1-click Start** action directly on the status pill.
3. **Stack Templates & Presets:**
   - Choose from **AI Prompt**, **Laravel**, **Laravel + React**, **Next.js**, **React + Vite**, **Vue + Vite**, **Hono API**, **FastAPI**, **Go**, or **Go Gin**.
   - Load **`Last Used`** settings or stack-specific presets to avoid repeating configuration.
4. **Stack Add-Ons:**
   - Toggle optional packages/tooling such as **`Filament`**, **`Pest`**, **`Sanctum`**, **`shadcn/ui`**, **`Lucide`**, and **`Docker`**.
5. **Package Manager & Database Provisioning:**
   - Select JS package manager (`pnpm` / `npm`).
   - Select database (`MySQL`, `PostgreSQL`, or `SQLite`) with automatic database creation and initial migration.
6. **Collapsible Git & Docs Setup:**
   - Optionally initialize `AGENTS.md`, `README.md`, a `dev` branch (Gitflow), and a remote Git URL.

### Right Pane — Live Blueprint (`PLAN.md`) & Provisioning Timeline
- **Generate Blueprint:** Click to let AI draft a structured `PLAN.md` milestone roadmap based on your prompt and chosen stack.
- **Preview & Edit:** Review or edit the `PLAN.md` Markdown directly before provisioning.
- **Provisioning Timeline:** Watch each scaffolding step (tool preflight, project creation, dependencies, DB setup, Git init, `PLAN.md` write) execute in real time.
- **Kickstart Handoff:** When provisioning finishes, KuroForge opens the project in **Workspace** and loads `PLAN.md` into the **AI Agent Blueprint Roadmap** so you can start executing milestones immediately.
