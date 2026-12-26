# Security, Shortcuts & FAQ

---

## Security Architecture

KuroForge is designed around a strict **Local-to-Prod Safe Boundary**:

- **AI-Isolated Server Boundary:** All SSH keys, server passwords, remote logs, SFTP operations, and deploy scripts are 100% manual — **AI modules have zero access to server credentials or execution**.
- **Windows DPAPI Encryption (`safeStorage`):** Database passwords, SSH passwords/keys, and AI API keys are encrypted locally using Electron `safeStorage` inside `%APPDATA%\kuroforge`. If OS encryption is unavailable, KuroForge warns you explicitly.
- **Automatic Secret Redaction:** `.env` secrets, Bearer tokens, API keys, database connection passwords, and PEM private keys are masked before saving to **History** or emitting AI Agent events.
- **Path & Protocol Guards:** Strict workspace path-traversal validation (`ensureInsideProject` / `resolveInsideProject`) prevents sibling-prefix escapes, and external links are restricted to `http:` and `https:` protocols.

---

## Keyboard Shortcuts

| Shortcut | Context | Action |
| --- | --- | --- |
| `Ctrl + P` | Workspace | Quick Open file search |
| `Ctrl + K` | Monaco Editor | Inline AI Edit / Fix Diagnostic (with Diff preview) |
| `Ctrl + Shift + O` | Monaco Editor | Symbol Outline |
| `Ctrl + Shift + F` | Workspace | Search & Replace in Files |
| `F12` / `Ctrl + Click` | Monaco Editor | Go to Definition (LSP, across files) |
| `Ctrl + F` | Terminal | Search in terminal buffer |
| `Ctrl + L` | Terminal | Clear terminal |
| `Ctrl + C` (with selection) | Local & SSH Terminal | Copy selected text |
| `Ctrl + Shift + C` / `Ctrl + Insert` | SSH Terminal | Force copy selection |
| `Ctrl + V` / `Ctrl + Shift + V` | Local & SSH Terminal | Paste from clipboard (or paste Explorer file path in local terminal) |
| `Right Click` | SSH Terminal | Copy if text selected, otherwise Paste |
| `Shift + Enter` | Workspace Terminal | Insert newline |

---

## FAQ & Troubleshooting

### How do I install or switch PHP, Node.js, Python, Go, MySQL, PostgreSQL, or Redis?
Open **Services** in the sidebar and click **Install** on any runtime or service. Once installed, use the **Active Version** dropdown (or **`+ Versi`** to add another version). Switching versions updates `~/KuroForge/runtime/<tool>/current` and takes effect immediately in already-open terminals.

### Why is `agy` (Antigravity CLI) not detected in AI Agent?
Run `agy models` in Windows CMD or PowerShell to verify `agy` is installed and signed in. Otherwise, switch your AI Provider under **Settings → AI Providers** to Claude Code (`claude`), Gemini CLI (`gemini`), Codex CLI (`codex`), OpenCode (`opencode`), Gemini API, OpenAI, or Ollama.

### My `.test` domain is not loading in the browser.
1. Open **Services** and verify **Caddy** is running on port `80`.
2. Open **Service Logs** for Caddy to check if another program (such as IIS, Apache, Nginx, or Skype/System PID 4) is already using port `80`.

### Local MySQL or PostgreSQL failed to start.
Open **Services → Service Logs** for that database to see the exact startup error (commonly another MySQL/PostgreSQL instance already listening on port `3306` or `5432`).

### Windows SmartScreen showed "Windows protected your PC".
Click **More info** -> **Run anyway**. KuroForge is currently distributed without a paid EV Code Signing certificate.
