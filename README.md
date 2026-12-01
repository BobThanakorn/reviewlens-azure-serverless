# ReviewLens: Serverless Data & AI Pipeline on Azure

Reads Thai restaurant reviews every day, classifies each one with an LLM (sentiment, topic, one-line summary), and shows the results on a dashboard. Fully serverless, provisioned with Terraform and deployed through GitHub Actions with OIDC, so there are no keys or connection strings anywhere.

[![CI](https://github.com/BobThanakorn/reviewlens-azure-serverless/actions/workflows/ci.yml/badge.svg)](https://github.com/BobThanakorn/reviewlens-azure-serverless/actions/workflows/ci.yml)

<p>
  <img src="https://skillicons.dev/icons?i=azure,terraform,python,githubactions,powershell,js,html,css,git" alt="Azure, Terraform, Python, GitHub Actions, PowerShell, JavaScript, HTML, CSS, Git" />
</p>

## What it does

- **Ingests** a chunk of reviews on a daily timer, or a 10-day backfill on demand.
- **Classifies** every review with Azure OpenAI and validates the model's JSON before saving it.
- **Serves** daily, per-topic and accuracy statistics through a read-only API to a static dashboard.

## Key results

- **500** reviews ingested and classified in a 10-day backfill, none lost.
- **77.4%** agreement with star ratings (387/500). Most disagreements are positive vs neutral, where the star rating itself is often the noisy side ([analysis](docs/evaluation.md#analysis)).
- **0 secrets and nothing that bills while idle:** storage accounts have shared-key access disabled, every service authenticates with Entra ID, and Flex Consumption scales to zero.
- **21 real incidents** found and fixed during the build, written up in the [runbook](docs/runbook.md).

## Tech stack

<p>
  <img src="https://img.shields.io/badge/Azure_OpenAI-gpt--5--nano-412991" alt="Azure OpenAI gpt-5-nano" />
  <img src="https://img.shields.io/badge/Chart.js-4.6-FF6384?logo=chartdotjs&logoColor=white" alt="Chart.js 4.6" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white" alt="pytest" />
  <img src="https://img.shields.io/badge/Ruff-D7FF64?logo=ruff&logoColor=black" alt="Ruff" />
  <img src="https://img.shields.io/badge/Terraform-%E2%89%A5%201.10-7B42BC?logo=terraform&logoColor=white" alt="Terraform 1.10 or newer" />
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" alt="Python 3.12" />
</p>

| Layer | Technology |
|---|---|
| Compute | Azure Functions on Flex Consumption (Python 3.12), two apps: `func-pipeline` and a read-only `func-api` |
| AI | Azure OpenAI `gpt-5-nano` through the `openai` SDK; Azure AI Language as an alternative provider |
| Storage and messaging | Blob Storage (`raw/` and `processed/`), Storage Queue, Event Grid |
| Identity | Managed identities (user-assigned for the Function Apps), Entra ID RBAC with `azure-identity`, no keys |
| Infrastructure as Code | Terraform with the `azurerm` provider (5.15.0), remote state in Azure Storage |
| CI/CD | GitHub Actions with OIDC federated credentials |
| Monitoring | Application Insights, Log Analytics, Azure Monitor alerts and workbook |
| Frontend | Plain HTML, CSS and JavaScript with Chart.js (pinned, SRI), hosted as a storage static website |
| Quality | pytest with an 80% coverage gate (95% today), ruff, tflint, checkov, pre-commit |
| Scripting | Python helper scripts (`scripts/`), PowerShell on Windows 11 |

## Architecture

```mermaid
flowchart LR
  SRC[(source chunks)] -->|timer / backfill| ING[func-pipeline<br/>ingest]
  ING --> RAW[(Blob: raw/)]
  RAW -->|BlobCreated| EG{{Event Grid}}
  EG -->|managed identity| Q[[Storage queue]]
  Q --> ENR[func-pipeline<br/>enrich]
  ENR <-->|classify| AOAI[Azure OpenAI<br/>gpt-5-nano]
  ENR --> PROC[(Blob: processed/)]
  Q -. 3 failures .-> PQ[[poison queue + alert]]
  PROC --> API[func-api<br/>read-only]
  API --> WEB[Dashboard<br/>static website]
```

1. **Ingest:** a timer at 01:00 UTC (08:00 Bangkok) copies the next 50-review chunk into `raw/dt=<date>/`. `POST /api/ops/backfill` does the same for N days. The cursor is a state blob updated with an ETag condition, so concurrent runs cannot double-ingest.
2. **Event:** Event Grid turns each new raw blob into a queue message, delivered with the topic's managed identity.
3. **Enrich:** the queue trigger classifies every review, validates the JSON, re-asks once on invalid output, retries 429s with backoff, and writes `processed/`. Already-processed chunks are skipped, so redelivery is safe. Three failures send the message to the poison queue and fire an alert.
4. **Serve:** a separate, read-only Function App exposes `stats/daily`, `stats/topics`, `stats/accuracy` and `reviews`; the static dashboard calls it.

More detail: [`docs/architecture.md`](docs/architecture.md) and the ADRs in [`docs/adr`](docs/adr).

## Skills demonstrated

| Skill | Where to look |
|---|---|
| Infrastructure as Code (modules, remote state) | [`terraform/modules`](terraform/modules), [`terraform/envs/dev`](terraform/envs/dev) |
| Serverless, event-driven design | [`src/pipeline`](src/pipeline), [ADR 001](docs/adr/001-serverless.md) |
| Identity and least privilege | [`envs/dev/main.tf`](terraform/envs/dev/main.tf), [ADR 006](docs/adr/006-split-function-apps-by-privilege.md) |
| CI/CD with GitHub Actions and OIDC | [`.github/workflows`](.github/workflows), [ADR 004](docs/adr/004-github-oidc-managed-identity.md) |
| LLM integration (validation, retries, cost control) | [`src/common/classifier.py`](src/common/classifier.py), [ADR 000](docs/adr/000-ai-provider.md) |
| Monitoring and alerting | [`modules/monitoring`](terraform/modules/monitoring) |
| Testing and quality gates | [`tests`](tests), [`ci.yml`](.github/workflows/ci.yml) |
| Troubleshooting | [`docs/runbook.md`](docs/runbook.md) (21 incidents from this build) |
| Evaluating an AI component | [`docs/evaluation.md`](docs/evaluation.md), [`scripts/evaluate.py`](scripts/evaluate.py) |

## Try it locally

No Azure account needed. This runs the dashboard against the real API code with mock data.

```powershell
python scripts/tasks.py init     # .venv, dependencies
python scripts/tasks.py test     # pytest with the 80% coverage gate
python scripts/tasks.py dev      # dashboard at http://127.0.0.1:PORT
```

To deploy it to your own subscription, follow [`docs/deployment.md`](docs/deployment.md).

## Cost and teardown

Nothing runs when idle: Flex Consumption scales to zero and the model is billed per token. Drivers, real token usage and official pricing links are in [`docs/cost.md`](docs/cost.md) (no invented prices). Teardown is manual on purpose, see [`docs/deployment.md`](docs/deployment.md#teardown).

## Limitations and trade-offs

- **One environment (dev).** Multi-environment is not built yet; see next steps.
- **The API is anonymous and read-only.** The data is public and the trade-off is recorded in [ADR 005](docs/adr/005-anonymous-read-api.md).
- **No private networking.** Storage and Functions use public endpoints protected by Entra ID and RBAC, not a VNet or private endpoints.
- **No database.** Statistics are aggregated in Python at request time, which is fine for hundreds of rows but not millions ([ADR 003](docs/adr/003-blob-jsonl-datalake.md)).
- **Accuracy is measured against star ratings,** which are themselves noisy. Read 77.4% as agreement, not as ground truth.

## Dataset credit and license

Reviews come from the [Wongnai Reviews dataset](https://huggingface.co/datasets/Wongnai/wongnai_reviews) (`Wongnai/wongnai_reviews`), licensed under **LGPL-3.0**. This repository does not redistribute the dataset, apart from a 20-row sample in `sample-data/sample.jsonl` used by the tests. The project code is MIT licensed (see `LICENSE`).

## Production next steps

- **Multiple environments** (dev/staging/prod) with separate state, resource groups, GitHub Environments and approval gates.
- **Private networking** (VNet integration, private endpoints) and **Key Vault with customer-managed keys**.
- **PII masking before the LLM** (names, phone numbers in review text).
- **Durable Functions** for large files instead of one queue message per chunk.
- **Entra auth on the API, behind Front Door with WAF,** instead of an anonymous read API.
- **SQL or Fabric analytics layer** on top of `processed/` for ad-hoc queries.
