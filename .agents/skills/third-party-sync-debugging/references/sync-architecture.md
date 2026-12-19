# Schedulist External Sync Architecture Reference

## Backend Files
- **Orchestrator**: `server/Services/IntegrationService.cs` (`IIntegrationService`)
  - Coordinates connection status, connect/disconnect, default workspace resolution, and importing/syncing external task lists into `Card` / `ListItem` records.
- **Provider Services**:
  - `server/Services/GoogleTasksService.cs` (`IGoogleTasksService`) — Google Tasks read/write & position ordering.
  - `server/Services/MicrosoftTodoService.cs` (`IMicrosoftTodoService`) — Microsoft Graph To-Do read/write, token refresh, registered via `AddHttpClient<IMicrosoftTodoService, MicrosoftTodoService>().AddStandardResilienceHandler()`.
  - `server/Services/GoogleCalendarService.cs` (`IGoogleCalendarService`) — Google Calendar read/write events.
- **Endpoints**:
  - `server/Endpoints/IntegrationEndpoints.cs` (`/api/integrations/*`, guarded by `SyncLimiter` on connect/disconnect/import/sync routes).
  - `server/Endpoints/CalendarEndpoints.cs` (`/api/calendar/events/{userId}` and event write/confirm/revert routes; syncs confirmed `ScheduledInstance` records with `GoogleEventId` back from Google Calendar).
- **Logging**:
  - Serilog configured in `server/Program.cs` (console in Dev, compact JSON in Prod).
  - Historical file logs in `server/logs/lifeplanner-*.log` and `server/Services/FileLogger.cs`.

## Frontend Files
- `client/src/app/core/services/integration.service.ts` — API calls for integration status, connect/disconnect, list import, and manual sync.
- `client/src/app/core/services/calendar.service.ts` — Local date formatting (`YYYY-MM-DDT00:00:00`), `parseToLocalDate`, calendar grid buckets, and Google Calendar event merging.
- `client/src/app/core/auth/auth.config.ts` & `auth.service.ts` — Google OAuth scopes and token flow.
- `client/src/app/features/planner/components/integrations-dialog/integrations-dialog.component.ts` — Integration UI dialog.

## User Token Columns (`server/Models/User.cs`)
- Google: `GoogleAuthId`, `GoogleAccessToken`, `GoogleRefreshToken`, `GoogleTokenExpiration`, `GoogleTasksConnected`
- Microsoft: `MicrosoftTodoConnected`, `MicrosoftAccessToken`, `MicrosoftRefreshToken`, `MicrosoftTokenExpiration`

## Test Files
- `server.tests/test_IntegrationService.cs`
