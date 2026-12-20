# API and Integration Rules

These rules describe the current frontend/backend contract and container communication. They are based on static repository evidence, not runtime verification.

## Shared data contract

- **VERIFIED:** Use `create_date` as the movement date property. [backend/app/routes.py](../../backend/app/routes.py#L20-L25) declares `create_date: date`; [frontend/src/lib/financial-types.ts](../../frontend/src/lib/financial-types.ts#L5-L10) declares `create_date: string`.
- **VERIFIED:** There is no Pydantic alias or frontend field remapping for `create_date`. [frontend/src/App.tsx](../../frontend/src/App.tsx#L13-L20) passes fetched movements directly to frontend utilities, and [frontend/src/lib/financial-utils.ts](../../frontend/src/lib/financial-utils.ts#L36-L44) reads `m.create_date` directly.
- **RULE:** Keep the JSON date representation, numeric fields, operation type, category, and business type synchronized with Pydantic and TypeScript definitions when contracts change.
- **RULE:** Do not rename `create_date` to `date` or add remapping without intentionally changing and validating both sides of the API contract.

## Frontend API requests

- **VERIFIED:** Default to relative `/api` requests. [frontend/src/App.tsx](../../frontend/src/App.tsx#L13-L16) defaults `VITE_API_BASE_URL` to an empty string and requests `/api/metrics`.
- **RULE:** Treat `VITE_API_BASE_URL` as an optional override for a different backend origin; do not add a new API convention merely to introduce one.
- **RULE:** Preserve HTTP success checks and JSON response handling unless the project adopts a shared request library.

## Vite proxy and CORS

- **VERIFIED:** [frontend/vite.config.ts](../../frontend/vite.config.ts#L9-L15) proxies `/api` to `http://backend:8000` for the Compose service setup.
- **VERIFIED:** [backend/app/main.py](../../backend/app/main.py#L8-L13) currently enables permissive CORS for all origins, methods, and headers.
- **RULE:** Do not change the CORS policy casually or assume production readiness.

## Docker Compose communication

- **VERIFIED:** [docker-compose.yml](../../docker-compose.yml#L1-L22) defines `frontend` and `backend` services, maps `5173:5173`, `8000:8000`, and `5678:5678`, and mounts source directories.
- **VERIFIED:** [docker-compose.yml](../../docker-compose.yml#L11-L12) declares `frontend` to depend on `backend`, while [frontend/vite.config.ts](../../frontend/vite.config.ts#L9-L15) uses `backend` as the proxy hostname.
- **RULE:** Preserve the Compose service name and Vite proxy hostname together when changing either side.
- **VERIFIED:** `docker-compose.yml` declares `depends_on` for service start ordering and no health check or wait mechanism is configured.
- **RULE:** Do not treat `depends_on` as a backend readiness guarantee.
- **UNKNOWN:** Docker startup and network connectivity are not established until they are executed and observed.

## Primary evidence

- Findings: F-15 through F-19 and F-26, F-28.
