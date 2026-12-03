# Lessons learned

Notes collected while building this project, in the order a reader would hit them.
Each entry: what happened, how it was fixed, and the takeaway. Links point to the documentation
the fix is based on. The data source notes are based on provider documentation and shaped the design.

## Local environment (Windows, PowerShell)

### Limited sync runs do not define a fixed idempotence sample
- **What happened:** repeating `sync --limit 1` with a backlog can select the next
  pending object, making a successful skip look like a repeated transfer.
- **Fix:** use an exact scope such as `sync --type mobile --quarter 2023-Q3`.
  `--limit N` limits transfers per run; up-to-date files do not count.
- **Takeaway:** verify that the same object's GCS `generation` is unchanged across
  the repeat run. A content overwrite creates a new generation; metadata-only
  updates change `metageneration`, not the content generation. A transfer count
  alone is not strict evidence that a particular object was not overwritten.
- **Docs:** https://cloud.google.com/storage/docs/metadata#generation-number

### "Python was not found" printed by gcloud
- **What happened:** every `gcloud` call printed a Microsoft Store message. Windows ships stub
  `python.exe` / `python3.exe` aliases in `%LOCALAPPDATA%\Microsoft\WindowsApps`; a regular Python
  install creates `python.exe` but not `python3.exe`, so `python3` still hits the stub.
- **Fix:** disable the aliases ("Manage app execution aliases" in Windows search) or delete the stub
  files; optionally pin gcloud's interpreter with the `CLOUDSDK_PYTHON` user environment variable.
- **Takeaway:** check `where.exe python3`, not only `python --version`.

### PowerShell splits arguments that contain a dot
- **What happened:** `terraform plan -out=bootstrap.tfplan` failed with
  "Too many command line arguments"; PowerShell passed `-out=bootstrap` and `.tfplan` separately.
  Without the extension the plan was saved as `bootstrap`, which `*.tfplan` in `.gitignore` did not cover.
- **Fix:** quote such arguments: `"-out=dev.tfplan"`, `"-var-file=env/dev.tfvars"`,
  `"-backend-config=env/dev.gcs.tfbackend"`.
- **Takeaway:** a workaround for one error can silently create a file that escapes `.gitignore`.

### PowerShell does not stop when a native command fails
- **What happened:** a loop of `gcloud projects create` / `billing projects link` would continue
  after a failure.
- **Fix:** check `$LASTEXITCODE` after each external command and `throw` on non-zero.

### Do not work in an elevated shell in `C:\Windows\System32`
- `terraform init` writes `.terraform/` into the current directory. Use a normal shell inside the repo.

## gcloud and billing

### `--filter="open=true"` warned that the key was not present in any resource
- **What happened:** the filter syntax was correct (it is the documented example); the warning meant
  the list was empty for the active account.
- **Fix:** check `gcloud config list` / `gcloud auth list`, run the list without a filter, verify the
  billing account in the console. Extract only the ID with `--format="value(name.basename())"`.
- **Docs:** https://cloud.google.com/sdk/gcloud/reference/billing/accounts/list

### Project limits and free trial (to verify per account)
- New billing accounts have a small, not directly visible limit of linked projects
  (reported as five by third parties); projects pending deletion may still count.
- The free trial ends when credits run out or after 90 days, whichever comes first.
- **Docs:** https://docs.cloud.google.com/free

### Project IDs are not secrets, billing account IDs stay out of files
- A project ID becomes part of many resource names, so it cannot be hidden; protection comes from IAM.
  It must not contain personal or employer data and cannot be changed later.
- The billing account ID is passed via `TF_VAR_*` or `Read-Host`, never committed. Values passed with
  `-var=` end up in shell history.
- **Docs:** https://docs.cloud.google.com/compute/docs/projects

## Terraform state and plans

### Bootstrap chicken-and-egg
- The GCS backend bucket must exist before it can be used, so `bootstrap/` starts with local state,
  creates the bucket, then moves its own state there with `terraform init -migrate-state`.
- The state bucket has `prevent_destroy`; destroying bootstrap later requires migrating its state
  back to local first.
- **Docs:** https://developer.hashicorp.com/terraform/language/backend/gcs

### Stale state lock after an interrupted run
- **What happened:** `Error acquiring the state lock` (HTTP 412) from a previous `plan` that was
  interrupted and left `default.tflock` in the bucket.
- **Fix:** make sure no Terraform process is running (`Get-Process terraform`), compare the lock's
  creation time with your own runs, then `terraform force-unlock <LOCK_ID>`.
- **Takeaway:** safe only while nobody else uses the state; with CI this needs care.

### "Saved plan is stale" on a bad connection
- **What happened:** an earlier apply was interrupted mid-way; part of the resources reached the state,
  so the saved plan no longer matched it.
- **Fix:** look for `errored.tfstate` (written when Terraform cannot save state to the backend) and
  `terraform state push` it; re-plan and apply immediately. If a resource exists in GCP but not in
  state (409 "already exists"), bring it back with `terraform import`, do not delete it.
  `-parallelism=2` reduces concurrent requests on a weak connection.
- **Takeaway:** state can diverge from reality; `state push` and `import` are the recovery tools.

### Never plan one environment against another environment's state
- **What happened:** a TEST plan was created while the local Terraform data directory still selected
  the DEV backend. Terraform planned DEV resources for replacement using TEST configuration; applying
  it removed DEV resources and then failed with 409 "already exists" when creating resources in TEST.
- **Fix:** use a dedicated `TF_DATA_DIR` and explicit `-reconfigure -backend-config` for every
  environment. Inspect `terraform state list` and the saved plan before applying; use the CI plan/apply
  jobs rather than an old or locally generated plan.
- **Takeaway:** a plan that proposes creating or replacing many existing resources is a stop signal.
  Confirm its backend and state before any apply.
- **Review:** [2026-10-29 incident](incidents/2026-10-29-cross-env-plan.md).

### Plan files are binary
- Read them with `terraform show dev.tfplan` (or `-json`). They may contain variable values, so they
  are deleted after apply and ignored by git.

### One lock file per root module
- `bootstrap/` and `infra/` each have their own `.terraform.lock.hcl`. `terraform init` on Windows
  records Windows hashes only; CI runs on Linux:
  `terraform providers lock -platform=windows_amd64 -platform=linux_amd64`.

## Terraform configuration

### Environments as separate projects, not CLI workspaces
- CLI workspaces in one working directory share the same backend, so they cannot isolate credentials
  and access per environment. Each environment here is its own project with its own state prefix.
- **Docs:** https://developer.hashicorp.com/terraform/cli/workspaces

### Billing Budgets API with user credentials
- The provider needs `billing_project` and `user_project_override = true`, otherwise budget calls
  fail with user ADC.
- **Docs:** https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/billing_budget

### Dataset default table expiration would delete Terraform-managed tables
- `default_table_expiration_ms` applies to tables Terraform creates; BigQuery would delete
  `ookla_tiles` and `load_log` after N days and the next plan would recreate them. Not used;
  cost control in DEV is done with bucket lifecycle rules.

### Hive-partitioned external table postponed until data exists
- Creating it over an empty prefix was not confirmed in the docs, and the provider had a historical
  issue with explicit schema + Hive partitioning. CUSTOM mode encodes key types in the URI prefix;
  partition keys must not overlap with columns inside the files.
- **Docs:** https://docs.cloud.google.com/bigquery/docs/hive-partitioned-queries

### Secrets never in state
- `secret_data` of `google_secret_manager_secret_version` is hidden in plans but stored in state.
  Values are added with gcloud, or via the write-only `secret_data_wo` (Terraform 1.11+).
- **Docs:** https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/secret_manager_secret_version

## Google provider specifics

### Labels are non-authoritative (provider 5.0+)
- **What happened:** a label added with gcloud (`probe=1`) did not show up as drift; `terraform plan`
  reported "No changes".
- **Why:** `labels` manages only the keys defined in the configuration; `effective_labels` lists all
  labels on the resource, including ones set by other clients. Changing the value of a key that *is* in
  the configuration (e.g. `env`) is detected as drift.
- **Fix:** removed the label with `gcloud storage buckets update --remove-labels=probe`.
- **Takeaway:** a clean plan does not mean the resource has nothing extra on it; audits need
  `effective_labels` or a check of the real resource.
- **Docs:** https://googlecloudplatform.github.io/magic-modules/best-practices/labels-and-annotations/

### BigQuery appends Hive partition keys to a pinned schema
- **Historical workaround, now removed:** this solved Terraform schema drift,
  not Parquet read compatibility. The shared external table and its schema-ignore
  setting are removed by the per-file load migration described below.
- **What happened:** after replacing autodetect on `ext_ookla_raw` with the schema from
  `schemas/ookla_raw.json`, the plan showed `schema` "forces replacement". The stored table schema
  contained `type`, `year` and `quarter`: BigQuery adds the Hive partition keys from the URI prefix
  after creation, and the file correctly does not list them.
- **Why it matters:** the diff never converges. Every plan, including the one right after apply,
  would drop and recreate the table.
- **Fix:** `ignore_auto_generated_schema = true` on the table (present in provider 8.7.0, checked with
  `terraform providers schema -json`), asserted in `infra/tests/bigquery.tftest.hcl`.
  The INTEGER → FLOAT latency change is real, but a Terraform replacement can be
  avoided by applying BigQuery's supported in-place type conversion before replanning.
- **Status:** a clean second plan after the live apply is still to be confirmed.
- **Takeaway:** a pinned schema on a Hive-partitioned table describes the files, not the table;
  server-added columns need an explicit ignore.
- **Docs:** https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_table

## IAM

### IAM changes are eventually consistent
- A new grant typically takes about 2 minutes, sometimes 7 minutes or longer. A 403 right after apply
  is retried before changing code.
- **Docs:** https://docs.cloud.google.com/iam/docs/access-change-propagation

### Additive IAM resources only
- `*_iam_member` resources add one grant; `*_iam_binding` / `*_iam_policy` are authoritative and can
  remove grants managed elsewhere (including the owner's).

### A negative test that passed for the wrong reason
- **What happened:** "SA cannot update bucket settings" succeeded. The `$sa` variable was empty in a new
  shell, so `--impersonate-service-account=` was ignored and the command ran as the Owner. The missing
  impersonation warning in the output was the clue.
- **Fix:** guard before negative tests:
  `if (-not $sa) { throw 'SA email is empty: tests would run as your own user' }`
- **Takeaway:** first prove that a negative test exercises the identity it claims to test.

### Impersonation instead of keys
- No service account keys exist. Local checks use `--impersonate-service-account` with gcloud and,
  for BigQuery, a short-lived token from `gcloud auth print-access-token --impersonate-service-account`
  sent to the REST API.

## Testing Terraform

- `terraform test` creates real infrastructure by default; tests here use `command = plan` and a mocked
  provider, so they need no credentials and cost nothing.
- Mocked computed attributes get random values unless set in `defaults`; assertions must only compare
  attributes that are either set by the configuration or defined in the mock.
- Variable validation is tested with `expect_failures` (e.g. `allUsers`, a principal without a type
  prefix) and with positive cases for each accepted principal type.
- Mutation check: temporarily changing `objectUser` to `objectCreator` made the test fail, which proves
  the assertion works.
- Limitation: a test asserts on named resources only and cannot enumerate every IAM resource in a plan;
  the plan-JSON scan in CI (`scripts/check_plan.py`, next section) covers that gap.
- **Docs:** https://developer.hashicorp.com/terraform/language/tests

### Resource-existence inputs must fail closed
- Values that determine whether resources exist are derived from code. If a value must be provided, its absence must be an error, not a default value.

## Testing lessons

### Test SQL on the real engine and the real files
- SQLite tests passed while BigQuery behaved differently (syntax, casts, NULL
  handling, INT32 vs DOUBLE Parquet). Production SQL files are now rendered by
  the production code and run in BigQuery on synthetic Parquet of both source
  eras (`app/tests/sql/`).
- **Takeaway:** a local stand-in gives fast feedback, not evidence about the
  engine that runs in production.

### An image reference that only apply could reject
- **What happened:** an MR changed the application; the tfvars got tag
  `986c22e` and a digest that existed in neither git history nor Artifact
  Registry (the commit had been rewritten after a local build, and the image was
  never pushed). Lint, tests, plan and policy were green; `apply:dev` failed
  with Cloud Run "Image ... not found" (code 5, NOT_FOUND).
- **Fix:** image built and pushed for the actual last commit of the image
  inputs (`bda7f24`), digest taken from the registry, three tfvars updated.
  Two guards added: `check:image-tag` (lint) and `image:check:<env>` (before
  apply). See the [release flow](runbook.md#release-flow-for-a-new-image).
- **Takeaway:** Image tag in tfvars equals the last commit that changed the
  image inputs, and the image is pushed before the tag is committed. The tag is
  checked against git in lint (MR) and against the registry before apply.
- **Follow-up:** the first filter was the whole `app/` directory, so a change to
  `app/tests` (excluded by `.dockerignore`) demanded a new, byte-identical
  image. The inputs are now exactly what the build reads (`app/Dockerfile`, the
  files it copies, `.dockerignore`), listed once in `scripts/check_image_tag.py`
  (`--print-inputs`); a unit test fails if a Dockerfile `COPY` source is not
  covered. A guard that demands pointless work gets bypassed.

### A post-deploy job checks regressions, not a watermark
- A matching `SUCCESS` watermark and ETag mean the source bytes are unchanged,
  not that the new read path works. `verify:dev` forces a build for one quarter
  of each source era after `apply:dev` and gates `apply:test`.
- **Takeaway:** verify behavior with a forced run, never with the state left by
  an earlier run.

### Guard against operator error with a wrapper plus policy
- The cross-environment incident was a human mistake on a local path. The
  wrapper `scripts/tf.ps1` fixes backend and data directory per environment;
  policy rules P12 (resource project must match the environment) and P13
  (protection must not be relaxed without an allow entry) check the plan itself.
- **Takeaway:** a wrapper prevents the usual mistake, the policy catches the
  plan if the wrapper is bypassed. Neither alone is enough.

### A test that pins a silent skip is worse than no test
- A test asserting that resources without a `project` are ignored locked in a
  blind spot and gave false confidence; it was removed and replaced by explicit
  derivation, naming-convention or exemption handling, with a visible FAIL for
  unknown types. Likewise `test:sql` fails when tests are skipped.
- **Takeaway:** an unknown case must fail or be reported, never pass quietly.

## Plan policy in CI

### The policy check caught perpetual drift that looked like a normal plan
- **Historical context:** the external table and its schema-ignore workaround
  have since been removed; P10 still guards intentional stateful migrations.
- **What happened:** after the schema fix, the MR plan listed one replacement next to ordinary changes.
  In a plan review it read as the expected one-off consequence of the fix. `policy:dev` failed on
  rule P10 (delete or replacement of a stateful resource), and reading that diff showed the cause
  was the Hive partition columns, so the replacement would have repeated on every plan
  (previous section).
- **Fix:** `ignore_auto_generated_schema = true`. `ALLOW_DESTROY` was not used to unblock the
  pipeline: it disables P10 for every resource, not only this table.
- **Takeaway:** a replace or delete in a plan needs a reason, not just approval. A rule that blocks
  it by default makes someone read the attribute that forces it.
- **Related trap:** P10 later passed on a plan built against an empty state, where all 21 changes were
  creates. A green policy run proves only that the plan is safe *as computed*; also check
  `terraform state list` and the backend the plan was made with.

### Never leave the P10 destroy bypass in shared CI
- **What happened:** `--allow-destroy` was added to the shared policy command, disabling P10 for every
  environment and every pipeline rather than authorizing one reviewed migration.
- **Fix:** keep the default CI command fail-closed. If P10 must be bypassed for a reviewed plan, use
  the documented one-run procedure and review every environment plan affected by that override.
- **Takeaway:** an unconditional bypass turns a deliberate migration guard into no guard.

## Multi-environment rollout precautions

### A Terraform schema replacement is not always required by BigQuery
- **What happened:** PROD apply refused to replace `ookla_tiles` because its
  Terraform state had `deletion_protection = true`. Allowing destruction in P10
  does not override the provider's protection.
- **Safer migration:** BigQuery documents `INT64` to `FLOAT64` as a supported
  `ALTER COLUMN SET DATA TYPE` conversion. Apply that specific change manually
  with writers paused, keep protection enabled, then generate a fresh normal
  Terraform plan. Do not reuse the saved replacement plan.
- **Takeaway:** inspect the database's native migration support before removing
  protection or accepting data loss. Documentation confirms support; a clean
  live plan and application checks must still verify this rollout.
- **Docs:** https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_column_set_data_type_statement

### Source physical types changed in 2026-Q2
- **Evidence:** the footer scan found `avg_lat_down_ms` and `avg_lat_up_ms` as
  int32 from 2023-Q3 through 2026-Q1, then double from 2026-Q2, for both mobile
  and fixed. Other columns were stable. See [the type table](source-schema.md).
- **Why the fix was missed:** an existing `SUCCESS` watermark in DEV matched
  the raw ETag, so normal builds skipped the affected file and hid the read-path
  regression. A green no-op build did not exercise the new reader.
- **Fix:** load each selected file independently with Parquet autodetection,
  then cast every numeric column into the curated schema. Sync uses an explicit
  allowed-types footer contract, not the curated BigQuery schema.
  A SQL CAST cannot rescue a wildcard reader that fails before evaluating SQL.
- **Regression check:** changes to readers, schemas or SQL need a forced rebuild
  across both eras and both network types, followed by a full raw rebuild if
  curated data was replaced. ETags fingerprint source bytes, not application
  behavior. Unit tests cover both physical eras and reject string latency;
  live verification is a separate manual check.

These are code-review lessons and deployment checks, not evidence of a
successful live rollout.

### Preserve resource addresses when introducing `for_each`
- Moving a singleton DEV account or grant to a keyed instance requires a
  `moved` block from its old address to the new address, such as `ci_plan["dev"]`.
  Otherwise Terraform can replace the service account, changing its internal
  identity and leaving old grants referring to a deleted account.
- In this change the DEV CI accounts and grants already used `for_each`;
  adding TEST/PROD keys does not itself require a move. Check the actual old
  state addresses, not just resource names, before applying.
- **Docs:** https://developer.hashicorp.com/terraform/language/modules/develop/refactoring

### Order API activation, service-agent creation and IAM
- Google service agents can be created lazily: enabling an API alone is not
  proof that its service agent already exists. Before granting IAM to the
  Cloud Run agent, explicitly create it with `google_project_service_identity`
  (using `google-beta` here), then reference its returned email in the grant.
- Cross-project Cloud Run image pulls require the environment's service agent
  to exist before granting repository Reader. The dependency chain is API
  activation, then `google_project_service_identity`, then the IAM member.
  Enabling an API and guessing an agent email without that dependency can race.

### Cache providers, never initialized environment backends
- CI caches only the plugin directory. Do not cache `infra/.terraform` between
  environments: it contains backend metadata, so reusing it can select the
  wrong state. Each local environment also needs its own `TF_DATA_DIR` and an
  explicit backend configuration.

### Do not auto-cancel a running apply
- Keep plan and policy jobs interruptible, but set `interruptible: false` on
  apply. A new push must not automatically interrupt infrastructure changes.
  This does not prevent manual cancellation, runner loss or network failure;
  inspect state and generate a fresh plan after an interrupted apply.

### Keep environment plan policy separate from bootstrap review
- `check_plan.py` checks whole `infra` plans. Bootstrap has ops labels, no
  environment dataset and different IAM responsibilities; it needs separate
  review rather than exceptions to P0/P4/P9. Current plan SAs do not use the
  basic `roles/viewer` role. See [the scope boundary](security.md#plan-policy-checks).

## Repository and mirroring

- GitLab is the source of truth (CI runs there); GitHub is a push mirror. Commits go only to GitLab,
  otherwise the mirror diverges.
- A GitHub deploy key with write access (one repository, no expiry) is used instead of a personal access
  token, which expires and would stop the mirror silently.
- The commit email must be linked to the GitHub account for commits to count on the profile.
- **Docs:** https://docs.gitlab.com/user/project/repository/mirror/push/

## Data source notes (from documentation, shaped the design)

- Speedtest by Ookla Open Data is quarterly Parquet in a public S3 bucket, license CC BY-NC-SA 4.0.
- Schema changed over time: loaded-latency columns from Q4 2022, `tile_x` / `tile_y` from Q3 2023,
  so the project starts at 2023 Q3 and declares schemas explicitly.
- Past quarters can be re-aggregated (privacy requests), so loads compare the source ETag, not just
  the quarter.
- Supported regions changed in April 2026; availability of the target region is checked before loading.
- Extreme latency values exist in the source; they are flagged and excluded only from their own
  mart latency average. Speeds and counts retain all tiles; curated values are not deleted.
- **Docs:** https://github.com/teamookla/ookla-open-data

### An allow file that git ignores cannot be reviewed

- **What happened:** the address-specific allow file worked locally, but the PROD teardown MR failed P11 and P13
  in CI. `.gitignore` contained `*.allow-destroy`, so the file never reached the commit, and the CI policy job did
  not pass an allow file at all. The global `--allow-destroy` flag and `ALLOW_DESTROY` variable were still
  accepted by the script.
- **Fix:** `infra/*.allow-destroy` and `bootstrap/allow-destroy` are excluded from the ignore rule and committed; the CI
  policy job passes `--allow-destroy-file` when the file for its environment exists and logs which file it uses;
  the global flag and variable were removed from the script.
- **Takeaway:** a safety mechanism must work the same way locally and in CI, and an exception must be visible in
  review. A check that only runs on one path, or an exception file that git ignores, is a gap, not a control.

### Hibernation outlasted raw-object retention

- **What happened:** DEV's 30-day raw-object lifecycle removed the source files during hibernation. `build --force` and the `verify:dev` regression job need those raw files; the load log is not a raw-data backup.
- **Fix:** before a demonstration or a forced DEV regression, re-sync raw objects, then build the selected quarter. The runbook's [Wake DEV up for a demo](runbook.md#wake-dev-up-for-a-demo) procedure does this explicitly.
- **Takeaway:** hibernation preserves infrastructure, not data whose lifecycle expiration continues while jobs are paused.

### A PROD destroy can stop partway through network deletion

- **What happened:** PROD teardown timed out while deleting network resources after other resources had already been removed. The original P0 check expected a full environment including its BigQuery dataset, so it blocked a resumed partial destroy.
- **Fix:** destroy-mode P0 accepts a non-empty partial plan without a dataset; P14 still requires a pure-delete plan in the correct project and rejects resources whose protections remain enabled. Retry the guarded destroy after a timeout.
- **Takeaway:** a destroy guard must reject a vacuous plan without requiring already-deleted resources to reappear before teardown can resume.

### The stale-entry check removed the PROD allowance after teardown

- **What happened:** the PROD address-specific allowance was no longer used once teardown completed. Keeping it would make the next normal policy run fail its stale-entry check.
- **Fix:** remove `infra/prod.allow-destroy` in the cleanup MR that restores PROD protection values. See [the PROD teardown procedure](runbook.md#tear-down-an-environment).
- **Takeaway:** an exception is temporary state: remove it as soon as the protected operation is complete.