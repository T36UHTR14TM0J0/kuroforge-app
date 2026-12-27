# AI Coding Agent

KuroForge embeds a project-aware **AI Coding Agent** inside **Workspace** (`AgentPanel`) with support for local CLI agents, API providers, `PLAN.md` milestone execution, file/template attachments, and automatic secret redaction.

---

## 1. Supported Providers

Configure your default provider and inspect CLI availability under **Settings → AI Providers**:

### Local CLI Providers (No API Key Needed)
- **Antigravity (`agy`)**
- **Claude Code (`claude`)**
- **Gemini CLI (`gemini`)**
- **OpenAI Codex CLI (`codex`)**
- **OpenCode (`opencode`)**

### API Providers, Presets & Profiles
- **Built-in & 1-Click Presets:** **Gemini**, **OpenAI**, **Ollama** (local models), **OpenRouter**, **Groq**, **DeepSeek**, **LM Studio**, and custom OpenAI-compatible endpoints — with **Test Connection** and **Fetch Models**.
- **Encrypted AI Profiles & Task Routing:** Save multiple API profiles (encrypted via `safeStorage`), switch quickly from the topbar **AI Switcher**, configure task-based routing (**Agent** vs **Quick Tasks**) with **Auto-Fallback**, and auto-inject project rules from `AGENTS.md`, `CLAUDE.md`, or `.kuroforge/ai-rules.md`.

---

## 2. Blueprint Roadmap (`PLAN.md`)

When your project has a `PLAN.md` file (for example, generated in **New Project Studio**):
1. `AgentPanel` automatically parses `PLAN.md` into a collapsible **Blueprint Roadmap** strip at the top of the panel.
2. The strip displays milestone progress (`done / total`).
3. Click **Next Milestone** or **Run** to execute the next unfinished milestone directly, with automatic kickstart handoff from New Project Studio.

---

## 3. File, Template & Selection Attachments

Give the AI Agent exact context using any of these methods:
- **File Picker:** Click **File** in the composer to attach multiple reference files or templates.
- **Drag & Drop / Clipboard Paste:** Drag files from Windows Explorer or paste copied files/images (`Ctrl+V`) directly into the prompt area.
- **Active Editor / Selection:** Click **Editor Aktif** to attach the currently open file or highlighted code selection.
- **`@file` & Smart Context Mentions:** Type `@` inside the prompt box to fuzzy-search project files or attach live smart contexts:
  - `@routes` — Discovered API endpoints in the project
  - `@errors` — Active LSP diagnostics & errors
  - `@git` — Current `git status` and `git diff --stat`
  - `@db` — Saved Database Manager connections
- **Inline AI Edit (`Ctrl+K`):** Trigger quick AI code edits and diagnostic fixes directly inside Monaco Editor with a side-by-side **DiffEditor** preview.
- **Send to AI Agent:** Use the **To Agent / Send to AI Agent** action in **File Explorer** or the **Monaco Editor** header.
- **Prompt Presets:** Pick from built-in presets or create your own reusable **Custom Prompt Presets**.

---

## 4. Streaming, Tool Guards & Secret Redaction

- **Live Tool Progress:** Watch step-by-step tool execution, formatted Markdown responses (headings, lists, blockquotes, fenced code blocks with Copy), plus **Resend** and **Retry** actions.
- **Command Approval Guards:** Sensitive shell commands can require explicit confirmation before running.
- **Automatic Secret Redaction:** `.env` secrets, Bearer tokens, API keys, DB connection passwords, and PEM private keys are masked before saving to **History** or emitting AI Agent events.
- **Audit Trail:** Every completed task (timestamp, project, model, status, summary, and modified files) is recorded in **History**.
