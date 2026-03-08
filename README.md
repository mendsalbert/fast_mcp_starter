# Starter Frontend (Same UI as Finished App)

This folder is a **standalone copy of the finished app’s frontend**. It looks and behaves the same; the only difference is that API routes here **proxy to the root project’s backend** so you can run the UI separately while building backend in the tutorial.

## What’s included (matches finished app)

| Item | Location |
|------|----------|
| **Page** | `app/page.tsx` |
| **Layout** (fonts, AuthProvider, metadata) | `app/layout.tsx` |
| **Global styles** | `app/globals.css` |
| **DescopeTestPanel** | `app/components/DescopeTestPanel.tsx` |
| **ToolCard** | `app/components/ToolCard.tsx` |
| **AuditLog** | `app/components/AuditLog.tsx` |
| **JsonRpcViewer** | `app/components/JsonRpcViewer.tsx` |
| **Public assets** | `public/*.svg` |
| **Config** | `next.config.ts`, `tsconfig.json`, `postcss.config.mjs`, `eslint.config.mjs` |
| **API proxies** (only difference) | `app/api/auth/route.ts`, `app/api/mcp/route.ts`, `app/api/auth/validate-session/route.ts` → forward to root backend |

## 1) Run backend (root project)

From the repo root:

```bash
npm run dev
```

Backend runs at `http://localhost:3000` (`/api/auth`, `/api/mcp`, etc.).

## 2) Run starter frontend (this folder)

```bash
cd starter
cp .env.example .env.local
# Edit .env.local (see below)
npm install
npm run dev
```

Starter runs at **http://localhost:3001**.

## 3) Required env in `starter/.env.local`

| Variable | Purpose |
|----------|---------|
| `NEXT_PUBLIC_DESCOPE_PROJECT_ID` | Same as root. Required for Descope sign-in and AuthProvider. |
| `MCP_SERVICE_KEY` | Same value as root `.env.local`. Used when proxying to backend. |
| `BACKEND_BASE_URL` | Backend URL (default `http://localhost:3000`). |
| `STARTER_SUBJECT`, `STARTER_EMAIL` | Optional; demo identity for service-mode proxy. |

Without `NEXT_PUBLIC_DESCOPE_PROJECT_ID`, the AuthProvider hook will error; set it and restart.

## Notes

- The starter proxies `/api/auth` and `/api/mcp` to the root backend and sends `x-mcp-service-key` so the backend accepts requests when running on another port.
- Use this starter for your tutorial: same UI as the finished project, only the backend is built in the root app.
