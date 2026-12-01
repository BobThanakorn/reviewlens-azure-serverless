# ReviewLens: Serverless Data & AI Pipeline on Azure

[![CI](https://github.com/BobThanakorn/reviewlens-azure-serverless/actions/workflows/ci.yml/badge.svg)](https://github.com/BobThanakorn/reviewlens-azure-serverless/actions/workflows/ci.yml)

Every day it ingests Thai restaurant reviews, uses an LLM to label each one (sentiment, topic, one-line summary), and shows the results on a dashboard. Fully serverless, built with Terraform, deployed by GitHub Actions. No keys or connection strings anywhere.

<p align="center">
  <img src="docs/images/architecture.svg" alt="ReviewLens architecture: Azure Functions, Storage, Event Grid, Azure OpenAI, Application Insights, with a GitHub Actions OIDC deploy path" width="100%" />
</p>

## How it works

1. **Ingest:** a daily timer (or a backfill call) copies the next 50 reviews into Blob Storage.
2. **Event:** Event Grid turns each new file into a queue message.
3. **Enrich:** a Function classifies each review with Azure OpenAI, validates the JSON and saves it. Failures retry, then go to a poison queue with an alert.
4. **Serve:** a read-only API feeds a static Chart.js dashboard.

## Results

- **500** reviews processed, none lost.
- **77.4%** agreement with star ratings. Most misses are positive vs neutral ([analysis](docs/evaluation.md#analysis)).
- **Zero secrets:** every service signs in with Entra ID; shared keys are disabled.
- **Zero idle cost:** Flex Consumption scales to zero; the model is billed per token.
- **21 real incidents** fixed and written up in the [runbook](docs/runbook.md).

## Tech stack

| Area | Used |
|---|---|
| Compute | Azure Functions (Flex Consumption, Python 3.12) |
| AI | Azure OpenAI `gpt-5-nano` |
| Data | Blob Storage, Storage Queue, Event Grid |
| Security | Managed identities, Entra ID RBAC, GitHub OIDC |
| IaC and CI/CD | Terraform, GitHub Actions |
| Monitoring | Application Insights, Log Analytics, alerts |
| Quality | pytest (95% coverage), ruff, tflint, checkov |

## Run it locally

No Azure account needed; the dashboard runs on mock data.

```powershell
python scripts/tasks.py init   # create .venv and install dependencies
python scripts/tasks.py test   # run tests
python scripts/tasks.py dev    # open the dashboard locally
```

To deploy to your own subscription, see [`docs/deployment.md`](docs/deployment.md).

## Docs

| Topic | Link |
|---|---|
| Architecture and identities | [`docs/architecture.md`](docs/architecture.md) |
| Design decisions | [`docs/adr`](docs/adr) |
| Evaluation | [`docs/evaluation.md`](docs/evaluation.md) |
| Cost and teardown | [`docs/cost.md`](docs/cost.md) |
| Troubleshooting | [`docs/runbook.md`](docs/runbook.md) |

## Limitations

- One environment (dev) only.
- The API is public and read-only by design ([ADR 005](docs/adr/005-anonymous-read-api.md)).
- No private networking; access is protected by Entra ID and RBAC.
- Stats are computed per request, fine for hundreds of rows, not millions.

## License

Code: MIT (see `LICENSE`). Data: [Wongnai Reviews](https://huggingface.co/datasets/Wongnai/wongnai_reviews), LGPL-3.0, not redistributed except a 20-row test sample.
