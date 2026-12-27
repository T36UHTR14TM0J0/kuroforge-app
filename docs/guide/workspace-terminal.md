# Workspace, Editor, Git & Terminal

**Workspace** is KuroForge's multi-project coding environment. Switching between project tabs preserves running dev servers, open terminal shells, and active AI Agent tasks.

---

## 1. Workspace Layout, Persistence & File Watcher

### Grouped Workspace Toolbar
- **`Run ▾` Split-Button:**
  - **Run:** Starts the auto-detected dev server for the project stack (Laravel, Next.js, Vite, FastAPI, Go, Rust, etc.).
  - **Build:** Runs the stack's production build command.
  - **Open `.test`:** Opens the project's Caddy `.test` URL in your browser.
  - **Run & Port Config:** Customize the run command or target port per project.
- **Compact Workspace Sidebar & Toolbar:** Non-wrapping VS Code-style Icon Tab Bar + Section Header, plus a 3-zone topbar with **Go Back / Go Forward** history, Command Palette (`Ctrl+Shift+P`), **Zen Mode**, and clickable **Project Runtime Versions** badge.
- **Per-Project Dynamic Multi-Language Runtime:** Auto-detects and isolates runtime versions per project for **PHP** (`composer.json`, `.php-version`), **Node.js** (`.nvmrc`, `.node-version`, `package.json`), **Python** (`.python-version`, `pyproject.toml`), **Go** (`go.mod`, `.go-version`), **Composer**, and **pnpm** across Terminal ConPTY, Formatters, API Client servers, and LSPs.
- **`.env` Visual Editor & `.env.example` Diff Checker:** Structured `.env*` manager with secret masking, missing-key diff detection, 1-click **Sync Missing Keys**, and `APP_KEY` / hex secret generators.
- **Tasks & Scripts Runner (+ Custom Tasks):** Sidebar tab discovering `package.json`, `composer.json`, `artisan`, `Makefile`, and Python tasks, plus per-project **Custom Tasks** stored in `.kuroforge/tasks.json`.
- **Soft Daylight Light Mode & VS Code-Style Editor Settings:** Switch between **Light (Soft Daylight)**, **Dark**, and **System** themes, and customize `fontFamily`, `fontSize`, `lineHeight`, `tabSize`, `fontLigatures`, `wordWrap`, `minimap`, `stickyScroll`, and Terminal typography in **Settings**.

### Session Persistence, Auto-Save & File Watcher
- **Session Persistence:** Open editor tabs and panel layout states are saved per project and restored when you return.
- **Auto-Save:** Toggle **Auto-Save** in the editor header to save changes automatically.
- **Recursive File Watcher:** Detects external changes (from AI Agent edits, Git checkout, or CLI generators) and silently reloads unmodified open tabs.

---

## 2. Monaco Editor, LSP & Code Intelligence

### Bundled & Multi-Stack LSP
- **PHP:** `intelephense` (bundled — zero extra setup)
- **TypeScript / JavaScript:** Built-in Monaco TS/JS language service
- **Python:** Resolves `.venv` `basedpyright` / `pyright`
- **Go:** `gopls`
- **Rust:** `rust-analyzer`

### Editor Features
- Autocomplete, hover documentation, live diagnostics, **LSP Code Actions**, and **Go to Definition (`F12` / `Ctrl+Click`)** across files.
- **Inline AI Edit (`Ctrl+K`):** Select code (or place cursor near an LSP diagnostic) and press `Ctrl+K` or click **AI Edit** in the editor header to generate and preview changes in a side-by-side **DiffEditor** before applying.
- **Extension Manager (OpenVSX / VSIX) & Detail Modal:** Open the **Extensions** sidebar tab to search/install from OpenVSX or load local `.vsix` packages, inspect full details in the **Extension Detail Modal**, and use themes, snippets, language definitions, and `.tmLanguage.json` syntax highlighting converted to Monaco Monarch tokenizers.
- **Emmet** support for HTML, PHP, Blade, CSS/SCSS, and JSX/TSX.
- **Syntax Highlighting:** Includes `.blade.php` and `.env` files, plus Laravel/Blade/Go snippets.
- **Symbol Outline (`Ctrl+Shift+O`):** Jump to classes, methods, and functions in the current file.
- **Search & Replace in Files (`Ctrl+Shift+F`):** Project-wide search with Match Case and Regex toggles.
- **Format on Save:** Runs **Laravel Pint**, **Prettier**, **gofmt**, or **Ruff** automatically on save.
- **Image & SVG Preview:** Open `.png`, `.jpg`, `.webp`, `.gif`, or `.svg` files directly in the editor tab.

---

## 3. VS Code-Style Git & Inline Review

### Inline Gutter Diff & Hunk Actions
- **Gutter Indicators:** Modified, added, and deleted lines are highlighted directly in the Monaco gutter.
- **DiffEditor Hunk Stage / Revert:** Open any modified file from `Changes` to review side-by-side or inline diffs and **Stage** or **Revert** individual hunks.

- **Interactive Per-Block Git Merge Conflict Resolver:** Inline Monaco `CodeLens` actions (**Accept Current**, **Accept Incoming**, **Accept Both**) above every conflict block with **Jump to Next** navigation.
- **Source Control (`Changes` Tab):**
- **Stage / Unstage / Discard** individual files or all changes.
- **AI Msg (`Sparkles`):** Generates a conventional commit message from your staged/unstaged diff.
- **Commit / Commit & Push:** Commits changes and logs the action (with changed files) to **History**.
- **Publish Branch & Sync Changes:** Push new local branches or sync ahead/behind commits; handles upstream-mismatch pushes (e.g., `bangga/main`) cleanly.
- **Remote Menu (`...`):** `Pull`, `Pull from...`, `Push`, `Push to...`, `Sync`, `Fetch`.

### Branch Switcher, Stash, Git Graph & Merge Flow
- **Searchable Branch Switcher:** Filter branches, see `HEAD (detached)` and `↓N ↑N` counters, click **Fetch**, or delete local branches (`-d` / `-D`). Clicking a remote branch creates/checks out a tracking branch (or prompts to create `<remote>-<branch>` if the local name already exists).
- **Stash & Conflict Recovery:** **Stash & Checkout** when dirty files block switching, **Stash Changes / Pop Stash**, and **Abort Merge** during conflicts.
- **Git Graph & Merge Flow:** Interactive `--all` SVG commit graph with clickable commit file diffs, plus guided **Merge Flow (`From -> To`)** with optional push.

---

## 4. Smart ConPTY Terminal (`xterm.js` + `node-pty`)

- **Multi-Tab & Split-Pane:** Run multiple terminals side by side or click **Maximize** to zoom full-page without resetting active processes.
- **File & Image Paste / Drag-and-Drop:** Copy files/images in File Explorer and paste (`Ctrl+V`) or drag them into the terminal to insert their paths automatically.
- **Clickable Links:** Click `:line:col` file paths in stack traces to open the exact line in Monaco Editor, or click `http(s)://` URLs.
- **Controls:** Search (`Ctrl+F`), **Clear (`Ctrl+L`)**, **Restart Shell**, `Ctrl+C` (copies when text is selected), and `Shift+Enter` multiline input.
