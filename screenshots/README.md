# KuroForge Media & Screenshot Shot List

Use this checklist when recording updated screenshots, `.mp4` demos (for Landing Page & Docs), and `.gif` previews (for `README.md`).

---

## 1. Recording Setup (Windows 10/11)

- **Window Size:** `1280×800` or `1440×900` (100% zoom, dark theme).
- **Clean Dummy Data:** Use sample projects (e.g. `demo-laravel`, `demo-api`) with no real `.env` secrets, API tokens, or production server IPs.
- **Notifications:** Turn on Windows *Focus Assist / Do Not Disturb*.
- **Tools:** **ShareX** or **Snipping Tool** (`Win + Shift + S`) for PNG/WebP screenshots; **OBS Studio** (30 FPS MP4/MKV) or **ScreenToGif** for demos.

---

## 2. Recommended Asset List

| Target File | Format | Duration | Where Used | What to Capture |
| --- | --- | --- | --- | --- |
| `docs/assets/promo.gif` (or `promo.mp4`) | GIF / MP4 | 15–30s | Landing Page & README Hero | Quick tour: Projects -> Studio -> Workspace -> Services -> Database |
| `docs/assets/demo.gif` (or `demo.mp4`) | GIF / MP4 | 35–55s | Landing Page & README Walkthrough | End-to-end: New Project Studio -> Blueprint `PLAN.md` -> AI Agent -> Run `.test` |
| `docs/assets/demo-services.mp4` | MP4 | 25–35s | Docs (`services-runtimes.md`) | Start All Services -> switch PHP/Node version -> verify in open terminal |
| `docs/assets/demo-api-client.mp4` | MP4 | 30–40s | Docs (`api-client.md`) | Auto-scan routes -> Browser Login / Bearer -> Send & Assertions |
| `docs/assets/demo-database.mp4` | MP4 | 30–40s | Docs (`database-manager.md`) | Object Tree -> Data Grid inline edit & Save -> Monaco SQL + AI SQL |
| `screenshots/01-projects-studio.png` | PNG | Static | Docs & README | Projects Dashboard & New Project Studio |
| `screenshots/02-workspace-ai.png` | PNG | Static | Docs & README | Workspace (Monaco + Diff/Git Graph + Terminal + AI Agent) |
| `screenshots/03-services.png` | PNG | Static | Docs & README | Services Control Plane & PHP Extensions / `php.ini` |
| `screenshots/04-database.png` | PNG | Static | Docs & README | Navicat-style Database Manager |
| `screenshots/05-api-client.png` | PNG | Static | Docs & README | API Client |
| `screenshots/06-remote-servers.png` | PNG | Static | Docs & README | Remote Servers (SSH/SFTP + Auto Deploy popup) |

---

## 3. Optimizing Long Demos (30–60s) with `ffmpeg`

### A. Convert Raw Recording to Sharp, Lightweight `.mp4` (Landing Page & Docs)
```powershell
ffmpeg -i raw.mp4 -vf "scale=1280:-2" -c:v libx264 -crf 23 -preset slow -movflags +faststart -an demo.mp4
```

### B. Convert Raw Recording to Compact `.gif` (README, 10 FPS)
```powershell
ffmpeg -i raw.mp4 -vf "fps=10,scale=1100:-1:flags=lanczos,split[s0][s1];[s0]palettegen=max_colors=128[p];[s1][p]paletteuse=dither=bayer" demo.gif
```
