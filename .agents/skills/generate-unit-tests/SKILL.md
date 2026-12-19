---
name: generate-unit-tests
description: >-
  Generate or expand unit tests for Angular services/components (Vitest) and .NET services/repositories/endpoints (xUnit) in Schedulist. Use when asked to write unit tests, improve coverage, or add tests alongside a feature or bug fix.
---

# Generate Unit Tests

Generate comprehensive unit tests for each target file and each public method, following Schedulist's naming conventions and test harnesses.

## Core Requirements
- Generate unit tests for each target file and each public method (happy paths, error/validation paths, permission checks, and edge cases).
- Prefix all new unit test files with `test_`:
  - **Client**: `test_<file-name>.spec.ts` colocated next to the source file (e.g., `client/src/app/core/services/test_workspace.service.spec.ts`).
  - **Server**: `test_<ClassName>.cs` inside `server.tests/` (e.g., `server.tests/test_WorkspaceService.cs`).

## Frontend Pattern (Angular 21 + Vitest)
1. Import Vitest primitives (`describe, it, expect, beforeEach, afterEach, vi` from `'vitest'`).
2. Configure `TestBed.configureTestingModule` with:
   - `provideHttpClient()` and `provideHttpClientTesting()` for HTTP services.
   - Mocked `NotificationService` (`{ error: vi.fn(), success: vi.fn(), show: vi.fn() }`) when the service emits toasts.
   - A stubbed `localStorage` via `vi.stubGlobal('localStorage', ...)` whenever the service reads/writes persisted state.
3. Verify URLs against `${environment.apiBaseUrl}/api/...`, HTTP methods, request bodies, signal updates, and notification calls.
4. Always call `httpMock.verify()` and `vi.restoreAllMocks()` in `afterEach`.

## Backend Pattern (.NET 10 + xUnit + Moq + EF Core InMemory)
1. Use a fresh `LifePlannerDbContext` per test via `UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())`.
2. Build `IConfiguration` with `ConfigurationBuilder().AddInMemoryCollection(...)` when testing config-driven behavior (such as default category seeding).
3. Mock external dependencies (`IGoogleTasksService`, `IMicrosoftTodoService`, `IGoogleCalendarService`, `ILogger<T>`) with `Moq`.
4. Use Arrange / Act / Assert structure and explicitly test:
   - Missing entities (`null` / `false` returns).
   - Multi-tenant / `Owner` authorization failures (`UnauthorizedAccessException`).
   - Shared-workspace invariants (e.g., deleting a user or removing a member preserves shared workspaces and handles ownership transfer).

## Verification
Run the affected test suite(s) and confirm all tests pass:
- **Client**: `cd client; npm run test -- --watch=false`
- **Server**: `dotnet test server.tests/server.tests.csproj -c Release`
