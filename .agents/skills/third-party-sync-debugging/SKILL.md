---
name: third-party-sync-debugging
description: >-
  Debug, modify, or extend Schedulist's external integrations (Google Calendar, Google Tasks, and Microsoft To-Do), including bidirectional sync, item ordering, OAuth token refresh, and rate limiting. Use when investigating sync bugs or adding integration capabilities.
---

# Third-Party Sync Debugging & Maintenance

Use this skill when working on Google Calendar, Google Tasks, or Microsoft To-Do integrations.

## Reference Map
Before editing integration code, read [references/sync-architecture.md](./references/sync-architecture.md) for the full map of endpoints, services, OAuth fields, and invariants.

## Diagnostic Workflow

1. **Check Logs First**
   - Inspect Serilog console output (in Dev) or recent log files under `server/logs/lifeplanner-*.log` for provider HTTP errors, token expiry, or sync exceptions.

2. **Check OAuth & Callback Alignment**
   - Verify client OAuth scopes in `client/src/app/core/auth/auth.config.ts` and token passing in `auth.service.ts` / `user.service.ts`.
   - Confirm redirect URIs match the environment (local `http://localhost:4200` / `5197` vs Docker reverse-proxy URLs in `client/nginx.conf` and `docker-compose.prod.yml`).
   - Never hardcode or commit OAuth client secrets into `server/appsettings.json` or frontend code.

3. **Preserve Sync Invariants**
   - **Ordering stability**:
     - Google Tasks: align with the official API position ordering and resync positions after CDK in-place array moves.
     - Microsoft To-Do: assign stable local positions on sync and preserve user drag-reorder across subsequent syncs.
   - **Google Calendar bidirectional sync**:
     - Draft vs confirmed states (`ScheduledInstance.IsConfirmed`, `GoogleEventId`): only confirmed instances with a `GoogleEventId` sync back from Google Calendar.
     - Keep all-day vs timed event date handling timezone-safe (avoid UTC midnight shift bugs).
   - **Resilience & Rate Limiting**:
     - External `HttpClient` registrations must use `IHttpClientFactory` with `.AddStandardResilienceHandler()` (Polly), as configured for `IMicrosoftTodoService` in `server/Program.cs`.
     - Sync endpoints carry `.RequireRateLimiting("SyncLimiter")`.
     - Handle expired OAuth access tokens via automatic refresh rather than surfacing raw `401` errors to the UI.

4. **Verify Changes**
   - Add or update tests in `server.tests/test_IntegrationService.cs` (mocking `IGoogleTasksService` and `IMicrosoftTodoService` with Moq) and relevant frontend specs.
   - Run `dotnet test server.tests/server.tests.csproj -c Release` and `cd client; npm run test -- --watch=false`.
