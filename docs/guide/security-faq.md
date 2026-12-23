# Security, Shortcuts & FAQ

---

## Security Architecture

- **AI-Isolated Server Boundary:** All SSH keys, server passwords, remote logs, SFTP operations, and deploy scripts are strictly manual — AI modules have zero access to server credentials or execution.
- **OS Keyring Encryption (`safeStorage`):** Database passwords, SSH credentials, and AI API keys are encrypted locally using Windows DPAPI (`safeStorage`) inside `%APPDATA%\kuroforge`.
- **Automatic Secret Redaction:** `.env` secrets, Bearer tokens, API keys, database connection passwords, and PEM private keys are masked before saving to History or emitting AI Agent events.
- **Path & Protocol Guards:** Strict workspace path-traversal validation (`ensureInsideProject`) and `http:`/`https:`-only external URL handling.

---

## Keyboard Shortcuts

| Shortcut | Context | Action |
| --- | --- | --- |
| `Ctrl + P` | Workspace | Quick Open file search |
| `Ctrl + Shift + O` | Monaco Editor | Symbol Outline |
| `Ctrl + Shift + F` | Workspace | Search & Replace in Files |
| `F12` / `Ctrl + Click` | Monaco Editor | Go to Definition (LSP) |
| `Ctrl + F` | Terminal | Search in terminal buffer |
| `Ctrl + L` | Terminal | Clear terminal |
| `Shift + Enter` | Terminal | Insert newline |

---

## FAQ & Troubleshooting

### How do I install or switch PHP, Node.js, Python, Go, MySQL, PostgreSQL, or Redis?
Open the **Services** sidebar page and click **Install** on any runtime or service. Switching the active version updates `~/KuroForge/runtime/<tool>/current` and takes effect immediately in already-open terminals.

### Why didn't `agy` (Antigravity CLI) get detected?
Run `agy models` in Windows CMD/PowerShell to verify `agy` is installed and signed in. Alternatively, switch your AI provider in **Settings → AI Providers** to Claude Code, Gemini CLI, Codex CLI, OpenCode, Gemini API, OpenAI, or Ollama.

### My `.test` domain is not opening in the browser.
Ensure **Caddy** is running on port `80` in the **Services** page and check the **Service Logs** viewer in **Services** for port conflicts (e.g., IIS, Apache, or Nginx already bound to port `80`).

### Windows SmartScreen blocked the installer/portable `.exe`.
Click **More info** -> **Run anyway**. This appears because KuroForge is currently distributed without a paid EV Code Signing certificate.
