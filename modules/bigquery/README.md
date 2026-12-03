# BigQuery module

Creates the `network_perf` dataset and three empty native tables. Optionally
creates a disposable `sql_tests` dataset for DEV integration tests and grants
`roles/bigquery.dataEditor` on that dataset only to `sql_test_principal`. No
other IAM grants or data-loading/query jobs are created; runtime grants live in
the [IAM module](../iam/README.md).

| Input | Purpose | Default |
| --- | --- | --- |
| `project_id` | Existing environment project | Required |
| `env` | Environment label (`dev`, `test`, `prod`) | Required |
| `location` | Same regional location as raw storage | Required |
| `deletion_protection` | Prevent Terraform table deletion | `true` |
| `delete_contents_on_destroy` | Allow dataset deletion with contents | `false` |
| `enable_sql_test_dataset` | Create the disposable SQL test dataset | `false` |
| `sql_test_principal` | `serviceAccount:name@project.iam.gserviceaccount.com` IAM member granted Data Editor on `sql_tests` only; ignored when the dataset is disabled | `null` |

Outputs: `dataset_id`, `sql_test_dataset_id` (null when disabled), `table_ids`.

When enabled, `sql_tests` has a one-hour default table expiration, the standard
environment labels, explicit `deletion_policy = "DELETE"` (holds no real data)
and `delete_contents_on_destroy = true`. Tables here are created by tests, not
by Terraform. A null principal creates the dataset without an IAM grant. The Google
BigQuery dataset resource has no table-style `deletion_protection` field; this
is intentionally a disposable dataset and must not hold real data. The grant is
in this module, next to the dataset, because bootstrap is applied before infra
and cannot grant on a dataset that does not exist yet.

Native schemas are loaded from the repository's [schemas directory](../../schemas/).
Keep that directory when consuming this local module.

| Table | Grain / purpose | Partitioning | Clustering |
| --- | --- | --- | --- |
| `ookla_tiles` | One tile per network type and quarter; source metrics plus Mbps and load timestamp | DAY on `quarter_start`, filter required | `network_type`, `quadkey` |
| `load_log` | One successful watermark per network type and quarter, including source URI/ETag and source/loaded row counts | None (small cross-quarter lookup) | `network_type`, `quarter_start` |
| `mart_quarterly_performance` | One quadkey prefix per network type and quarter; weighted metrics and download QoQ percent | DAY on `quarter_start`, filter required | `network_type`, `quadkey_prefix` |

Each quarter occupies the daily partition for its quarter start date. Later transforms must
validate dates are quarter starts and replace only the selected network type,
not overwrite the other type in the same partition. The application must enforce
grain uniqueness and watermark updates; Terraform only creates schemas.

All latency columns use FLOAT (BigQuery FLOAT64), normalizing the physical
types in [the source schema](../../docs/source-schema.md). INTEGER maps to INT64 and
STRING represents the source Arrow large_string columns. `tile` remains WKT,
not a BigQuery GEOGRAPHY value. Derived speeds use decimal Mbps (`kbps / 1000`).
Weighted mart latencies use FLOAT even where the source metric is INTEGER.
The application's [build command](../../app/BUILD.md) implements aggregations,
quality checks and transactional data population. BigQuery loads, transactions
and the mart have run live; Terraform creates the tables but does not run those
jobs. See [testing](../../docs/testing.md).

There is no shared external table. The application loads one raw object at a
time with autodetection into an expiring `stg_raw_<type>_<yyyy>q<q>` table and
normalizes its numeric types in SQL before DQ and publication. Runtime stages
are not managed by Terraform. See [architecture](../../docs/architecture.md).
