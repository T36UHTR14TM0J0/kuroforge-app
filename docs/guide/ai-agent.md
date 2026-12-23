# AI Coding Agent

KuroForge integrates a project-aware **AI Coding Agent** directly inside **Workspace**, supporting both local CLI agents (no API key needed) and API providers.

---

## 1. Supported Providers

### CLI Providers (No API Key Required)
- **Antigravity (`agy`)**
- **Claude Code (`claude`)**
- **Gemini CLI (`gemini`)**
- **OpenAI Codex CLI (`codex`)**
- **OpenCode (`opencode`)**

### API Providers
- **Gemini**
- **OpenAI**
- **Ollama** (local models)
- **Custom OpenAI-compatible endpoints**

Configure and check CLI availability under **Settings → AI Providers**.

---

## 2. Blueprint Roadmap (`PLAN.md`)

When a project contains a `PLAN.md` file (for example, generated from **New Project Studio**), `AgentPanel` automatically parses milestones into a collapsible **Blueprint Roadmap** strip:
- Tracks milestone progress (`done / total`).
- Offers **1-click Next Milestone** or **Run** execution directly from the strip.

---

## 3. File, Template & Selection Attachments

Pass rich context to the AI Agent without manual copy-pasting:
- **File Picker / Drag & Drop / Clipboard Paste:** Attach multiple template files, reference code, or images directly in the composer.
- **Active Editor / Selection:** Attach the currently open file or highlighted selection with one click.
- **`@file` Autocomplete:** Type `@` in the prompt box to search and mention files in the active project.
- **Send to AI Agent:** Right-click or use the header action in **File Explorer** and **Monaco Editor** to send files straight to the Agent.
- **Prompt Presets:** Save and reuse custom prompt presets alongside built-in templates.

---

## 4. Safety, Streaming & Git Integration

- **Live Tool Progress & Command Approval:** Watch step-by-step tool calls with command approval guards.
- **Markdown Rendering:** Formatted headings, lists, blockquotes, syntax-highlighted code blocks with Copy, plus **Resend** and **Retry** actions.
- **Secret Redaction:** Automatically masks `.env` secrets, Bearer tokens, API keys, DB passwords, and PEM keys before saving History or emitting AI Agent events.
