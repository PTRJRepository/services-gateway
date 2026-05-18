# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Root gateway commands:

```bash
npm install
npm run dev
npm start
npm run prod
npm run build:dashboard
```

Dashboard commands from `Dashboard_Utama/`:

```bash
npm install
npm run dev
npm run build
npm run start
npm run lint
```

There is no test script configured in the root `package.json` or `Dashboard_Utama/package.json`. Do not claim tests passed unless a test command has been added or run manually.

Runtime notes:

- The root app is run with Bun by package scripts: `bun --watch server.js` in development and `bun server.js` in production.
- The unified gateway listens on `PORT` or defaults to `3001`.
- `NODE_ENV` selects `.env.${NODE_ENV}` and `routes-config.${NODE_ENV}.json`, with fallback to `.env` and `routes-config.json`.

## Architecture

This repository is a unified proxy gateway plus dashboard for PT Rebinmas Jaya services.

- `server.js` is the main Express gateway. It loads environment-specific route config, starts the HTTP server, embeds the Next.js dashboard, serves the static route-management UI, proxies configured backend services, and handles WebSocket upgrades for Vite/HMR-style services.
- `routes-config.json` and `routes-config.production.json` define enabled proxy routes. Route fields such as `path`, `target`, `rewriteContent`, `rewritePath`, and `changeOrigin` control whether requests are proxied directly or rewritten.
- `Dashboard_Utama/` is the Next.js dashboard app. The gateway imports Next from `Dashboard_Utama/node_modules/next` directly to avoid manifest/version mismatch with the root package.
- `Dashboard_Utama/app/` contains App Router pages and route handlers. Dashboard routes such as `/`, `/login`, `/dashboard`, `/admin`, `/api/auth`, and `/api/services` are handled by Next.js after the proxy middleware has had a chance to match service routes.
- `Dashboard_Utama/middleware.ts` protects dashboard/admin routes using `auth-token` or `payroll_auth_token` cookies and excludes proxy/static paths such as `/upah`, `/config-path`, assets, and Next internals.
- `Dashboard_Utama/utils/` contains authentication, JWT, SQL Server, user, and service repository code. The repository code currently talks to SQL Server tables such as `user_ptrj`, `service_ptrj`, `role_service_permission`, and `AccessControl` through `mssql`.
- `Dashboard_Utama/prisma/schema.prisma` defines SQLite Prisma models, but much of the current repository logic uses SQL Server via `Dashboard_Utama/utils/db.ts`; verify the active data path before changing database logic.
- `public/` serves the static route-management UI at `/config-path` through `/_static` assets.
- `Services/upah/dist` and `Services/query/dist` are built service artifacts. The gateway has special static asset handling for `Services/upah/dist` and dashboard assets.

## Request routing flow

1. Express middleware serves `/config-path` and `/_static` first.
2. Gateway-specific static paths for Upah assets are registered before dynamic proxies.
3. Management API routes under `/api/routes` read and write the active JSON route config.
4. Legacy attendance API routes proxy directly to the attendance service host/port from environment variables.
5. Dynamic proxy middleware sorts configured routes by longest path first, then matches either request path or referer for asset requests.
6. Routes with WebSocket requests or `rewriteContent: false` use passthrough proxy middleware; other routes use response interception to rewrite HTML, JS, CSS, redirects, and absolute target URLs.
7. If no proxy route matches, selected dashboard paths go to the Next.js handler; other paths return a JSON 404 with available enabled routes.

## Configuration details

- Development route config is `routes-config.development.json` if present, otherwise `routes-config.json`.
- Production route config is `routes-config.production.json` if present, otherwise `routes-config.json`.
- The route config files are watched with `fs.watchFile`; changes reload route definitions and clear proxy caches without restarting.
- `BACKEND_HOST`, `BACKEND_HOST_FALLBACK`, `ABSEN_PORT`, MSSQL variables, and `PORT` are environment-driven. Check `.env.example`, `.env.production`, and dashboard `.env` before changing defaults.

## Important implementation constraints

- Keep proxy middleware before the Next.js fallback handler in `server.js`; otherwise service routes can be intercepted by Next.js.
- Preserve longest-path-first route matching when adding new proxy behavior, because routes like `/backend/upah` must match before `/upah`.
- Be careful with `selfHandleResponse: true`: compressed responses are skipped, and `Accept-Encoding` is removed so HTML/JS/CSS can be rewritten safely.
- The gateway strips the dashboard `auth-token` cookie when proxying to the Upah backend to avoid backend auth-token conflicts; do not remove that behavior without verifying backend auth expectations.
- The static `/config-path` UI and the Next.js dashboard both expose route/service management concepts; verify which UI or API path a change affects before editing.
