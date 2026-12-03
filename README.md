# GCP Terraform Data Platform

> **Status as of `2026-12-03`:** PROD was destroyed on `2026-12-02` with
> `scripts/tf.ps1 -Env prod -Action destroy -AllowProd`; TEST is
> destroyed on `2026-12-03`. DEV is hibernated for
> demonstrations (Scheduler paused; raw-object retention is 30 days). Full
> teardown of DEV, bootstrap, the shared ops registry and the projects is
> planned for early January 2027.
>
> Main-branch pipelines have completed end to end: lint, tests (including
> `test:sql`), plans and policy checks for DEV/TEST/PROD, image guards,
> `apply:dev`, `verify:dev`, and `apply:test`/`apply:prod` before teardown.
> Cloud Run jobs ran in all three environments. Keyless WIF authentication
> works for plan and apply identities.
>
> Whole-project billing (`2026-10-15`–`2026-12-03`): total `€0.64`; by service
> `Cloud Storage €0.47`, `Cloud Run \ > €0.15`, `Artifact Registry €0.01`; by project `dep-2610-ops €0.01`,
> `dep-2610-test €0.18`, `dep-2610-prod €0.18`,`dep-2610-dev €0.28`; credits used `€0.49`. See the [billing screenshots](docs/screenshots/) and [project totals](docs/cost.md#project-totals).

Whole-project billing (`<start date>`–`<end date>`): total `€0.64`;
by service: `<service 1> €<amount>`, `<service 2> €<amount>`;
by project: `<project 1> €<amount>`, `<project 2> €<amount>`;
credits used: `€<amount>` (или `not shown`).

## Overview

This portfolio project demonstrates a small GCP data-ingestion platform,
provisioned with Terraform and promoted across separate DEV, TEST and PROD
projects through GitLab CI/CD. It ingests quarterly public Speedtest by Ookla
Parquet data from S3 into GCS, then builds regional BigQuery tables and a
weighted quarterly mart. The repository demonstrates keyless WIF, environment
promotion, policy-checked Terraform plans, Python ingestion, SQL testing and
operational teardown/recovery practices.

## What is implemented

- Terraform configurations for a shared ops/bootstrap project and three
  environment projects, with per-environment state, VPC, raw storage,
  BigQuery, runtime IAM, Secret Manager containers and optional Cloud Run
  ingestion resources. See [architecture](docs/architecture.md).
- A Python ingestion application that discovers public S3 objects, validates
  Parquet footers, streams selected files to GCS, then stages, validates and
  publishes regional BigQuery data and a weighted mart. Its configuration and
  behavior are documented in [app/](app/README.md) and
  [the build guide](app/BUILD.md).
- A P0-P14 Terraform plan policy, including project checks, address-specific
  allow-destroy files, PROD protection checks and pure-destroy validation.
  Policy tests and mutation evidence are in [docs/testing.md](docs/testing.md);
  rationale and controls are in [docs/security.md](docs/security.md).
- GitLab CI configured for lint, tests, SQL integration tests, environment
  plans/policy, image guards and ordered manual promotion. The status banner
  records the operator-verified main-pipeline runs. CI uses WIF and separate
  plan/apply identities for each environment.
- A shared ops Artifact Registry image promoted across environments. The image
  is built and published manually; CI checks the selected image before apply.
- DEV-only SQL integration tests and post-apply `verify:dev`. The operator
  verified SQL tests and post-apply verification on main; these checks do not
  run against TEST or PROD.
- Runbooks for setup, GitLab, deployment, secret provisioning, hibernation,
  environment recreation and teardown. Operational incident write-ups are in
  [docs/incidents/](docs/incidents/).

## Environments

| Environment | Current status | Raw retention | Scheduler |
| --- | --- | --- | --- |
| DEV | Hibernated for demonstrations | 30 days | Paused |
| TEST | Destroyed on `2026-12-03` | 30 days in configuration | Paused |
| PROD | Destroyed on `2026-12-02` | No automatic raw-object expiration in configuration | Paused |

The configured data region is `europe-southwest1`; the Scheduler region is
`europe-west1`. The region bounding box is configurable and defaults to an
approximation of the Iberian Peninsula.

## Security

See [docs/security.md](docs/security.md) for the controls and verification
details:

- GitLab authenticates to Google Cloud using WIF; service-account keys are not
  used. Each environment has separate plan and apply service accounts.
- The runtime service account has scoped access to its raw bucket, BigQuery
  dataset/job execution and its alert secret.
- Terraform creates the Secret Manager container, not the Telegram secret
  value. Secret payloads are added manually and are not represented in
  Terraform state.
- Plan policy P0-P14 checks full environment plans. Address-specific
  `infra/<env>.allow-destroy` files are used for reviewed exceptions; the
  policy reports allowed PROD protection relaxations as `ALLOW [P11]`.

## Testing

The CI configuration includes Terraform formatting/validation/TFLint and
mocked Terraform tests, Python/Ruff tests, BigQuery `test:sql`, per-environment
plan/policy jobs, image guards and DEV post-apply verification. The operator
has verified end-to-end main pipelines, including the SQL tests and promotion
jobs listed in the status banner. See [docs/testing.md](docs/testing.md) for
coverage boundaries and [docs/incidents/](docs/incidents/) for operational
context.

## Cost and teardown

Project-wide billing totals and placeholders are in
[docs/cost.md](docs/cost.md#project-totals). The cost guide also describes
known billable resources and hibernation costs. For environment destruction,
partial-destroy recovery and full teardown boundaries, follow
[the runbook teardown section](docs/runbook.md#tear-down-an-environment).
Full teardown of the remaining projects and shared resources is planned for
early January 2027.

## How to reproduce

Follow these steps in order; commands and prerequisites are linked rather
than duplicated here.

1. Create/link the projects, authenticate with ADC and review source/license
   constraints in [docs/setup.md](docs/setup.md#3-create-the-projects-and-link-billing).
2. Plan and apply shared infrastructure with
   `scripts/tf.ps1 -Root bootstrap` as documented in
   [the bootstrap runbook](docs/runbook.md#bootstrap-only-through-scriptstfps1--root-bootstrap).
3. Configure WIF variables, protected `main`, runners and access in
   [GitLab settings](docs/runbook.md#gitlab-settings).
4. Open a same-project MR and inspect the first MR pipeline and policy
   artifacts using [the MR verification procedure](docs/runbook.md#verify-positive-and-negative-behavior).
5. Build and publish the selected image using
   [the image release procedure](docs/runbook.md#2-build-and-push-the-tfvars-selected-tag).
6. Promote through `apply:dev` -> `verify:dev` -> `apply:test` -> `apply:prod`
   as described in [the apply chain](docs/runbook.md#promote-dev---test---prod).
7. Add the environment's Telegram secret version by hand and test delivery
   using [the secret runbook](docs/runbook.md#telegram-alert-secret).

## Known limitations

- A rectangular bounding box approximates the configured region; it is not a
  polygonal or administrative-boundary filter.
- The quarterly source has schema drift in 2026-Q2: the down/up latency
  physical types change from INT32 to DOUBLE. See
  [the footer evidence](docs/source-schema.md).
- SQL integration tests and `verify:dev` execute only in DEV.
- Cloud Run jobs use the data region `europe-southwest1`; Cloud Scheduler is
  configured in `europe-west1`.
- The container image is built and published manually, not by CI.
- This is a single-person project; GitLab protected environments/deployment
  approvals are paid features and are not configured.
- The optional IAP demo VM's SSH path is not claimed as live-verified. The
  Artifact Registry cleanup policy remains in dry-run mode; live cleanup is
  not claimed.

## What is NOT here

- Shared VPC (requires an Organization), hub-and-spoke networking, Hive/Hadoop,
  Dataproc, GKE, Cloud Composer, FTP ingestion, or an authenticated REST API
  source.
- DNS, VPN, load balancing, Cloud NAT or Vertex AI.
- Image build in CI, GitLab protected environments/approvals (paid), or
  OPA-style policy-as-code.

## Data attribution

Source: [Speedtest by Ookla Open Data](https://github.com/teamookla/ookla-open-data),
provided under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Use is non-commercial; attribution and ShareAlike obligations apply. No real
source data files are committed. Column mappings follow
[the source schema](docs/source-schema.md).

## Lessons learned

See [docs/lessons-learned.md](docs/lessons-learned.md) for implementation and
operational lessons, including environment isolation, raw-data retention and
reviewed teardown exceptions.
