# Financial Dashboard Project Summary

## Evidence convention

This document summarizes repository files as inspected. **Verified** means directly supported by code or documentation. **Unknown** means the files do not establish the fact. Static inspection does not prove that the application starts successfully or that tests pass.

## Product Overview

**Verified:** The README describes a financial metrics dashboard with a React and TypeScript frontend and a FastAPI backend ([README.md](README.md#L18)). The frontend renders key performance indicators and income/outcome and profit-percentage charts ([frontend/src/App.tsx](frontend/src/App.tsx#L58), [frontend/src/App.tsx](frontend/src/App.tsx#L65), [frontend/src/App.tsx](frontend/src/App.tsx#L66)). Its apparent purpose is to summarize and visualize financial movements; the files do not identify a specific user group or business workflow.

**Verified:** The records are simulated, not loaded from a configured financial data source. The backend builds movements using Python's `random` functions, generates a set of records, and seeds the generator when the metrics endpoint runs ([backend/app/routes.py](backend/app/routes.py#L71), [backend/app/routes.py](backend/app/routes.py#L94), [backend/app/routes.py](backend/app/routes.py#L255)). No database connection or database dependency is shown in the inspected backend application and requirements ([backend/app/main.py](backend/app/main.py#L1), [backend/app/routes.py](backend/app/routes.py#L1), [backend/requirements.txt](backend/requirements.txt#L1)).

## Architecture

### Frontend

The browser page is defined in [frontend/index.html](frontend/index.html#L10), which loads [frontend/src/main.tsx](frontend/src/main.tsx#L6). `main.tsx` mounts the React application; [frontend/src/App.tsx](frontend/src/App.tsx#L16) fetches financial data, while [lines 26](frontend/src/App.tsx#L26) and [27](frontend/src/App.tsx#L27) initialize loading and error state. The app renders dashboard components, including its KPI row ([frontend/src/App.tsx](frontend/src/App.tsx#L58)). It calculates KPI totals and monthly chart data in the frontend using [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts#L21). The shared movement and display data shapes are defined in [frontend/src/lib/financial-types.ts](frontend/src/lib/financial-types.ts#L5).

### Backend

The backend application is created in [backend/app/main.py](backend/app/main.py#L6). It configures CORS middleware and registers the router from `routes.py` ([backend/app/main.py](backend/app/main.py#L8), [backend/app/main.py](backend/app/main.py#L14)). The route module defines the data models, generates mock movements, filters and summarizes them, and exposes the API endpoints ([backend/app/routes.py](backend/app/routes.py#L20), [backend/app/routes.py](backend/app/routes.py#L94), [backend/app/routes.py](backend/app/routes.py#L243)).

### Request flow

`App.tsx` requests `/api/metrics` ([frontend/src/App.tsx](frontend/src/App.tsx#L16)). Vite is configured to proxy `/api` requests to `http://backend:8000` ([frontend/vite.config.ts](frontend/vite.config.ts#L9), [frontend/vite.config.ts](frontend/vite.config.ts#L11)). The backend registers a matching `/api/metrics` route ([backend/app/routes.py](backend/app/routes.py#L248)). In the Compose configuration, the service is named `backend` ([docker-compose.yml](docker-compose.yml#L14)); this name matches the hostname in the Vite proxy target.

## Technology Stack

- **Languages:** TypeScript in the frontend ([frontend/src/main.tsx](frontend/src/main.tsx#L1), [frontend/package.json](frontend/package.json#L39)); Python in the backend ([backend/app/main.py](backend/app/main.py#L1)).
- **Frontend frameworks and tools:** React and React DOM are declared in [frontend/package.json](frontend/package.json#L19) and [line 20](frontend/package.json#L20). Vite, TypeScript, Tailwind CSS's Vite plugin, and Vitest are declared in the development dependencies ([frontend/package.json](frontend/package.json#L25), [frontend/package.json](frontend/package.json#L39), [frontend/package.json](frontend/package.json#L41), [frontend/package.json](frontend/package.json#L42)). Recharts and Lucide React are also declared dependencies ([frontend/package.json](frontend/package.json#L18), [frontend/package.json](frontend/package.json#L21)).
- **Backend framework and tools:** FastAPI and Uvicorn are listed in [backend/requirements.txt](backend/requirements.txt#L1) and [line 2](backend/requirements.txt#L2). The backend image also runs `debugpy` ([backend/requirements.txt](backend/requirements.txt#L3), [backend/Dockerfile](backend/Dockerfile#L12)).
- **Container tooling:** Dockerfiles define each image, while [docker-compose.yml](docker-compose.yml#L1) defines how the two services are built and connected.
- **Declared container base images:** Node 24 Alpine for the frontend ([frontend/Dockerfile](frontend/Dockerfile#L1)) and Python 3.13 slim for the backend ([backend/Dockerfile](backend/Dockerfile#L1)). These are image declarations, not confirmation of the versions available on the host.

## Execution Configuration

**Documented command:** The README instructs developers to run:

```bash
docker compose up --build
```

This is stated in [README.md](README.md#L42) and [README.es.md](README.es.md#L42). The files configure, but do not prove successful execution of, that startup path.

**Configured services and ports:** [docker-compose.yml](docker-compose.yml#L1) defines `frontend` and `backend`. It maps frontend port `5173` ([docker-compose.yml](docker-compose.yml#L6)), backend port `8000` ([docker-compose.yml](docker-compose.yml#L18)), and backend debug port `5678` ([docker-compose.yml](docker-compose.yml#L20)). The frontend service declares a dependency on the backend ([docker-compose.yml](docker-compose.yml#L11)); no health check is configured in this file, so readiness timing is not established by this configuration.

The frontend Dockerfile installs npm packages and runs the Vite development server on `0.0.0.0:5173` ([frontend/Dockerfile](frontend/Dockerfile#L5), [frontend/Dockerfile](frontend/Dockerfile#L12)). The backend Dockerfile installs `requirements.txt` and launches Uvicorn through `debugpy` on `0.0.0.0:8000`, with debugpy listening on `0.0.0.0:5678` ([backend/Dockerfile](backend/Dockerfile#L5), [backend/Dockerfile](backend/Dockerfile#L12)). Compose bind-mounts the frontend and backend directories into `/app` ([docker-compose.yml](docker-compose.yml#L8), [docker-compose.yml](docker-compose.yml#L21)).

**Environment configuration:** [frontend/.env.example](frontend/.env.example) contains an optional `VITE_API_BASE_URL` setting. The app uses that value as a prefix for its request URL and defaults to an empty string when it is unset ([frontend/src/App.tsx](frontend/src/App.tsx#L13)). The README says the Vite proxy handles `/api` by default and suggests copying the example file to `.env` to target a different backend ([README.md](README.md#L45)). The README does not explicitly state the destination directory for that copy, so the intended location is ambiguous from its wording.

**Not verified:** No services were started and no dependencies or tests were run for this summary. Whether the configured containers build, the services start, or the frontend successfully receives API responses is unknown.

## Current Implementation and Limitations

The backend provides a health endpoint and metric endpoints for raw movements, facets, summaries, top categories, comparisons, alerts, B2B records, and B2C records ([backend/app/routes.py](backend/app/routes.py#L243), [backend/app/routes.py](backend/app/routes.py#L248), [backend/app/routes.py](backend/app/routes.py#L262), [backend/app/routes.py](backend/app/routes.py#L268), [backend/app/routes.py](backend/app/routes.py#L287), [backend/app/routes.py](backend/app/routes.py#L305), [backend/app/routes.py](backend/app/routes.py#L342), [backend/app/routes.py](backend/app/routes.py#L362), [backend/app/routes.py](backend/app/routes.py#L378)). The frontend app inspected here calls only `/api/metrics`; it computes dashboard totals and monthly series from those returned movements ([frontend/src/App.tsx](frontend/src/App.tsx#L16), [frontend/src/App.tsx](frontend/src/App.tsx#L32), [frontend/src/App.tsx](frontend/src/App.tsx#L33)).

The financial movement fields include date, amount, operation type, category, and business type ([backend/app/routes.py](backend/app/routes.py#L20), [frontend/src/lib/financial-types.ts](frontend/src/lib/financial-types.ts#L5)). The frontend computes income, outcome, profit, and profit percentage, then groups data by month ([frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts#L21), [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts#L36)).

**Supported limitation:** The dashboard header is hard-coded to `2024 - Full Year` ([frontend/src/App.tsx](frontend/src/App.tsx#L49)), while backend mock movement dates are generated relative to the current date ([backend/app/routes.py](backend/app/routes.py#L65), [backend/app/routes.py](backend/app/routes.py#L97)). Therefore the displayed period label is not derived from the returned data and may not describe its dates.

**Unknown:** The inspected files do not establish production deployment behavior, real financial data integration, persistence, authentication, or whether every backend endpoint is intended to be exposed in the UI.

## Development Notes for AI Agents

- Frontend entry point: [frontend/src/main.tsx](frontend/src/main.tsx).
- Main application component: [frontend/src/App.tsx](frontend/src/App.tsx).
- API entry point: [backend/app/main.py](backend/app/main.py).
- API routes and mock data: [backend/app/routes.py](backend/app/routes.py).
- Financial calculations: [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts).
- Shared frontend data types: [frontend/src/lib/financial-types.ts](frontend/src/lib/financial-types.ts).
- Local development orchestration: [docker-compose.yml](docker-compose.yml).
- No runtime behavior or test results have been verified yet.
