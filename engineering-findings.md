# Engineering Findings: Financial Dashboard

## Status legend

- **VERIFIED**: directly supported by repository code or configuration.
- **INFERRED**: a reasonable conclusion supported by multiple observations, but not explicitly documented.
- **UNKNOWN**: insufficient evidence. Runtime behavior, test results, and deployment conventions are not established.

## 1. Frontend findings

### F-01: React is organized around a root application component

- **Category:** Frontend organization
- **Status:** VERIFIED
- **Evidence:** [frontend/src/main.tsx](frontend/src/main.tsx#L1-L10) mounts `App`; [frontend/src/App.tsx](frontend/src/App.tsx#L23-L70) owns the main dashboard composition.
- **Why it matters:** Future dashboard changes may be concentrated in `App.tsx`; moving fetch or layout logic without a clear boundary can increase its size.
- **Proposed rule/recommendation:** Keep framework bootstrapping in `main.tsx` and preserve `App.tsx` as the dashboard composition/root state owner unless a change justifies another boundary.

### F-02: Components are split by dashboard responsibility and shared UI primitives

- **Category:** Component organization
- **Status:** VERIFIED
- **Evidence:** [frontend/src/components/dashboard/dashboard-header.tsx](frontend/src/components/dashboard/dashboard-header.tsx#L1-L32), [frontend/src/components/dashboard/kpi-row.tsx](frontend/src/components/dashboard/kpi-row.tsx#L1-L43), [frontend/src/components/dashboard/kpi-card.tsx](frontend/src/components/dashboard/kpi-card.tsx#L1-L61), [frontend/src/components/dashboard/income-outcome-chart.tsx](frontend/src/components/dashboard/income-outcome-chart.tsx#L1-L119), and [frontend/src/components/dashboard/profit-percent-chart.tsx](frontend/src/components/dashboard/profit-percent-chart.tsx#L1-L103) separate header, KPI, card, and chart concerns. Shared primitives include [frontend/src/components/ui/card.tsx](frontend/src/components/ui/card.tsx).
- **Why it matters:** Reuse and naming should follow existing feature-folder and UI-primitive boundaries.
- **Proposed rule/recommendation:** Add dashboard-specific components under `src/components/dashboard/` and reusable generic UI under `src/components/ui/`.

### F-03: TypeScript types are explicit and colocated in a shared module

- **Category:** TypeScript conventions
- **Status:** VERIFIED
- **Evidence:** [frontend/src/lib/financial-types.ts](frontend/src/lib/financial-types.ts#L1-L24) declares unions and interfaces. [frontend/src/App.tsx](frontend/src/App.tsx#L6-L11) uses `import { type ... }`, and [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts#L1-L5) imports types explicitly.
- **Why it matters:** Financial movement fields and dashboard result shapes should remain consistent across API, calculations, components, and tests.
- **Proposed rule/recommendation:** Update shared types before changing API/model shapes, and use `type` imports where only types are needed.

### F-04: State is managed locally with React hooks

- **Category:** State management
- **Status:** VERIFIED
- **Evidence:** [frontend/src/App.tsx](frontend/src/App.tsx#L23-L27) uses `useState` for metrics, monthly data, loading, and error; [frontend/src/App.tsx](frontend/src/App.tsx#L29-L40) performs fetching in `useEffect`.
- **Why it matters:** There is no evidence of Redux, Zustand, context, or server-state libraries in this project.
- **Proposed rule/recommendation:** Prefer local hooks for state limited to one screen; do not add a global store unless the repository grows across several shared state owners.

### F-05: Fetching, loading, and error handling use an explicit one-screen pattern

- **Category:** Data fetching
- **Status:** VERIFIED
- **Evidence:** [frontend/src/App.tsx](frontend/src/App.tsx#L13-L20) wraps `fetch`, checks `response.ok`, and returns JSON; [frontend/src/App.tsx](frontend/src/App.tsx#L29-L40) updates state in success, error, and finally phases.
- **Why it matters:** Changes to API behavior must preserve loading and error UI. The error path currently exposes only a generic Spanish message.
- **Proposed rule/recommendation:** Keep a fetch wrapper near the consuming module, check HTTP success, and update loading/error state explicitly until a shared pattern is established.

### F-06: Tailwind utilities and CSS variables provide the styling system

- **Category:** Styling
- **Status:** VERIFIED
- **Evidence:** [frontend/src/index.css](frontend/src/index.css#L1-L45) imports Tailwind and defines light/dark CSS variables; [frontend/src/index.css](frontend/src/index.css#L47-L115) maps theme colors and font variables. Components use utility classes and `var(...)` chart/badge colors, for example [frontend/src/components/dashboard/kpi-card.tsx](frontend/src/components/dashboard/kpi-card.tsx#L13-L35).
- **Why it matters:** New styles should reuse established semantic tokens instead of introducing arbitrary parallel colors.
- **Proposed rule/recommendation:** Use existing Tailwind utilities and CSS variable names; update the shared theme before adding new palette values.

### F-07: Pure financial transformations are separated into utility functions

- **Category:** Utilities
- **Status:** VERIFIED
- **Evidence:** [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts#L21-L64) calculates KPIs and monthly data; [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts#L66-L84) formats currency and percentages.
- **Why it matters:** Repeated calculation or formatting logic belongs in testable utility functions rather than JSX components.
- **Proposed rule/recommendation:** Keep pure financial transformations in `financial-utils.ts` and use shared formatters for display values.

### F-08: An additional frontend mock dataset exists but is not referenced

- **Category:** Data conventions
- **Status:** VERIFIED
- **Evidence:** [frontend/src/lib/mock-data.ts](frontend/src/lib/mock-data.ts#L1-L5) exports `mockMovements`; repository search found no import or reference outside that file.
- **Why it matters:** It is currently a second, unused mock-data source and could create confusion with backend-generated mock data.
- **Proposed rule/recommendation:** Do not add runtime reads to this dataset unless it is intentionally adopted; preserve current API-over-proxy behavior and avoid silently mixing mock sources.

## 2. Backend findings

### F-09: FastAPI setup is centralized in one application module

- **Category:** Backend organization
- **Status:** VERIFIED
- **Evidence:** [backend/app/main.py](backend/app/main.py#L1-L14) creates `FastAPI`, configures CORS, and includes the route router.
- **Why it matters:** Global middleware and app lifecycle configuration have one obvious owner.
- **Proposed rule/recommendation:** Keep app construction and global middleware in `main.py`; place endpoint functions and endpoint models in the owning route module.

### F-10: Routes use one APIRouter module and direct Pydantic response models

- **Category:** API structure
- **Status:** VERIFIED
- **Evidence:** [backend/app/routes.py](backend/app/routes.py#L18-L54) defines Pydantic models; [backend/app/routes.py](backend/app/routes.py#L243-L255) and subsequent route declarations use `APIRouter` plus `response_model`.
- **Why it matters:** Endpoint changes should update response models and route parameters together.
- **Proposed rule/recommendation:** Continue declaring response models and FastAPI query types beside route functions; avoid ad hoc dictionaries for typed API responses.

### F-11: Pydantic and Literal types constrain financial values

- **Category:** Validation
- **Status:** VERIFIED
- **Evidence:** [backend/app/routes.py](backend/app/routes.py#L9-L28) declares Literal categories and Pydantic models, including date and numeric fields.
- **Why it matters:** Invalid operation types, categories, and business types are rejected or represented by shared constraints.
- **Proposed rule/recommendation:** Reuse the existing Literals and Pydantic models; add or extend them rather than accepting untyped dictionaries.

### F-12: Business calculations are plain functions in the route module

- **Category:** Backend logic organization
- **Status:** VERIFIED
- **Evidence:** [backend/app/routes.py](backend/app/routes.py#L107-L216) filters, summarizes, calculates net values, and detects alerts. [backend/app/routes.py](backend/app/routes.py#L248-L390) exposes those functions through routes.
- **Why it matters:** Route functions currently delegate to module-level helpers, but the module combines transport and calculations.
- **Proposed rule/recommendation:** Preserve route/helper separation for small changes; move logic to another module only if it becomes too large or reusable outside routes.

### F-13: Data generation uses seeded in-memory Python randomness

- **Category:** Data access
- **Status:** VERIFIED
- **Evidence:** [backend/app/routes.py](backend/app/routes.py#L71-L104) uses `random`, `date`, and a seed, returning 360 generated movements. `/api/metrics` and other endpoints call `generate_mock_movements(seed=42)` ([backend/app/routes.py](backend/app/routes.py#L248-L255)).
- **Why it matters:** API values are deterministic mock data, not evidence of persistence or real financial integration.
- **Proposed rule/recommendation:** Do not describe generated values as real or persisted. If replacing mock data, introduce an explicit repository/data-access boundary and update endpoint tests.

### F-14: Backend error handling relies mainly on FastAPI defaults

- **Category:** Error handling
- **Status:** VERIFIED
- **Evidence:** [backend/app/main.py](backend/app/main.py#L1-L14) has no custom exception handlers. [backend/app/routes.py](backend/app/routes.py#L248-L390) relies on response models and FastAPI query validation.
- **Why it matters:** Custom application errors are not centralized, and malformed requests should follow framework-generated responses unless explicitly changed.
- **Proposed rule/recommendation:** Do not invent custom error formats; if custom domain errors are needed, define them consistently at the app level and document response shapes.

## 3. API and integration findings

### F-15: The frontend uses a configurable base URL but defaults to same-origin proxying

- **Category:** API configuration
- **Status:** VERIFIED
- **Evidence:** [frontend/src/App.tsx](frontend/src/App.tsx#L13-L16) defaults `VITE_API_BASE_URL` to an empty string and requests `/api/metrics`; [frontend/vite.config.ts](frontend/vite.config.ts#L9-L15) proxies `/api` to `http://backend:8000`.
- **Why it matters:** The app behaves differently under direct Vite and Docker Compose depending on environment configuration and proxy availability.
- **Proposed rule/recommendation:** Preserve `/api`-relative requests for the default path and keep any base URL override as an optional environment setting.

### F-16: CORS is permissive

- **Category:** Security/integration
- **Status:** VERIFIED
- **Evidence:** [backend/app/main.py](backend/app/main.py#L8-L13) allows all origins, methods, and headers.
- **Why it matters:** The permissive policy may be convenient for development but is a future security consideration for production.
- **Proposed rule/recommendation:** Do not tighten or broaden CORS casually; document environment-specific policy before changing it.

### F-17: Frontend and backend movement data contracts use `create_date` consistently

- **Category:** Shared contract
- **Status:** VERIFIED
- **Evidence:** [backend/app/routes.py](backend/app/routes.py#L20-L25) declares `create_date: date`; [backend/app/routes.py](backend/app/routes.py#L71-L91) constructs it with a Python `date`, and [backend/app/routes.py](backend/app/routes.py#L248-L255) returns `FinancialMovement` objects through `response_model=list[FinancialMovement]`. No Pydantic alias or response-serialization transformation is present in [backend/app/routes.py](backend/app/routes.py#L20-L25). [frontend/src/lib/financial-types.ts](frontend/src/lib/financial-types.ts#L5-L10) declares `create_date: string`, and [frontend/src/App.tsx](frontend/src/App.tsx#L13-L20) passes the fetched JSON directly to the frontend without field remapping. [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts#L36-L44) reads `m.create_date` directly.
- **Why it matters:** The exact date property names match, and the ISO date is handled as a frontend string before conversion to `Date`; changing one side without the other could break monthly grouping.
- **Proposed rule/recommendation:** Keep `create_date` consistent across Pydantic, JSON, and TypeScript. Do not introduce a `date` alias or frontend remapping unless the backend contract is intentionally changed and validated.

### F-18: Loading and no-data/error states are partially implemented

- **Category:** UI integration
- **Status:** VERIFIED
- **Evidence:** [frontend/src/App.tsx](frontend/src/App.tsx#L23-L40) tracks loading/error; dashboard cards and charts receive `loading` and show skeleton/no-data states in [frontend/src/components/dashboard/kpi-card.tsx](frontend/src/components/dashboard/kpi-card.tsx#L38-L61), [frontend/src/components/dashboard/income-outcome-chart.tsx](frontend/src/components/dashboard/income-outcome-chart.tsx#L50-L119), and [frontend/src/components/dashboard/profit-percent-chart.tsx](frontend/src/components/dashboard/profit-percent-chart.tsx#L43-L103).
- **Why it matters:** API failures and empty datasets need coordinated UI behavior.
- **Proposed rule/recommendation:** Preserve loading skeletons and explicit no-data/error branches when changing fetch or rendering behavior.

### F-19: Compose dependency ordering does not prove backend readiness

- **Category:** Integration risk
- **Status:** VERIFIED
- **Evidence:** [docker-compose.yml](docker-compose.yml#L11-L12) declares `depends_on: backend`, but there is no health check or wait-for-backend configuration in [docker-compose.yml](docker-compose.yml#L1-L22).
- **Why it matters:** Service startup order is not sufficient evidence that `/api/metrics` is ready immediately.
- **Proposed rule/recommendation:** Do not assume `depends_on` means readiness; add/coordinate health checks or retries if startup timing becomes an implementation requirement.

## 4. Testing findings

### F-20: Frontend testing uses Vitest beside source utilities

- **Category:** Testing organization
- **Status:** VERIFIED
- **Evidence:** [frontend/src/lib/financial-utils.test.ts](frontend/src/lib/financial-utils.test.ts#L1-L112) imports Vitest and tests utility functions. [frontend/package.json](frontend/package.json#L6-L13) declares Vitest run/watch/coverage scripts.
- **Why it matters:** Frontend tests currently establish a utility-focused pattern rather than component or end-to-end coverage.
- **Proposed rule/recommendation:** Place utility tests beside the module under `src/lib/` and extend Vitest coverage without inventing a separate runner.

### F-21: Frontend tests cover calculation and formatting edge cases

- **Category:** Test behavior
- **Status:** VERIFIED
- **Evidence:** [frontend/src/lib/financial-utils.test.ts](frontend/src/lib/financial-utils.test.ts#L29-L45) tests totals and profit, [frontend/src/lib/financial-utils.test.ts](frontend/src/lib/financial-utils.test.ts#L47-L62) tests zero income, [frontend/src/lib/financial-utils.test.ts](frontend/src/lib/financial-utils.test.ts#L64-L94) tests cross-year monthly aggregation, and [frontend/src/lib/financial-utils.test.ts](frontend/src/lib/financial-utils.test.ts#L96-L112) tests formatting.
- **Why it matters:** These are concrete areas with existing examples for new utility tests.
- **Proposed rule/recommendation:** Add table-style or focused assertions for calculation edge cases and preserve the existing `describe/it/expect` style.

### F-22: Backend tests use TestClient and cover routes directly

- **Category:** Testing organization
- **Status:** VERIFIED
- **Evidence:** [backend/tests/test_routes.py](backend/tests/test_routes.py#L1-L12) creates a FastAPI `TestClient`; [backend/tests/conftest.py](backend/tests/conftest.py#L1-L6) adds the backend root to `sys.path`.
- **Why it matters:** Backend tests exercise application routes in-process and need the import setup in `conftest.py`.
- **Proposed rule/recommendation:** Add route tests to `backend/tests/test_routes.py` and continue using `TestClient(app)` unless a separate test structure is introduced.

### F-23: Backend tests cover mock generation and several endpoint behaviors

- **Category:** Test coverage
- **Status:** VERIFIED
- **Evidence:** [backend/tests/test_routes.py](backend/tests/test_routes.py#L14-L31) tests mock generation and date filtering; [backend/tests/test_routes.py](backend/tests/test_routes.py#L33-L84) tests health and B2B/B2C and filter behavior; [backend/tests/test_routes.py](backend/tests/test_routes.py#L86-L151) tests facets, summaries, categories, comparisons, and alerts.
- **Why it matters:** Existing tests document endpoint status codes and response shapes; they are useful evidence for future changes.
- **Proposed rule/recommendation:** Add route tests for changed parameters and response fields, keeping assertions tied to status, shape, and filtering semantics.

### F-24: Test pass status and runtime behavior are unknown

- **Category:** Verification limitation
- **Status:** UNKNOWN
- **Evidence:** Test files and scripts exist, but no test command was executed. The repository cannot itself establish runtime pass/fail status.
- **Why it matters:** Future agents must not claim existing tests pass or describe live API behavior as verified.
- **Proposed rule/recommendation:** Record test execution separately, with the exact command and observed result, before claiming pass status.

### F-25: No frontend component or fetch integration tests were found in the repository inspection

- **Category:** Testing gaps
- **Status:** VERIFIED
- **Evidence:** The repository inspection found no frontend component or fetch integration test files. The only frontend test found is [frontend/src/lib/financial-utils.test.ts](frontend/src/lib/financial-utils.test.ts); no React Testing Library or browser-test dependency appears in [frontend/package.json](frontend/package.json#L15-L42). The backend tests do not start Vite or verify Compose networking.
- **Why it matters:** Within the inspected files, fetch state, chart rendering, proxy routing, and container startup lack direct integration coverage.
- **Proposed rule/recommendation:** Consider focused Vitest/component tests and explicit Compose or HTTP smoke tests only when the project chooses those tools.

## 5. Development and configuration findings

### F-26: Docker Compose is the documented local orchestration path

- **Category:** Development
- **Status:** VERIFIED
- **Evidence:** [README.md](README.md#L39-L50) documents `docker compose up --build`; [docker-compose.yml](docker-compose.yml#L1-L22) defines frontend and backend builds and ports.
- **Why it matters:** Docker Compose is the clearest repository-supported local workflow.
- **Proposed rule/recommendation:** Make Docker/Compose changes in `docker-compose.yml` and both Dockerfiles, keeping service names and ports synchronized.

### F-27: Python and frontend dependencies use separate package systems

- **Category:** Dependency management
- **Status:** VERIFIED
- **Evidence:** [backend/requirements.txt](backend/requirements.txt#L1-L6) lists Python packages; [frontend/package.json](frontend/package.json#L15-L42) and [frontend/package-lock.json](frontend/package-lock.json) manage npm dependencies.
- **Why it matters:** Changes should update the owning package system and lockfile appropriately.
- **Proposed rule/recommendation:** Use `requirements.txt` for backend dependencies and npm/package-lock files for frontend dependencies; do not mix dependency managers.

### F-28: Frontend scripts cover development, build, lint, preview, and test

- **Category:** Scripts
- **Status:** VERIFIED
- **Evidence:** [frontend/package.json](frontend/package.json#L6-L13) defines `dev`, `build`, `lint`, `preview`, `test`, `test:watch`, and `test:coverage`.
- **Why it matters:** These scripts are the repository's declared frontend command surface.
- **Proposed rule/recommendation:** Use existing scripts before adding wrappers or new equivalent commands.

### F-29: ESLint is the only visible frontend lint configuration

- **Category:** Linting/formatting
- **Status:** VERIFIED
- **Evidence:** [frontend/eslint.config.js](frontend/eslint.config.js#L1-L25) applies JavaScript, TypeScript, React Hooks, and React Refresh rules. No Prettier configuration was found.
- **Why it matters:** Formatting conventions are partly inconsistent across files and should not be invented as a repository rule.
- **Proposed rule/recommendation:** Preserve existing ESLint rules and nearby file style; do not introduce Prettier without an explicit project decision.

### F-30: Repository-specific agent guidance refers to directories that are absent

- **Category:** Agent instructions
- **Status:** VERIFIED
- **Evidence:** [AGENTS.md](AGENTS.md#L3-L13) instructs agents to inspect `.agents/rules`, `.agents/skills`, and `memory-bank`; repository search found these directories absent.
- **Why it matters:** The instruction is prospective, and no implemented repository rules or memory bank currently exist.
- **Proposed rule/recommendation:** Preserve [AGENTS.md](AGENTS.md) as repository guidance. This assignment's instruction to wait until Phase 3 before creating `.agents/rules` is a temporary workflow constraint, not a permanent engineering convention.

## 6. Risks, inconsistencies and missing conventions

- **RISK-01 - HTML title mismatch:** [README.md](README.md#L1) says "Financial Metrics Dashboard" while [frontend/index.html](frontend/index.html#L7) says `frontend`. Priority: MEDIUM.
- **RISK-02 - Hard-coded dashboard period:** [frontend/src/App.tsx](frontend/src/App.tsx#L49) displays `2024 - Full Year`, but the backend creates dates relative to the current date ([backend/app/routes.py](backend/app/routes.py#L65-L69), [backend/app/routes.py](backend/app/routes.py#L94-L104)). Priority: MEDIUM.
- **RISK-03 - `.env` destination ambiguity:** [README.md](README.md#L46) does not explicitly say whether `.env` belongs in the repository root or frontend directory; `frontend/.env.example` is the only example found. Priority: LOW/MEDIUM.
- **RISK-04 - Duplicate frontend/backend mock sources:** [frontend/src/lib/mock-data.ts](frontend/src/lib/mock-data.ts#L1-L5) exports static mock movements but is not imported, while [backend/app/routes.py](backend/app/routes.py#L94-L104) generates runtime mock movements. Priority: MEDIUM.
- **RISK-05 - Permissive CORS:** [backend/app/main.py](backend/app/main.py#L8-L13) allows every origin, method, and header. Priority: MEDIUM for production, LOW for the inspected development setup.
- **RISK-06 - Frontend has no component/fetch integration test evidence:** only a utility test file was found. Priority: MEDIUM.
- **RISK-07 - Backend test pass status unknown:** tests exist, but no execution evidence is recorded. Priority: HIGH for verification work.
- **RISK-08 - Formatting convention is not codified:** mixed semicolon and quote styles appear across source files, and no Prettier configuration was found. Priority: LOW.
- **RISK-09 - Compose readiness is not verified:** `depends_on` is static ordering only; no health check or wait mechanism exists. Priority: MEDIUM.
- **TEMPORARY WORKFLOW NOTE - Phase 3 gate:** Do not create `.agents/rules` or memory-bank files during this phase. [AGENTS.md](AGENTS.md#L3-L13) instructs agents to inspect those locations, but the assignment explicitly defers rule creation until a later phase.

## 7. Proposed AI coding rules

| Proposed rule ID | Proposed rule | Supporting finding IDs | Evidence | Priority | Confidence |
|---|---|---|---|---|---|
| R-01 | Preserve the `main.tsx` -> `App.tsx` entry chain and place dashboard feature components under `src/components/dashboard/`. | F-01, F-02 | [frontend/src/main.tsx](frontend/src/main.tsx#L1-L10); [frontend/src/App.tsx](frontend/src/App.tsx#L23-L70); [frontend/src/components/dashboard/dashboard-header.tsx](frontend/src/components/dashboard/dashboard-header.tsx#L1-L32) | HIGH | HIGH |
| R-02 | Keep `create_date` consistent across the Pydantic movement model, JSON response, and TypeScript type; do not add an alias or frontend remapping unless the contract intentionally changes. | F-03, F-17 | [backend/app/routes.py](backend/app/routes.py#L20-L25); [frontend/src/lib/financial-types.ts](frontend/src/lib/financial-types.ts#L5-L10); [frontend/src/App.tsx](frontend/src/App.tsx#L13-L20); [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts#L36-L44) | HIGH | HIGH |
| R-03 | Keep pure KPI, monthly aggregation, and formatting logic in `src/lib/financial-utils.ts`; test edge cases beside it. | F-07, F-20, F-21 | [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts#L21-L84); [frontend/src/lib/financial-utils.test.ts](frontend/src/lib/financial-utils.test.ts#L29-L112) | HIGH | HIGH |
| R-04 | Preserve local React hook state and the existing fetch/loading/error/finally pattern unless introducing a justified shared pattern. | F-04, F-05, F-18 | [frontend/src/App.tsx](frontend/src/App.tsx#L13-L40); [frontend/src/App.tsx](frontend/src/App.tsx#L23-L27) | MEDIUM | HIGH |
| R-05 | Use Tailwind utilities and existing CSS-variable theme tokens instead of introducing arbitrary duplicate colors. | F-06 | [frontend/src/index.css](frontend/src/index.css#L1-L115); [frontend/src/components/dashboard/kpi-card.tsx](frontend/src/components/dashboard/kpi-card.tsx#L13-L35) | MEDIUM | HIGH |
| R-06 | Keep FastAPI app construction in `main.py`, route definitions in `routes.py`, and typed Pydantic/query/response structures beside endpoints. | F-09, F-10, F-11 | [backend/app/main.py](backend/app/main.py#L1-L14); [backend/app/routes.py](backend/app/routes.py#L18-L54); [backend/app/routes.py](backend/app/routes.py#L243-L390) | HIGH | HIGH |
| R-07 | Keep mock data generation explicit and seeded; do not describe generated records as persisted or real. | F-13, F-08 | [backend/app/routes.py](backend/app/routes.py#L71-L104); [frontend/src/lib/mock-data.ts](frontend/src/lib/mock-data.ts#L1-L5) | HIGH | HIGH |
| R-08 | Preserve `/api` relative requests and the existing Vite proxy target unless an environment override is intentionally changed. | F-15, F-19 | [frontend/src/App.tsx](frontend/src/App.tsx#L13-L16); [frontend/vite.config.ts](frontend/vite.config.ts#L9-L15); [docker-compose.yml](docker-compose.yml#L11-L12) | HIGH | HIGH |
| R-09 | Add or change backend route tests with `TestClient` for endpoint status, filtering, and response shape. | F-22, F-23 | [backend/tests/test_routes.py](backend/tests/test_routes.py#L1-L151); [backend/tests/conftest.py](backend/tests/conftest.py#L1-L6) | HIGH | MEDIUM |
| R-10 | Do not claim test passes or runtime startup until commands are executed and observed. | F-24, F-25 | Existing test files and scripts; no runtime execution evidence. | HIGH | HIGH |
| R-11 | Keep npm dependencies and scripts in the frontend package files and Python dependencies in `requirements.txt`. | F-27, F-28 | [frontend/package.json](frontend/package.json#L6-L42); [backend/requirements.txt](backend/requirements.txt#L1-L6) | MEDIUM | HIGH |
| R-12 | Preserve Docker Compose service names and synchronize Compose ports with Dockerfile exposure/commands. | F-26, F-19 | [docker-compose.yml](docker-compose.yml#L1-L22); [frontend/Dockerfile](frontend/Dockerfile#L10-L12); [backend/Dockerfile](backend/Dockerfile#L10-L12) | HIGH | HIGH |
