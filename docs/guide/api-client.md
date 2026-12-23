# API Client

The **API Client** is a project-aware, built-in Postman alternative enhanced with live server sync, browser-based session login, and AI helpers.

---

## 1. Live Server Sync & Route Discovery

- **Auto-Detect Active Project URL:** Syncs with running dev servers, `.env APP_URL`, or Caddy `.test` domains.
- **1-Click Start Server & Send:** If the project server isn't running yet, start it directly from the API Client before sending.
- **Multi-Framework Route & OpenAPI Sync:**
  - Live **OpenAPI / Swagger** sync (`/openapi.json`, `/api-json`, `/swagger/doc.json`).
  - Static & CLI route discovery for **Laravel** (`php artisan route:list --json` + `routes/*.php`), **Next.js App Router**, **Express / Hono / Fastify**, **FastAPI / Flask**, and **Go Gin / Echo / Fiber** (up to 1,000 routes).

---

## 2. Authentication & Browser Login

- **Bearer Token** with automatic `{{token}}` variable extraction.
- **Basic Auth** & **API Key** (Header or Query).
- **Browser Login (Sanctum / Cookie / SSO):** Opens an interactive login window, captures session cookies & storage tokens automatically, and injects `Origin`, `Referer`, and `X-XSRF-TOKEN` headers on subsequent requests.

---

## 3. Requests, Environments & Testing

- **Payloads:** JSON, raw text, query params, headers, and `multipart/form-data` with native file picker.
- **Multi-Environment Manager:** Switch between `Local`, `Staging`, and `Production` variables, plus an `Ignore SSL` toggle for self-signed dev certs.
- **Collections, Assertions & Runner:** Group requests into folders, define assertions (`Status`, `JSON Path`, `Max ms`), extract JSON variables, compare responses with **Response Diff**, and run full collections with the **Collection Runner**.
- **Import / Export:** Supports **cURL**, **Postman v2.x**, and **OpenAPI / Swagger**.
- **Binary / Image Preview:** View image responses inline or download binary payloads.

---

## 4. AI-Assisted API Tools

- **AI Fill Body:** Generates realistic JSON payloads by reading controller/validation rules.
- **AI Diagnose:** Explains 4xx/5xx error responses and suggests fixes.
- **AI Generate Test & Docs:** Creates automated test assertions or endpoint documentation.
- **Edge-Case Security Probe:** Checks common input/auth edge cases on local endpoints.
