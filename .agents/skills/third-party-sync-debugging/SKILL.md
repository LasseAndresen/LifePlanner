---
name: third-party-sync-debugging
description: >-
  Debug, modify, or extend Schedulist's external integrations (Google Calendar, Google Tasks, and Microsoft To-Do), including bidirectional sync, item ordering, OAuth token refresh, and rate limiting. Use when investigating sync bugs or adding integration capabilities.
---

# Third-Party Sync Debugging & Maintenance

Schedulist-specific runbook for Google Calendar, Google Tasks, and Microsoft To-Do sync (complements the global `external-api-integration` checklist).

## Reference Map
Before editing integration code, read [references/sync-architecture.md](./references/sync-architecture.md) for the full map of endpoints, services, OAuth fields, and test files.

## Schedulist-Specific Checks

1. **Inspect Logs**
   - Check Serilog console output (Dev) or recent log files under `server/logs/lifeplanner-*.log`.

2. **Check OAuth & Environment Wiring**
   - Client scopes & token flow: `client/src/app/core/auth/auth.config.ts`, `auth.service.ts`, and `user.service.ts`.
   - Redirect URI alignment: local `http://localhost:4200` / `5197` vs. Docker reverse-proxy routes in `client/nginx.conf` and `docker-compose.prod.yml`.

3. **Schedulist Sync Invariants**
   - **Google Tasks**: align with official API position ordering and resync positions after CDK in-place array moves.
   - **Microsoft To-Do**: assign stable local positions on sync and preserve user drag-reorder across subsequent syncs; keep `IMicrosoftTodoService` registered via `AddHttpClient<...>().AddStandardResilienceHandler()` in `server/Program.cs`.
   - **Google Calendar**: only confirmed `ScheduledInstance` records (`IsConfirmed == true` with a non-empty `GoogleEventId`) sync back from Google Calendar; keep all-day vs. timed events timezone-safe.
   - **Rate limiting**: keep `.RequireRateLimiting("SyncLimiter")` on connect/disconnect/import/sync routes in `server/Endpoints/IntegrationEndpoints.cs`.

4. **Verify**
   - Update `server.tests/test_IntegrationService.cs` (mocking `IGoogleTasksService` and `IMicrosoftTodoService` with Moq) and run `dotnet test server.tests/server.tests.csproj -c Release` plus `cd client; npm run test -- --watch=false`.
