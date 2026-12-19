---
name: verify-ci
description: >-
  Run the full local pre-commit / pre-PR verification suite mirroring .github/workflows/ci.yml (Prettier formatting, Angular Vitest tests, Angular production build, .NET Release build, and xUnit tests). Use when asked to verify changes, check CI readiness, or validate before committing.
---

# Verify CI Locally

Run the exact checks defined in `.github/workflows/ci.yml` to catch formatting, test, or production build failures before pushing.

## Steps

1. **Frontend Formatting Check (Prettier)**
   ```powershell
   cd client
   npx prettier --check "src/**/*.ts" "src/**/*.html" "src/**/*.css"
   ```
   - If formatting fails, fix with `npx prettier --write "src/**/*.ts" "src/**/*.html" "src/**/*.css"` (or only on modified files if unrelated files are untouched) and re-run `--check`.

2. **Frontend Unit Tests (Vitest)**
   ```powershell
   cd client
   npm run test -- --watch=false
   ```

3. **Frontend Production Build**
   ```powershell
   cd client
   npm run build -- --configuration=production
   ```

4. **Backend Release Build & Unit Tests**
   ```powershell
   dotnet restore server/LifePlanner.Api.csproj
   dotnet build server/LifePlanner.Api.csproj --no-restore -c Release
   dotnet test server.tests/server.tests.csproj --no-build -c Release
   ```
   *(If `server.tests` also needs building first, omit `--no-build` on `dotnet test`.)*

5. **Optional Checks (when Docker or E2E tests are relevant)**
   - **Docker builds** (matches `docker-build` CI job, requires Docker Desktop):
     ```powershell
     docker build -t lifeplanner-backend:test ./server
     docker build -t lifeplanner-frontend:test ./client
     ```
   - **Playwright E2E tests** (`client/e2e/`, configured in `client/playwright.config.ts`):
     ```powershell
     cd client
     npx playwright test
     ```

## Output Summary
Report pass/fail status for each step concisely, including exact failing test names or compiler/Prettier diagnostics if anything fails.
