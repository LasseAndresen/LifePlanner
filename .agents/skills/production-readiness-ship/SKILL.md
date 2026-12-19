---
name: production-readiness-ship
description: >-
  Work through and verify remaining items in docs/production-checklist.md (secrets hardening, JWT/refresh tokens, 429 retry handling, EF migration bundles, Playwright E2E smoke tests, asset optimization) and keep the checklist accurately updated. Use when working on production hardening, deployment readiness, or closing checklist items.
---

# Production Readiness Delivery

Use `docs/production-checklist.md` as the single source of truth when shipping production hardening tasks for Schedulist.

## Steps

1. **Review Open Items**
   - Read `docs/production-checklist.md` and identify the target unchecked (`- [ ]`) section(s):
     - Database migration bundles & managed PostgreSQL setup
     - Secrets relocation (Google OAuth credentials, JWT signing keys)
     - Auth cookie/JWT expiry & refresh token hardening
     - Caching layer & static asset compression (WebP/AVIF, branded favicons)
     - APM / crash reporting (Sentry / Application Insights)
     - Third-party `429 Too Many Requests` graceful handling & retry queueing
     - Playwright E2E smoke tests (`client/e2e/`, `client/playwright.config.ts`)
     - Hosting, custom domain, and SSL/TLS configuration

2. **Implement Without Regressing Dev or Prod**
   - Keep `Development` (SQLite, `http://localhost:4200` / `5197`) working seamlessly alongside `Production` (PostgreSQL, Docker Compose, Nginx).
   - Never commit real secrets, connection strings, or OAuth client secrets into `appsettings.json`, `environment.ts`, or `docker-compose.prod.yml`. Use environment variables / user secrets (`UserSecretsId` in `server/LifePlanner.Api.csproj`).
   - Ensure Nginx (`client/nginx.conf`) and backend security headers (`server/Program.cs`) remain aligned with OAuth redirects and CSP rules.

3. **Verify**
   - Run the `verify-ci` skill (Prettier, Vitest, Angular prod build, `.NET` Release build & tests).
   - If the task touches EF Core migrations or Docker configs, verify via the `dual-db-migration` skill and Docker build checks.

4. **Update the Checklist**
   - Mark **only** genuinely implemented and verified items as `[x]` in `docs/production-checklist.md`. Leave infrastructure/manual hosting items unchecked until confirmed done.
