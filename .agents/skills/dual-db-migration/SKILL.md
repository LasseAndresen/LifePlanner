---
name: dual-db-migration
description: >-
  Create, audit, and verify Entity Framework Core schema changes and migrations that work cleanly on both SQLite (Development) and PostgreSQL/Npgsql (Production) in Schedulist. Use when modifying EF models, DbContext relationships, or database migrations.
---

# Dual-DB EF Core Migration (SQLite + PostgreSQL)

Schedulist uses SQLite in `Development` and PostgreSQL (`Npgsql`) in `Production` (`server/Program.cs`), sharing a single `server/Migrations/` folder. Follow this procedure whenever changing EF Core models or relationships.

## Steps

1. **Update Models & `LifePlannerDbContext`**
   - Update entity classes in `server/Models/` and matching DTOs (`*Dto.cs`).
   - Configure foreign keys, unique indexes, and explicit `DeleteBehavior` rules in `server/Data/LifePlannerDbContext.cs` (`OnModelCreating`). Avoid provider-specific SQL defaults or column types.

2. **Generate the Migration**
   ```powershell
   cd server
   dotnet ef migrations add <DescriptiveMigrationName>
   ```

3. **Audit the Generated Migration for Cross-Provider Safety**
   Inspect the newly generated `server/Migrations/<Timestamp>_<Name>.cs` file and verify:
   - Any new auto-increment integer primary key includes **both** annotations (matching `20260531200342_InitialCreate.cs`):
     ```csharp
     .Annotation("Sqlite:Autoincrement", true)
     .Annotation("Npgsql:ValueGenerationStrategy", Npgsql.EntityFrameworkCore.PostgreSQL.Metadata.NpgsqlValueGenerationStrategy.IdentityByDefaultColumn)
     ```
   - Remove or generalize provider-specific `type:` strings (such as SQLite `TEXT`/`INTEGER` on columns) when they break PostgreSQL type mapping.
   - Check `DateTime` columns align with `Npgsql.EnableLegacyTimestampBehavior = true` in `server/Program.cs`.
   - Confirm destructive operations (`DropColumn`, `AlterColumn` on SQLite) are safe or handled explicitly.

4. **Apply & Verify Locally (SQLite)**
   ```powershell
   cd server
   dotnet ef database update
   ```
   If the local dev database needs a clean rebuild from scratch, use `.\reset-db.ps1` (confirm with the user before wiping local data).

5. **Verify Build, Tests, and Production PostgreSQL**
   - Run backend build and tests:
     ```powershell
     dotnet build server/LifePlanner.Api.csproj -c Release
     dotnet test server.tests/server.tests.csproj -c Release
     ```
   - When Docker Desktop is available and the user wants full prod verification, test the migration against PostgreSQL via `.\run-prod-docker.ps1` (which runs `docker-compose -f docker-compose.prod.yml up --build` and executes `MigrateAsync()` on startup).
