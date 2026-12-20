# Current Project Status

## Status legend

- **VERIFIED:** directly supported by repository files or observed static inspection.
- **UNKNOWN:** not established by repository evidence or execution.

## Implemented features

**VERIFIED:** The repository contains a React/TypeScript frontend and FastAPI backend for displaying mock financial metrics.

**VERIFIED:** The frontend currently requests `/api/metrics`, calculates KPIs and monthly values, and renders KPI cards and charts ([frontend/src/App.tsx](../frontend/src/App.tsx#L13-L66), [frontend/src/lib/financial-utils.ts](../frontend/src/lib/financial-utils.ts#L21-L64)).

**VERIFIED:** The backend exposes health and financial metric routes, including raw metrics, facets, summaries, top categories, comparisons, alerts, B2B, and B2C endpoints ([backend/app/routes.py](../backend/app/routes.py#L243-L390)).

**VERIFIED:** Financial movements are generated in memory using a seeded random generator. No inspected database connection or real-data adapter is present ([backend/app/routes.py](../backend/app/routes.py#L71-L104), [backend/requirements.txt](../backend/requirements.txt)).

## Testing status

**VERIFIED:** Frontend utility tests exist in [frontend/src/lib/financial-utils.test.ts](../frontend/src/lib/financial-utils.test.ts).

**VERIFIED:** Backend route tests exist in [backend/tests/test_routes.py](../backend/tests/test_routes.py), with test import setup in [backend/tests/conftest.py](../backend/tests/conftest.py).

**UNKNOWN:** Tests were not executed during repository inspection. Test pass or failure status is unknown.

**VERIFIED:** Repository inspection found no frontend component or fetch integration test files.

## Known limitations and risks

- **VERIFIED:** The HTML title differs from the README product title ([README.md](../README.md#L1), [frontend/index.html](../frontend/index.html#L7)).
- **VERIFIED:** The dashboard period label is hard-coded to `2024 - Full Year` while mock movement dates are generated relative to the current date ([frontend/src/App.tsx](../frontend/src/App.tsx#L49), [backend/app/routes.py](../backend/app/routes.py#L65-L69)).
- **VERIFIED:** The README does not clearly state the destination directory for copying `.env.example` ([README.md](../README.md#L46)).
- **VERIFIED:** Compose `depends_on` is static ordering only; no health check or wait mechanism is configured ([docker-compose.yml](../docker-compose.yml#L11-L12)).
- **VERIFIED:** CORS permits all origins, methods, and headers in the inspected backend setup ([backend/app/main.py](../backend/app/main.py#L8-L13)).
- **VERIFIED:** A frontend mock dataset exists but is not referenced from application code ([frontend/src/lib/mock-data.ts](../frontend/src/lib/mock-data.ts)).
- **VERIFIED:** No Prettier configuration was found during repository inspection. Existing files should be treated as the source of truth for local formatting style.

## Unknown or unverified aspects

- Docker Compose startup success and container build success.
- Dependency installation success.
- Runtime API availability and frontend/backend connectivity.
- Test pass or failure status.
- Production deployment behavior.
- Whether real financial data integration or production persistence exists outside the inspected repository.
- Authentication or authorization.
- Whether every backend endpoint is intended for UI use.

Do not describe the items above as implemented or passing until they are verified by actual execution evidence.
