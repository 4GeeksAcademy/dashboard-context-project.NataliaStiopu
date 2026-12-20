# Technology and Architecture Memory

## Status legend

- **VERIFIED:** directly supported by repository files.
- **INFERRED:** a reasonable conclusion based on the inspected structure.
- **UNKNOWN:** not established by repository evidence.

## Frontend

**VERIFIED:** TypeScript and React are declared in [frontend/package.json](../frontend/package.json#L15-L42). Vite provides development/build tooling, Tailwind CSS supplies styling, Recharts supplies charts, and Vitest supplies frontend tests ([frontend/package.json](../frontend/package.json#L6-L42)).

**VERIFIED:** The browser entry chain is [frontend/index.html](../frontend/index.html#L10-L11) -> [frontend/src/main.tsx](../frontend/src/main.tsx) -> [frontend/src/App.tsx](../frontend/src/App.tsx).

## Backend

**VERIFIED:** Python, FastAPI, Uvicorn, debugpy, pytest, pytest-cov, and httpx are declared in [backend/requirements.txt](../backend/requirements.txt).

**VERIFIED:** The application entry point is [backend/app/main.py](../backend/app/main.py#L1-L14), and API route definitions and mock data logic are in [backend/app/routes.py](../backend/app/routes.py).

## Architecture

**VERIFIED:** The frontend fetches `/api/metrics` from [frontend/src/App.tsx](../frontend/src/App.tsx#L13-L20). Vite proxies `/api` to `http://backend:8000` in [frontend/vite.config.ts](../frontend/vite.config.ts#L9-L15). The backend defines the matching `/api/metrics` route in [backend/app/routes.py](../backend/app/routes.py#L248-L255).

**VERIFIED:** Docker Compose defines the `frontend` and `backend` services in [docker-compose.yml](../docker-compose.yml#L1-L22). Configured ports are `5173` for frontend, `8000` for backend, and `5678` for debugpy.

## Data contract

**VERIFIED:** The backend and frontend both use `create_date` as the movement date property. The backend Pydantic model defines it in [backend/app/routes.py](../backend/app/routes.py#L20-L25), while the frontend TypeScript interface declares it as an ISO date string in [frontend/src/lib/financial-types.ts](../frontend/src/lib/financial-types.ts#L5-L10). No alias or frontend remapping was found.

## Folder structure

- **VERIFIED:** `frontend/` contains the React/TypeScript/Vite application, Dockerfile, and package configuration.
- **VERIFIED:** Dashboard components are under [frontend/src/components/dashboard/](../frontend/src/components/dashboard/), shared primitives are under [frontend/src/components/ui/](../frontend/src/components/ui/), and financial types/utilities are under [frontend/src/lib/](../frontend/src/lib/).
- **VERIFIED:** `backend/app/` contains the FastAPI application entry point and routes: [backend/app/main.py](../backend/app/main.py) and [backend/app/routes.py](../backend/app/routes.py).
- **VERIFIED:** `backend/tests/` contains pytest/FastAPI TestClient tests: [backend/tests/test_routes.py](../backend/tests/test_routes.py) and [backend/tests/conftest.py](../backend/tests/conftest.py).
- **VERIFIED:** [docker-compose.yml](../docker-compose.yml) is the local container orchestration configuration.

## Development tools and dependency management

**VERIFIED:** Frontend dependencies are managed with npm through [frontend/package.json](../frontend/package.json) and [frontend/package-lock.json](../frontend/package-lock.json). Backend dependencies are listed without exact version pins in [backend/requirements.txt](../backend/requirements.txt).

**VERIFIED:** The frontend manifest declares React `^19.2.4`, React DOM `^19.2.4`, Vite `^8.0.4`, TypeScript `~6.0.2`, Tailwind CSS `^4.2.2`, Recharts `^3.8.1`, and Vitest `^4.1.4` ([frontend/package.json](../frontend/package.json#L15-L42)). These are declared dependency ranges, not installed or running versions.

**VERIFIED:** The current lockfile resolves direct frontend packages to React `19.2.5`, React DOM `19.2.5`, Vite `8.0.8`, TypeScript `6.0.2`, Tailwind CSS `4.2.2`, Recharts `3.8.1`, and Vitest `4.1.4` ([frontend/package-lock.json](../frontend/package-lock.json)). Lockfile resolutions do not prove that they are currently installed or running.

**VERIFIED:** Frontend scripts include development, build, lint, preview, test, watch, and coverage commands ([frontend/package.json](../frontend/package.json#L6-L13)). ESLint configuration is in [frontend/eslint.config.js](../frontend/eslint.config.js#L1-L25). No Prettier configuration was found.

**UNKNOWN:** Runtime startup, test pass status, and container build success were not verified.
