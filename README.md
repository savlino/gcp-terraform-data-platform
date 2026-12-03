# GCP Terraform Data Platform

A small, production-style data platform on Google Cloud: public network-performance data is ingested into
BigQuery by a containerized Python job, and all infrastructure is provisioned with Terraform and promoted
through **DEV → TEST → PROD** by GitLab CI/CD with keyless authentication and policy-checked plans.

[![pipeline](https://gitlab.com/savlino/gcp-terraform-data-platform/badges/main/pipeline.svg)](https://gitlab.com/savlino/gcp-terraform-data-platform/-/pipelines)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-BigQuery_%7C_Cloud_Run_%7C_GCS-4285F4?logo=googlecloud&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-WIF_keyless-FC6D26?logo=gitlab&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)

> **Source of truth:** [gitlab.com/savlino/gcp-terraform-data-platform](https://gitlab.com/savlino/gcp-terraform-data-platform)
> (CI/CD runs there). This GitHub repository is a read-only mirror of `main`.
>
> **Status (`2026-12-03`):** all three environments were deployed and run end to end. PROD was destroyed on
> `2026-12-02` and TEST on `2026-12-03`; DEV is kept hibernated (schedule paused) for demonstrations.
> Full teardown is planned for early January 2027.

---

## At a glance

| | |
| --- | --- |
| **Data** | [Speedtest by Ookla Open Data](https://github.com/teamookla/ookla-open-data): quarterly Parquet tiles from public AWS S3, filtered to an Iberian bounding box |
| **Pipeline** | Cloud Run Job (Python): incremental S3 → GCS raw → BigQuery staging → data-quality gate → curated table → weighted quarterly mart; summary to Telegram |
| **Infrastructure** | Terraform: 6 modules, one ops/bootstrap project and three identical environment projects with separate state |
| **Delivery** | GitLab CI: lint, unit, Terraform and SQL tests, plan + policy for every environment, image guards, gated manual promotion |
| **Security** | Workload Identity Federation (no service-account keys), separate plan/apply identities per environment, least-privilege runtime SA, secrets never in Terraform state |
| **Safety** | Plan policy P0–P14 (e.g. no cross-project changes, no unreviewed deletes, protected PROD), environment-pinned wrapper for local Terraform, two [incident write-ups](docs/incidents/) |
| **Cost** | Billing reports show €0.00 net after savings; see [cost](#cost) for the usage breakdown |

---

## Architecture

```mermaid
flowchart LR
    GL(["GitLab CI"]) -- "ID token" --> WIF
    subgraph OPS["GCP ops project"]
        direction TB
        WIF["Workload Identity<br/>Federation"]
        STATE[("Terraform state")]
        AR[("Artifact Registry<br/>immutable tags")]
    end
    WIF -- "terraform plan / apply" --> ENV
    S3[("AWS S3 us-west-2<br/>Ookla Open Data")]
    subgraph ENV["GCP project per environment: dev / test / prod · europe-southwest1"]
        direction LR
        SCH["Cloud Scheduler<br/>weekly"] --> JOB["Cloud Run Job<br/>sync + build"]
        JOB -- "1 new / changed files" --> RAW[("GCS raw")]
        RAW -- "2 load" --> STG[["BigQuery staging"]]
        STG --> DQ{"3 data-quality<br/>gate"}
        DQ -- "pass" --> TILES[("ookla_tiles")] --> MART[("weighted<br/>quarterly mart")]
        DQ --> LOG[("load_log")]
        SM["Secret Manager"] -.-> JOB
    end
    S3 -- "HTTPS" --> JOB
    AR -. "image" .-> JOB
    JOB -. "summary" .-> TG(["Telegram"])
```

More detail: [architecture](docs/architecture.md), [data quality rules](docs/data-quality.md),
[source schema and its 2026-Q2 drift](docs/source-schema.md).

## Delivery pipeline

```mermaid
flowchart LR
    subgraph MR["Merge request"]
        L["lint<br/>fmt · validate · tflint · ruff"] --> T["test<br/>unit · terraform test · test:sql"]
        T --> P["plan<br/>dev · test · prod"] --> PO["policy<br/>check_plan.py P0–P13"]
    end
    subgraph MAIN["main (protected)"]
        IC["image:check<br/>tag exists"] --> AD["apply:dev<br/>manual"] --> VD["verify:dev<br/>regression run"]
        VD --> AT["apply:test<br/>manual"] --> AP["apply:prod<br/>manual"]
    end
    PO -- "merge" --> IC
```

- **Keyless CI:** GitLab ID tokens are exchanged through WIF. Plan identities are usable from any pipeline of the
  project; apply identities only from protected refs.
- **Policy before apply:** every environment plan is checked by [`scripts/check_plan.py`](scripts/check_plan.py)
  (rules in [security](docs/security.md#plan-policy-checks)). Stateful deletions and applicable protection
  relaxations require reviewed addresses in `infra/<env>.allow-destroy`; stale entries fail the pipeline.
  P14 additionally checks local destroy plans.
- **One artifact, promoted:** the image tag is the last commit that changed the image inputs; CI checks it in lint
  and before every apply.

## What it looks like

| Promotion is gated | A broken SQL change cannot be merged |
| --- | --- |
| ![apply:prod stays blocked until apply:test has run](docs/screenshots/apply-prod-blocked.png) | ![Failing SQL test blocks the merge request](docs/screenshots/mr-sql-test-failure.png) |

| Ingestion runs in PROD | Curated mart in BigQuery |
| --- | --- |
| ![Cloud Run job executions in PROD](docs/screenshots/01_job-executions.png) | ![Query against the PROD mart](docs/screenshots/02_prod-mart-query.png) |

All evidence screenshots are indexed in [docs/screenshots](docs/screenshots/README.md).

## Engineering highlights

- **Incremental and idempotent ingestion.** Two watermarks: the source ETag stored on the GCS object decides what
  to transfer; `load_log` decides what to rebuild. Past quarters re-aggregated by the provider are reloaded
  automatically. → [app](app/README.md), [build](app/BUILD.md)
- **Source schema drift handled.** Latency columns changed from INT32 to DOUBLE in 2026-Q2. Files are loaded with
  per-file schema detection, validated against a source contract and cast explicitly to one target schema.
  → [source schema](docs/source-schema.md)
- **Correct aggregation.** Mart averages are weighted by test counts; latency outliers are excluded only from
  latency averages, never from counts or speeds. Covered by SQL tests on synthetic BigQuery tables.
  → [testing](docs/testing.md)
- **Environment isolation.** Separate projects, state prefixes and CI identities per environment instead of
  Terraform workspaces; local Terraform runs only through [`scripts/tf.ps1`](scripts/tf.ps1), which pins
  backend, variables and project and runs the policy before apply. Prefixes do not isolate access to the
  shared state bucket.
- **Learning from failures.** A cross-environment plan once deleted DEV; the write-up shows why each barrier
  failed and which controls were added (project rule P12, protection rule P13, address-specific allowances).
  → [incidents](docs/incidents/), [lessons learned](docs/lessons-learned.md)

## Repository layout

```text
bootstrap/        ops project: state bucket, WIF, CI service accounts, shared Artifact Registry, budget
infra/            one root module, applied per environment (env/<env>.tfvars + env/<env>.gcs.tfbackend)
modules/          network · storage · bigquery · iam · secrets · ingest_job
app/              Python ingestion application, Dockerfile, unit and SQL tests
schemas/          BigQuery schemas and the source contract shared by Terraform and the app
scripts/          check_plan.py (plan policy), check_image_tag.py, check_bootstrap_plan.py, tf.ps1 wrapper
docs/             architecture, security, runbook, testing, data quality, cost, incidents, screenshots
.gitlab-ci.yml    lint → test → plan → policy → apply → verify → promote
```

## Environments

| Environment | Status | Raw retention in configuration | Scheduler in configuration |
| --- | --- | --- | --- |
| DEV | Hibernated for demonstrations | 30 days | Paused |
| TEST | Destroyed on `2026-12-03` | 30 days in configuration | Paused |
| PROD | Destroyed on `2026-12-02` | No expiration; deletion protection on | Paused |

Configuration differs only through `infra/env/<env>.tfvars`. Data region `europe-southwest1`; Cloud Scheduler
runs in `europe-west1`.

## Security

Details: [docs/security.md](docs/security.md).

- GitLab authenticates to Google Cloud with WIF, without service-account keys.
- Per environment: a plan identity and an apply identity usable only from protected refs. Plan identities
  have shared state-bucket write access; see [security](docs/security.md#gitlab-wif-and-ci-role-catalogue).
- The runtime service account can read and write its raw bucket and dataset, and read its alert secret.
- Terraform creates the secret container; the secret value is added by hand and never appears in state.
- Human access (impersonation, IAP) is granted only in DEV and TEST; direct data access in PROD is break-glass
  by the project owner.

## Testing

Details and coverage boundaries: [docs/testing.md](docs/testing.md).

| Level | Tool |
| --- | --- |
| Style and syntax | `terraform fmt` / `validate`, TFLint, Ruff |
| Terraform modules | `terraform test` with mocked providers |
| Plan policy | `check_plan.py` on every environment plan, plus its own unit tests |
| Application | pytest unit tests (no network, no GCP) |
| SQL | `test:sql`: production SQL files run on synthetic BigQuery tables in DEV (both schema eras, NULLs, outliers) |
| After deploy | `verify:dev`: forced rebuild of one quarter per schema era; `apply:test` depends on it |

## Cost

Billing report for the whole project (90-day view, `2026-12-03`):

| By service | Usage | | By project | Usage |
| --- | --- | --- | --- | --- |
| Cloud Storage | €0.47 | | dep-2610-dev | €0.28 |
| Cloud Run | €0.15 | | dep-2610-test | €0.18 |
| Artifact Registry | €0.01 | | dep-2610-prod | €0.18 |
| Others (BigQuery, Logging, Secret Manager, Networking) | €0.00 | | dep-2610-ops | €0.01 |

The reports show a €0.00 subtotal after savings; their rounded service and project amounts do not sum to
the same total. Screenshots:
[by service](docs/screenshots/06_billing-by-service.PNG), [by project](docs/screenshots/07_billing-by-project.PNG);
notes in [docs/cost.md](docs/cost.md).

## How to reproduce

1. Create and link the projects, authenticate with ADC: [setup](docs/setup.md#3-create-the-projects-and-link-billing).
2. Apply shared infrastructure with `scripts/tf.ps1 -Root bootstrap`:
   [bootstrap runbook](docs/runbook.md#bootstrap-only-through-scriptstfps1--root-bootstrap).
3. Configure protected `main` and CI settings: [GitLab settings](docs/runbook.md#gitlab-settings).
4. Open a merge request and check the plan and policy jobs:
   [MR verification](docs/runbook.md#verify-positive-and-negative-behavior).
5. Build and publish the image: [image release](docs/runbook.md#2-build-and-push-the-tfvars-selected-tag).
6. Promote `apply:dev` → `verify:dev` → `apply:test` → `apply:prod`:
   [apply chain](docs/runbook.md#promote-dev---test---prod).
7. Add the Telegram secret value and test one alert: [secret runbook](docs/runbook.md#telegram-alert-secret).

Teardown, recovery of a partial destroy and recreating an environment:
[runbook](docs/runbook.md#tear-down-an-environment).

## Known limitations

- The region filter is a rectangular bounding box, not an administrative boundary.
- SQL integration tests and `verify:dev` run only in DEV.
- The container image is built and pushed manually; CI only verifies it.
- Single-maintainer project: GitLab protected environments and deployment approvals are paid features and are not
  used; promotion is gated by protected `main`, protected-ref WIF trust and manual applies.
- Not exercised live: SSH through the optional IAP demo VM; the Artifact Registry cleanup policy outside dry-run.

## What is NOT here

- Shared VPC (requires a GCP Organization), hub-and-spoke networking, DNS, VPN, load balancing, Cloud NAT.
- Hive/Hadoop, Dataproc, GKE, Cloud Composer, Vertex AI.
- FTP or authenticated REST API sources (the source is file-based).
- Image build in CI, OPA-style policy-as-code.

## Data attribution

Source: [Speedtest by Ookla Open Data](https://github.com/teamookla/ookla-open-data), licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Non-commercial use with attribution and
ShareAlike; no source data files are committed to this repository.

The code is licensed under [MIT](LICENSE); the separate CC BY-NC-SA 4.0 data license applies to the source data.

## Lessons learned

The most useful ones are collected in [docs/lessons-learned.md](docs/lessons-learned.md): environment isolation
without workspaces, why a safeguard must work the same way locally and in CI, reviewed and single-use teardown
exceptions, and how raw-data retention limits a regression check.
