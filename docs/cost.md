# Cost notes

## Project totals

Whole-project billing values to transcribe from
[06_billing-by-service.PNG](screenshots/06_billing-by-service.PNG) and
[07_billing-by-project.PNG](screenshots/07_billing-by-project.PNG):

| Measure | Value |
| --- | --- |
| Total | `<amount>` |
| By service | `<...>` |
| By project | `<...>` |
| Credits used | `<...>` |

Replace the placeholders with the values and reporting period shown in the
Billing reports; do not infer totals from Terraform estimates. The configured
cost categories to reconcile against those reports are Cloud Run Job executions,
BigQuery queries and storage, GCS raw-object storage, Artifact Registry image
storage, and Cloud Logging. The report screenshots are indexed in
[docs/screenshots/README.md](screenshots/README.md).

### Expected hibernation cost

DEV's Scheduler is paused and raw objects have a 30-day lifecycle. The main
expected hibernation costs are storage for DEV raw objects until they expire and
storage for retained tagged images in the shared ops Artifact Registry.
Scheduled job executions are paused; manually triggered executions and any
remaining billable services can still incur charges. This is not a measured
estimate and is not a zero-cost guarantee. Verify in Billing reports after
2-3 days.

## Temporary IAP VM

The optional `e2-micro` demo in `europe-southwest1-a` is not eligible for the
Compute Engine free-tier VM allowance, which is limited to selected US regions.
The flag `enable_iap_demo_vm` defaults false in root/module and DEV tfvars.
Enable it only for a supervised SSH test, then set false and apply immediately.
CPU/RAM and the 10 GiB `pd-standard` boot disk are billable; stopping the VM
does not delete the disk. Terraform destroys the auto-deleting disk when it
destroys this VM. There is no automatic TTL or shutdown.

Check current [Compute Engine pricing](https://cloud.google.com/compute/all-pricing)
and [free-tier restrictions](https://cloud.google.com/free/docs/free-cloud-features#compute)
before enabling. No measured VM bill or fixed EU hourly-price claim is made.
No bastion, Cloud NAT, VPC connector, VPN or external IP is provisioned.

## Firewall rule logging

Logging is enabled only on the explicit deny-all ingress rule, without metadata.
Records are generated per denied connection reaching a VM in this VPC. Without
VMs nothing is logged; the demo VM has no external IP, so internet scans cannot
reach it, and IAP SSH matches the higher-priority allow rule. Expected volume is
near zero, far below the Cloud Logging monthly free ingestion allotment (check
[Cloud Logging pricing](https://cloud.google.com/stackdriver/pricing)).
No measured log volume is claimed.

## Artifact Registry

One bootstrap-owned ops repository serves all three environments; promoting a
digest does not create three environment copies. During migration, retained
legacy environment repositories still consume storage until explicitly cleaned
up after rollout/rollback verification.

Conservative storage estimate for Artifact Registry image retention:

- Tagged image size: ~300-500 MiB per build (`ingest` image with Python + Arrow + Google SDKs).
- Expected total builds for this portfolio: 10-20.
- Tagged images are immutable and intentionally retained.
- Cleanup policy deletes only **untagged** versions older than 7 days (failed/partial pushes).

Estimated retained tagged storage:

- Low case: `10 * 0.3 GiB = 3 GiB`
- High case: `20 * 0.5 GiB = 10 GiB`

Using a typical Artifact Registry storage price around `$0.10/GiB-month` (check the official pricing page for your billing account and region):

- Low case: `3 GiB * $0.10 = $0.30/month`
- High case: `10 GiB * $0.10 = $1.00/month`

So for this project scale, registry storage is expected to stay in the
single-digit GB range, with monthly cost roughly in the **tens of cents to about one dollar**.
