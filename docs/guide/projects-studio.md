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

## 3. 5-Stage New Project Studio (`v1.0.6`)

Click **+ New Project** to launch the full-bleed **New Project Studio** with two modes: **Diskusi Dulu** (5-stage AI-guided pipeline) and **Langsung Buat** (fast direct setup).

### Guided 5-Stage Pipeline (`Diskusi Dulu`)
1. **Stage 1 — Diskusi Ide (Squad Discovery Room):**
   - Brainstorm with a 4-member product & engineering squad (**Tigreal • PM**, **Natan • Tech Lead**, **Kagura • UI/UX**, **Claude • Marketing**) or switch to **Solo** mode.
   - Features **Live Typing Sequence**, clickable **Hero Cards** to target questions, **Lanjut Adu Argumen** (autonomous huddle), **Cari Celah Ide** (Devil's Advocate), and clickable **Pilih Jawaban Cepat** cards.
   - **Tigreal (PM)** automatically updates the structured **Ringkasan Kebutuhan** in the background (with 1-click **Salin** and **Edit**), while **Claude**'s pitch auto-fills the `README.md` description.
2. **Stage 2 — Pilih Teknologi:**
   - **Natan (Tech Lead)** automatically recommends the best stack and database with reasoning based on your requirements, or you can discuss trade-offs and override manually.
3. **Stage 3 — Rencana Kerja (`PLAN.md`):**
   - Review or edit the generated `PLAN.md` (architecture, DB schema, endpoints/UI, and milestones) and request targeted changes via **Revisi AI**.
4. **Stage 4 — Pengaturan:**
   - Configure project slug, parent folder, stack add-ons (`Filament`, `Pest`, `Sanctum`, `shadcn/ui`, `Lucide`, `Docker`), database name & local service auto-start, `AGENTS.md` / `README.md` generation, Gitflow (`main` / `dev`), and post-scaffold action.
5. **Stage 5 — Buat Project:**
   - Watch each provisioning phase execute in real time, then open directly in **Workspace** with `PLAN.md` ready for Milestone 1.

### Persistent Project Drafts
In-progress discovery chats and blueprints are auto-saved locally and listed on the **Projects Dashboard** with their stage badge so you can resume or delete drafts anytime.
