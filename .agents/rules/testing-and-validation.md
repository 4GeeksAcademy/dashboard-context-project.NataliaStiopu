# Testing and Validation Rules

These rules preserve the repository's existing test structure and prevent unsupported runtime claims.

## Frontend tests

- **VERIFIED:** Frontend tests use Vitest. Test scripts are declared in [frontend/package.json](../../frontend/package.json#L6-L13).
- **RULE:** Place utility tests beside modules under `frontend/src/lib/`.
- **VERIFIED:** The current example is [frontend/src/lib/financial-utils.test.ts](../../frontend/src/lib/financial-utils.test.ts#L1-L112).
- **VERIFIED:** Existing frontend tests cover KPI totals, zero-income behavior, cross-year monthly aggregation, and formatters.
- **VERIFIED:** The repository inspection found no frontend component or fetch integration test files. Do not claim such tests exist or broader coverage than was inspected.

## Backend tests

- **VERIFIED:** Backend route tests use FastAPI `TestClient` in [backend/tests/test_routes.py](../../backend/tests/test_routes.py#L1-L151).
- **VERIFIED:** [backend/tests/conftest.py](../../backend/tests/conftest.py#L1-L6) adds the backend directory to `sys.path` for test imports.
- **VERIFIED:** Existing tests cover mock movement generation, date filtering, health, B2B/B2C routes, categories, facets, summaries, comparisons, and alerts.

## Validation evidence

- **VERIFIED:** Tests and Docker Compose were not executed during repository inspection.
- **RULE:** Never claim that tests pass, dependencies install, containers build, the API starts, or an HTTP endpoint works unless the relevant command was executed and the result was observed.
- **RULE:** Record the exact command, scope, and observed result in validation documentation or a final report.
- **RULE:** Distinguish static repository evidence from runtime evidence:
  - Static evidence verifies declarations, source structure, and configuration consistency.
  - Runtime evidence requires execution and observed output.

## Existing validation commands

- **VERIFIED:** The frontend package declares `test`, `test:watch`, `test:coverage`, `build`, `lint`, and `preview` scripts in [frontend/package.json](../../frontend/package.json#L6-L13).
- **VERIFIED:** The README documents Docker Compose startup with `docker compose up --build` in [README.md](../../README.md#L39-L50).
- **RULE:** Do not execute these commands unless validation is requested; when it is, report success or failure exactly.

## Primary evidence

- Findings: F-20–F-28.
