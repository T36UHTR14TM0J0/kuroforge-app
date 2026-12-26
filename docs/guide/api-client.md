# API Client (Mini-Postman + AI)

The **API Client** is a built-in, project-aware HTTP client designed to replace external Postman workflows with live local server integration, route scanning, Sanctum/SSO Browser Login, and AI testing helpers.

---

## 1. Live Server Sync & Auto-Scan Routes

### Live Server Sync
- Automatically detects the active project's URL and port from `Workspace` (`php artisan serve`, App Server, `.env APP_URL`, or Caddy `.test` domain).
- Displays live running status and provides a **1-click `Run` / `Start Server & Send`** action if the server is offline.

### Multi-Framework Route & OpenAPI Discovery
Scan up to **1,000 routes** with instant method filtering and search:
- **Live OpenAPI / Swagger Sync:** Fetches `/openapi.json`, `/api-json`, or `/swagger/doc.json` (plus local spec files).
- **Static & CLI Scanners:**
  - **Laravel:** `php artisan route:list --json` and static `routes/api.php` / `routes/web.php`
  - **JavaScript / TypeScript:** Next.js App Router, Express, Hono, Fastify
  - **Python:** FastAPI, Flask
  - **Go:** Gin, Echo, Fiber

---

## 2. Authentication & Browser Login

| Auth Type | Details |
| --- | --- |
| **Bearer Token** | Supports `{{token}}` environment variables & automatic token capture |
| **Basic Auth** | Standard username/password header encoding |
| **API Key** | Inject into Request Header or Query Parameter |
| **Browser Login (Sanctum / Cookie / SSO)** | Opens an interactive login window, captures session cookies & storage tokens automatically, and sends `Origin`, `Referer`, and `X-XSRF-TOKEN` on subsequent requests |

---

## 3. Payloads, Environments & Collection Runner

- **Request Body:** JSON (Monaco Editor), Raw, Query Params, Headers, and `multipart/form-data` with native file picker.
- **Multi-Environment Manager:** Switch between `Local`, `Staging`, and `Production` variables, plus an **`Ignore SSL`** toggle for self-signed local certificates.
- **Collections & Assertions:** Organize requests into folders, add Assertions (`Status`, `JSON Path`, `Max ms`), extract JSON response variables, compare responses with **Response Diff**, and run folders/collections via **Collection Runner**.
- **WebSocket (`WS`) & Server-Sent Events (`SSE`) Streaming:** Switch the request bar mode from **HTTP** to **SSE** or **WS**, click **Connect**, monitor live incoming/outgoing frames in the **Stream** tab, and send WebSocket messages interactively.
- **Git-Friendly Project Collections (`.kuroforge/api-collections.json`):** When a project is selected, use **Save Repo** to export requests and environments into `.kuroforge/api-collections.json` with all auth tokens, passwords, and sensitive environment variables automatically stripped for safe Git commits, and **Load Repo** to import team collections.
- **Binary / Image Preview:** View image responses inline or download binary files.
- **Import / Export:** Import or export **cURL**, **Postman v2.x**, and **OpenAPI / Swagger**.

---

## 4. AI-Assisted API Helpers

- **AI Fill Body:** Reads controller validation rules to generate realistic JSON request payloads.
- **AI Diagnose:** Analyzes 4xx/5xx responses and suggests backend/request fixes.
- **AI Generate Test & AI Docs:** Generates assertions or endpoint documentation automatically.
- **Edge-Case Security Probe:** Tests common input and authorization edge cases against local endpoints.
