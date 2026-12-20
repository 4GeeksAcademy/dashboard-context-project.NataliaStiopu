# Frontend Engineering Rules

These rules are derived from the inspected React and TypeScript implementation. Status labels distinguish observed conventions from hypotheses.

## Component organization

- **VERIFIED:** [frontend/src/main.tsx](../../frontend/src/main.tsx#L1-L10) contains framework bootstrapping and mounts `App.tsx`; application behavior is not implemented in the entry module.
- **VERIFIED:** [frontend/src/App.tsx](../../frontend/src/App.tsx#L23-L70) owns the main dashboard composition and top-level state. Dashboard components are under [frontend/src/components/dashboard/](../../frontend/src/components/dashboard/) and reusable UI primitives are under [frontend/src/components/ui/](../../frontend/src/components/ui/).
- **VERIFIED:** Header, KPI, card, and chart responsibilities are currently separated into individual components.
- **RULE:** Keep framework bootstrapping in `main.tsx`, preserve `App.tsx` as the dashboard/root-state owner, place dashboard components under `src/components/dashboard/`, and place reusable UI primitives under `src/components/ui/`.
- **RULE:** Preserve separation between header, KPI, card, and chart responsibilities rather than combining unrelated dashboard behavior.

## React and TypeScript conventions

- **VERIFIED:** The repository uses React function components and hooks. [frontend/src/App.tsx](../../frontend/src/App.tsx#L23-L40) uses `useState` and `useEffect` for the current dashboard screen.
- **VERIFIED:** No global state or server-state library is established in the inspected repository.
- **VERIFIED:** [frontend/src/lib/financial-types.ts](../../frontend/src/lib/financial-types.ts#L1-L24) uses TypeScript unions and interfaces for movement values, KPI values, and chart points.
- **VERIFIED:** The current source uses explicit type imports for type-only dependencies, as shown in [frontend/src/App.tsx](../../frontend/src/App.tsx#L6-L11).
- **RULE:** Keep shared financial shapes in `financial-types.ts` and use explicit type imports where only types are needed.
- **INFERRED:** A global store is not necessary for state limited to one screen; add one only if multiple areas establish a real shared-state need.

## State, fetching, loading, and errors

- **VERIFIED:** [frontend/src/App.tsx](../../frontend/src/App.tsx#L13-L20) constructs the request URL, checks `response.ok`, and parses JSON.
- **VERIFIED:** [frontend/src/App.tsx](../../frontend/src/App.tsx#L23-L40) currently maintains explicit loading, error, and success state transitions and passes loading state to dashboard cards and charts.
- **VERIFIED:** The current fetch failure path uses a generic error message.
- **RULE:** Preserve the existing fetch pattern and explicit loading/error/success state transitions unless a project-wide data-fetching or error strategy is intentionally adopted.
- **RULE:** Preserve existing skeleton and no-data branches in dashboard cards and charts.

## Styling

- **VERIFIED:** The repository uses Tailwind utility classes and CSS variables in [frontend/src/index.css](../../frontend/src/index.css#L1-L115).
- **VERIFIED:** Existing semantic variables include `--background`, `--foreground`, `--card`, `--chart-*`, and income/outcome/profit badge variables.
- **VERIFIED:** ESLint configuration is present in [frontend/eslint.config.js](../../frontend/eslint.config.js#L1-L25), and no Prettier configuration was found.
- **RULE:** Reuse the existing Tailwind utilities and semantic CSS variables before introducing new styling values.
- **RULE:** Do not introduce a second styling system or arbitrary palette for a small change.
- **RULE:** Follow nearby file style and the existing ESLint configuration.

## Utilities and tests

- **VERIFIED:** Pure financial calculations and formatters are implemented in [frontend/src/lib/financial-utils.ts](../../frontend/src/lib/financial-utils.ts#L21-L84).
- **VERIFIED:** Vitest utility tests are located beside the financial utility module in [frontend/src/lib/financial-utils.test.ts](../../frontend/src/lib/financial-utils.test.ts#L1-L112) and use `describe`, `it`, and `expect`.
- **VERIFIED:** The repository inspection found no frontend component or fetch integration test files.
- **VERIFIED:** [frontend/src/lib/mock-data.ts](../../frontend/src/lib/mock-data.ts#L1-L5) exports a frontend mock dataset, but it is not imported or referenced by the current application; [frontend/src/App.tsx](../../frontend/src/App.tsx#L13-L16) fetches `/api/metrics`.
- **RULE:** Keep pure financial calculations and formatters in `financial-utils.ts`.
- **RULE:** Add future utility tests beside the module under `frontend/src/lib/` and reuse the existing Vitest `describe`, `it`, and `expect` style.
- **RULE:** Do not claim frontend component or fetch integration coverage beyond the repository-inspection finding.
- **RULE:** Do not treat `mock-data.ts` as the active data source unless it is intentionally adopted; do not silently mix frontend and backend mock sources.

## Primary evidence

- Findings: F-01 through F-08 and F-18, F-20, F-21, F-25, F-29.
