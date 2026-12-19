---
name: add-workspace-feature
description: >-
  Implement an end-to-end full-stack workspace feature in Schedulist following the project's layered .NET Minimal API and Angular Smart/Dumb Signal architecture. Use when adding a new workspace-scoped endpoint, entity capability, or collaborative workspace action.
---

# Add Workspace Feature (Full-Stack Vertical Slice)

Use this checklist when adding a new feature that spans the .NET backend and Angular frontend in Schedulist.

## 1. Backend Data & Service Layer (`server/`)
1. **Models & DTOs (`server/Models/`)**:
   - Define request records (e.g., `record RenameWorkspaceRequest(string Name, int RequesterId)`) and response DTOs.
   - Never expose raw EF Core entities from endpoints.
   - If schema changes are required, follow the `dual-db-migration` skill.
2. **Service / Repository (`server/Services/`, `server/Repositories/`)**:
   - Put business rules in an interface + implementation (`I*Service` / `*Service`) and register it in `server/Program.cs`.
   - Validate `workspaceId` on workspace-scoped data.
   - Enforce `Owner` membership checks (`WorkspaceUsers`) for privileged actions; throw `UnauthorizedAccessException` or `InvalidOperationException` with clear messages for the endpoint to map.
   - Keep shared-workspace invariants intact (never delete shared workspace data if other members remain).

## 2. Backend Minimal API Endpoint (`server/Endpoints/`)
1. Keep route handlers thin: validate required inputs, call the service, and map exceptions consistently:
   - Missing entity -> `Results.NotFound(...)`
   - Validation / authorization error -> `Results.BadRequest(new { detail = ex.Message })` or `Results.ValidationProblem(...)`
2. Pass caller identity/action parameters (like `requesterId`) inside the JSON body DTO on `POST`/`PUT` routes instead of mixing query params with a JSON body.
3. Apply `.RequireRateLimiting("AuthLimiter")` or `.RequireRateLimiting("SyncLimiter")` if the endpoint touches auth or third-party APIs.
4. Register any new endpoint group in `server/Program.cs`.

## 3. Frontend State & UI (`client/src/app/`)
1. **Models**: Update `client/src/app/core/models/planner.models.ts` to match the backend DTO contract.
2. **Service (`client/src/app/core/services/`)**:
   - Add the HTTP method in the appropriate `@Injectable` service using `${environment.apiBaseUrl}/api/...`.
   - Update Signals (`workspaces`, `activeWorkspace`, `cards`, etc.) via `.update()` / `.set()` inside `tap(...)`.
   - Surface user feedback through `NotificationService` (`success` / `error`).
3. **Components (`client/src/app/features/`)**:
   - Keep UI components dumb (`@Input()` / `@Output()`), wiring service calls in smart containers like `planner.component.ts`.
   - Separate `.html` and `.css` files for non-trivial components.
   - Use **Midnight Glass** CSS variables (`--bg-glass`, `--border-glass`, `--accent-primary`, etc.) from `client/src/styles.css`.
   - If adding drag-and-drop or calendar dates, follow the CDK in-place mutation and local-date rules in `AGENTS.md`.

## 4. Tests & Verification
1. Add/update unit tests using the `generate-unit-tests` skill (`server.tests/test_*.cs` and `client/src/app/**/test_*.spec.ts`).
2. Run the `ci-gate` skill (or the verification commands in `AGENTS.md`) to confirm Prettier, Vitest, Angular production build, and `.NET` build/tests all pass.
