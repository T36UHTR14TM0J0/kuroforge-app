# Workspace, Editor & Terminal

**Workspace** is a multi-project coding environment where terminals, dev servers, and AI tasks stay alive across project tabs.

---

## 1. Grouped Workspace Toolbar & Session Persistence

- **Multi-Project Tabs:** Switch between open projects without killing background processes.
- **Session Persistence & Auto-Save:** Open tabs, layout state, and toggleable **Auto-Save** are saved per project.
- **File Watcher:** Recursively watches project files and silently reloads clean tabs when files change externally (e.g., from AI Agent or Git checkout).
- **Grouped Toolbar:**
  - **`Run ▾` Split-Button:** `Run`, `Build`, `Open .test`, and `Run & Port Config`.
  - **Segmented Layout Pill:** Toggle `Files`, `Terminal`, `Agent`, and `Quick Open` (`Ctrl+P`).

---

## 2. Monaco Editor, LSP & Formatting

- **Language Server Protocol (LSP):**
  - **PHP:** Intelephense (bundled)
  - **TypeScript / JavaScript:** Built-in Monaco TS/JS intelligence
  - **Python:** `.venv` `basedpyright` / `pyright`
  - **Go:** `gopls`
  - **Rust:** `rust-analyzer`
- **Features:** Autocomplete, hover info, diagnostics, Go to Definition (`F12` / `Ctrl+Click`), Emmet, **Symbol Outline (`Ctrl+Shift+O`)**, **Search & Replace in Files (`Ctrl+Shift+F`)**, and **Image / SVG Preview**.
- **Format on Save:** Automatic formatting via **Laravel Pint**, **Prettier**, **gofmt**, or **Ruff**.

---

## 3. VS Code-Style Git & Inline Review

- **Inline Gutter Diff & Hunk Actions:** View inline diff indicators directly in the editor and **Stage / Revert Hunks** inside DiffEditor.
- **Source Control (`Changes` Tab):** Stage, Unstage, Discard, **AI Msg** generator, **Commit**, **Commit & Push**, **Publish Branch**, and **Sync Changes**.
- **Branch Switcher & Multi-Remote:** Searchable branch dropdown with **Fetch**, `HEAD (detached)` indicator, ahead/behind counts, **Stash & Checkout**, **Abort Merge**, and local branch deletion.
- **Git Graph & Merge Flow:** Visual `--all` commit graph with clickable commit file diffs and guided **Merge Flow (`From -> To`)**.

---

## 4. Smart ConPTY Terminal (`xterm.js` + `node-pty`)

- **Multi-Tab & Split-Pane:** Open multiple shells side by side or zoom to full-page without losing active sessions.
- **File Paste & Drag-and-Drop:** Paste or drag files/images from Explorer to insert their paths directly into the terminal.
- **Clickable Links:** Click `:line:col` file paths to jump into the editor, or click URLs to open them safely.
- **Controls:** Search (`Ctrl+F`), **Clear (`Ctrl+L`)**, **Restart Shell**, and `Shift+Enter` multiline support.
