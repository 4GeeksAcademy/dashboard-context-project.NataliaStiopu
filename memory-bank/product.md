# Product Memory

## Status legend

- **VERIFIED:** supported by repository documentation or source.
- **INFERRED:** reasonable from multiple observations, but not explicitly documented.
- **UNKNOWN:** not established by inspected evidence.

## Purpose

**VERIFIED:** The project is a financial metrics dashboard with a React and TypeScript frontend and a FastAPI backend ([README.md](../README.md#L18)). Its implemented purpose is to visualize financial movements through KPIs and charts ([frontend/src/App.tsx](../frontend/src/App.tsx#L23-L70)).

**UNKNOWN:** The repository does not document a specific intended user, such as a named role or organization, or a specific business problem beyond generic financial metric visualization.

## Main implemented dashboard features

**VERIFIED:** The frontend renders:

- A dashboard header and period label.
- Total income, total outcome, profit, and profit margin KPI cards.
- An income-versus-outcome monthly chart.
- A monthly profit-margin chart.

Evidence: [frontend/src/App.tsx](../frontend/src/App.tsx#L46-L66), [frontend/src/components/dashboard/kpi-row.tsx](../frontend/src/components/dashboard/kpi-row.tsx), and [frontend/src/components/dashboard/income-outcome-chart.tsx](../frontend/src/components/dashboard/income-outcome-chart.tsx).

## Financial data

**VERIFIED:** Backend movements contain `create_date`, `amount`, `operation_type`, `category`, and `business_type` ([backend/app/routes.py](../backend/app/routes.py#L20-L25)).

**VERIFIED:** Operation types are income and outcome. Categories include sales, suppliers, operational, administrative, and others. Business types are B2B and B2C ([backend/app/routes.py](../backend/app/routes.py#L9-L16)).

**VERIFIED:** The data is generated mock data in memory. No database connection or database integration is present in the inspected backend application code and requirements ([backend/app/routes.py](../backend/app/routes.py#L71-L104), [backend/requirements.txt](../backend/requirements.txt)).

## Known limitations

- **VERIFIED:** The dashboard period is hard-coded to `2024 - Full Year` while backend mock dates are generated relative to the current date ([frontend/src/App.tsx](../frontend/src/App.tsx#L49), [backend/app/routes.py](../backend/app/routes.py#L65-L69), [backend/app/routes.py](../backend/app/routes.py#L94-L104)).
- **VERIFIED:** The README and HTML title differ: README is "Financial Metrics Dashboard" while the HTML title is `frontend` ([README.md](../README.md#L1), [frontend/index.html](../frontend/index.html#L7)).
- **VERIFIED:** The README's `.env.example` destination directory is ambiguous ([README.md](../README.md#L46)).
- **UNKNOWN:** Production deployment, real financial data integration, persistence, authentication, and UI exposure of every backend endpoint are not established.
