# US box-office public runner

This public repository contains orchestration only. The collector, management
dashboard, and recovery logic live in a private repository checked out at runtime.
No application source or data is uploaded as an artifact. Public logs show only
sanitized collection status; detailed show data remains in the private R2 bucket.

## One-time setup

Repository secrets:

- `PRIVATE_SCRAPER_REPO`: private `owner/repository`.
- `PRIVATE_REPO_SSH_KEY`: dedicated read-only deploy key for that private repo.
- `R2_ACCOUNT_ID`, `R2_ACCESS_KEY`, `R2_SECRET_KEY`, `R2_BUCKET_NAME`.
- `FANDANGO_AUTHORIZATION` and optionally `FANDANGO_SESSION_ID`.
- Optional `FANDANGO_AUTH_REFRESH_URL` and `FANDANGO_AUTH_REFRESH_SECRET`.

Optional repository variable `R2_PREFIX` defaults to `boxoffice`.
Repository variable `PUBLIC_R2_BUCKET_NAME` (the website's bucket) enables the
public website exports; `PUBLIC_R2_PREFIX` defaults to `usa/v1`.
After runtime secrets are configured, set repository variable `COLLECTION_ENABLED`
to `true`. Until then the scheduled job is skipped. Manual workflow runs are
available independently and validate required R2 configuration before checkout.

## Running jobs

Use Actions > Collect US box-office data > Run workflow. Enter registered movie
IDs separated by commas and optional show dates separated by spaces. Empty movie
IDs run all enabled movies from the central registry managed by the private
dashboard. The dashboard can dispatch this workflow with a token scoped to this
repository and Actions write permission.

Each run plans one parallel job per movie and show date (up to six at once),
then a finish job closes schedule leases and rebuilds the website index.

The schedule checks for due movie jobs every 15 minutes, offset from the hour.
Each movie has its own enabled flag, run times and timezone in the central R2
registry. Due-job leases prevent the same completed schedule slot running twice.
GitHub can delay scheduled runs and disables schedules on inactive public repos
after 60 days; check workflow activity when operating long-running schedules.

Changes to private application code are picked up from its `main` branch on the
next run. This repository does not need application code changes.
