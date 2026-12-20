# Backend Engineering Rules

These rules describe the existing FastAPI implementation. They are not a proposal for a new backend architecture.

## Application organization

- **VERIFIED:** The FastAPI application is created and configured in [backend/app/main.py](../../backend/app/main.py#L1-L14), where global middleware and router registration are handled.
- **VERIFIED:** Endpoint definitions and endpoint-owned Pydantic models are located in [backend/app/routes.py](../../backend/app/routes.py#L18-L54).
- **VERIFIED:** The existing route module defines one `APIRouter` and is included by `main.py`.
- **RULE:** Keep new endpoint definitions and endpoint-owned Pydantic models in `routes.py`, and keep app construction plus global middleware in `main.py`.
- **RULE:** Continue using one `APIRouter` for the existing route module unless a documented refactor intentionally introduces another organization.

## Routes, models, and validation

- **VERIFIED:** Existing routes use `@router.get(...)` with direct Pydantic `response_model` values, as in [backend/app/routes.py](../../backend/app/routes.py#L243-L255).
- **VERIFIED:** Existing financial constraints use `Literal` types for operation, category, business, and grouping values in [backend/app/routes.py](../../backend/app/routes.py#L9-L16).
- **VERIFIED:** Existing route parameters use FastAPI `Query` declarations in [backend/app/routes.py](../../backend/app/routes.py#L248-L390).
- **RULE:** Reuse the existing `Literal` types and Pydantic models; extend them instead of accepting untyped dictionaries.
- **RULE:** Use FastAPI `Query` declarations for query parameters and constraints, and preserve response models for typed JSON output.

## Business logic

- **VERIFIED:** Route handlers currently delegate filtering, summarization, net calculation, category ranking, comparison, and alert logic to module-level helpers in [backend/app/routes.py](../../backend/app/routes.py#L107-L216).
- **RULE:** Keep route handlers thin enough to call module-level helpers for these concerns.
- **INFERRED:** Logic should move to separate modules only when it becomes too large or reusable outside routes. Do not create a repository, service, or domain layer solely to match a presumed framework pattern.

## Mock data

- **VERIFIED:** In-memory mock movements are generated with Python `random` and `date` logic in [backend/app/routes.py](../../backend/app/routes.py#L71-L104).
- **VERIFIED:** Existing endpoint implementations call `generate_mock_movements(seed=42)` in [backend/app/routes.py](../../backend/app/routes.py#L248-L390).
- **RULE:** Preserve deterministic seeded behavior by calling `generate_mock_movements(seed=42)` in endpoint implementations unless a documented change requires otherwise.
- **VERIFIED:** The generated data is mock or generated data, not evidence of a database or real financial data integration.
- **UNKNOWN:** No production persistence or real data-access implementation is established.

## Error handling

- **VERIFIED:** The backend has no custom exception handlers in [backend/app/main.py](../../backend/app/main.py#L1-L14).
- **RULE:** Preserve FastAPI's default HTTP/query validation behavior unless a project-wide custom error policy is intentionally adopted.
- **RULE:** Do not invent custom response formats or error codes for a local change.

## Primary evidence

- Findings: F-09 through F-14.
