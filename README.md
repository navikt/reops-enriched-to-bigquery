# reops-enriched-to-bigquery

Consumes enriched analytics events from Kafka (`team-researchops.analytics-enriched` and `team-researchops.analytics-website`) and writes them to BigQuery.

## Deployments

The workflows call shared workflows in [navikt/reops-workflows](https://github.com/navikt/reops-workflows).

| Workflow | Trigger | Behaviour |
|---|---|---|
| `CI` | Pull requests | Build and test. |
| `Release` | Push to `main` | CI, build the image once, deploy it to dev and then prod, and tag the commit as `release-*` with the image reference as tag message. |
| `Refresh` | Daily at 03:47 UTC, or manually | Rebuild the newest `release-*` tag with fresh base images and no build cache, and deploy it to dev and then prod. Creates no tag. Does nothing until the first release. |
| `Roll back` | Manually, with a `release-*` tag | Deploy the image recorded in the tag to dev and prod, and create a new release tag so refresh keeps the rolled-back code. |
| `Deploy to test` | Manually, choose the branch in "Use workflow from" | CI, build and deploy to the test app (`reops-enriched-to-bigquery-test`). |

Dev and prod only get code from `main`. Release, refresh and rollback share one
concurrency group, so they run one at a time in order and are never cancelled.
A rollback lasts until the next merge to `main`, so revert the change in `main` as well.
