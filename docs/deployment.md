# Deploy ReviewLens to your own Azure subscription

This guide takes you from a fresh clone to a running dev environment. If you only want to look around, `python scripts/tasks.py dev` runs the dashboard on mock data with no Azure account (see the README).

## Prerequisites

- An Azure subscription where you can create resources and role assignments (this project was built on Azure for Students).
- Azure CLI, Terraform >= 1.10, Python 3.12 and Git. Commands below are PowerShell.
- A GitHub repository if you want the CI/CD part ([`github-setup.md`](github-setup.md)).

A new subscription may need resource providers registered first: `Microsoft.Web`, `Microsoft.EventGrid`, `Microsoft.OperationalInsights`, `microsoft.insights`, `Microsoft.AlertsManagement` (see [runbook incident 11](runbook.md)).

## Steps

```powershell
python scripts/tasks.py init            # .venv, dependencies, terraform init -backend=false
python scripts/tasks.py test            # pytest with the 80% coverage gate

az login
# 1. bootstrap (state account, dev resource group, GitHub OIDC identities)
copy terraform\bootstrap\terraform.tfvars.example terraform\bootstrap\terraform.tfvars   # edit
terraform -chdir=terraform/bootstrap init; terraform -chdir=terraform/bootstrap apply
# 2. dev environment
copy terraform\envs\dev\terraform.tfvars.example terraform\envs\dev\terraform.tfvars     # edit
copy terraform\envs\dev\backend.hcl.example terraform\envs\dev\backend.hcl               # from bootstrap outputs
terraform -chdir=terraform/envs/dev init "-backend-config=backend.hcl"
python scripts/tasks.py deploy          # terraform apply, then publish both Function Apps
$env:REVIEWLENS_DATA_ACCOUNT_URL = terraform -chdir=terraform/envs/dev output -raw data_blob_url
python scripts/tasks.py bootstrap-data
python scripts/tasks.py backfill --days 1   # canary first
python scripts/tasks.py smoke-test
python scripts/tasks.py evaluate
```

Read the `terraform plan` output before each `apply`.

## Teardown

Teardown is deliberately manual: `python scripts/tasks.py destroy` only prints the steps. Run `terraform -chdir=terraform/envs/dev destroy` yourself, or the `destroy` workflow with `confirm=destroy`. Destroy `terraform/bootstrap` last.
