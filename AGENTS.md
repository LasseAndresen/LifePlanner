# Schedulist (LifePlanner) Project Instructions

These instructions complement `.agents/rules/code-style-guide.md` with project-specific architecture, conventions, and hard-won pitfalls.

## Identity & Tech Stack
- **Product naming**: Use **Schedulist** in all user-facing UI, copy, and docs. Keep existing code namespaces (`LifePlanner.Api.*`), `LifePlannerDbContext`, and `LifePlanner.Api.csproj` unchanged.
- **Frontend (`client/`)**: Angular 21 standalone components, Signals (`signal()` / `computed()`), Angular CDK Drag & Drop, Vanilla CSS with **Midnight Glass** tokens in `client/src/styles.css`, Vitest, Prettier.
- **Backend (`server/`)**: .NET 10 Minimal APIs (`server/Endpoints/`), Service + Repository layers (`server/Services/`, `server/Repositories/`), EF Core, Serilog, xUnit + Moq + EF Core InMemory (`server.tests/`).
- **Dual Databases**: SQLite in `Development` and PostgreSQL (`Npgsql`, with `Npgsql.EnableLegacyTimestampBehavior` enabled) in `Production`, configured conditionally in `server/Program.cs`.

## Architecture & Conventions
- **Frontend Smart/Dumb split**: Keep domain logic, HTTP calls, state management, and layout math in `@Injectable` services (using Signals); keep UI components presentational (`@Input()`/`@Output()`). Prefer separate `.html` and `.css` files for non-trivial components instead of large inline templates/styles.
- **Backend layering & DTOs**: Keep `server/Endpoints/*Endpoints.cs` thin (validation, HTTP status codes, `{ detail = ... }` error payloads). Place business logic in `server/Services/` and persistence queries in `server/Repositories/`. Always return DTOs/projections—never raw EF Core entities (prevents circular reference serialization bugs).
- **Minimal API model binding**: On mutating endpoints (`POST`/`PUT`), pass caller parameters like `requesterId` inside the JSON request body DTO rather than mixing query parameters with a JSON body.
- **Multi-user workspaces**: Validate `workspaceId` on all workspace-scoped resources (cards, categories, sticky notes, scheduled instances). Enforce `Owner` role checks on privileged workspace mutations (rename, remove other members, transfer ownership) and preserve shared workspaces when deleting a user.
- **Test naming**: Prefix new unit test files with `test_` (`test_<name>.service.spec.ts` on client, `test_<Name>.cs` on server).

## Known Pitfalls to Avoid
- **Calendar dates & timezones**: Never bucket or serialize calendar day keys with `Date.toISOString()`. Format local date strings (`YYYY-MM-DDT00:00:00`) and parse `YYYY-MM-DD` as local midnight to avoid off-by-one-day shifts.
- **CDK Drag & Drop**: Mutate CDK lists in-place (`moveItemInArray`) to prevent jump-back and off-by-one reorder glitches. Keep `transition: none !important; animation: none !important;` on `.cdk-drag-preview` so the first drag preview is never invisible.
- **Cross-provider EF Core migrations**: Migrations apply to SQLite in Dev and PostgreSQL in Prod. Ensure auto-increment keys include both `Sqlite:Autoincrement` and `Npgsql:ValueGenerationStrategy` annotations and avoid SQLite-only column types.
- **Third-party sync resilience**: Preserve local item ordering positions across Google Tasks and Microsoft To-Do syncs, route external HTTP clients via `IHttpClientFactory` with `.AddStandardResilienceHandler()`, and keep OAuth token refresh non-disruptive.

## Verification Before Finishing
Match the CI pipeline in `.github/workflows/ci.yml`:
- **Frontend (`client/`)**:
  - `npx prettier --check "src/**/*.ts" "src/**/*.html" "src/**/*.css"`
  - `npm run test -- --watch=false`
  - `npm run build -- --configuration=production`
- **Backend (repo root)**:
  - `dotnet build server/LifePlanner.Api.csproj -c Release`
  - `dotnet test server.tests/server.tests.csproj -c Release`
