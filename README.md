# error-budget-api

A small REST API that computes SRE error budgets and the yearly cost of risks.

| Route | Purpose |
|---|---|
| `POST /error-budget` | Allowed downtime, in minutes, for an SLO and a period |
| `POST /risks/assess` | Bad minutes per year for a list of risks, compared with the yearly budget |
| `GET /healthz`, `GET /readyz` | Health probes |

Built with Python and FastAPI.
