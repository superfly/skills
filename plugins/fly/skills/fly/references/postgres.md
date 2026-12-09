# Managed Postgres

Use Managed Postgres (MPG) for new work. A cluster belongs to an organization
and is identified by its cluster ID.

## Choose a plan

Use Developer (`developer`) for development and hobby apps, and Basic or
above for production. Developer includes up to 5 GB of storage. Basic and
above bill for storage separately.

| Plan | CPU | RAM | Price/month |
| --- | --- | --- | --- |
| Developer | shared ×1 | 256 MB | $4 |
| Basic | shared ×2 | 1 GB | $38 |
| Starter | shared ×2 | 2 GB | $72 |
| Launch | performance ×2 | 8 GB | $282 |
| Scale | performance ×4 | 32 GB | $962 |
| Performance | performance ×8 | 64 GB | $1,922 |

Always pass `--plan` to `fly mpg create`. Non-interactive create without it
defaults to Basic ($38/month plus storage) when Basic is available. Current
flyctl picks the cheapest eligible plan if the org cannot use Basic. If an
older flyctl rejects `developer` as unknown, upgrade with `fly version upgrade`
(Developer support starts at v0.5.26). If the plan is unavailable, tell the
user and get approval before choosing a different plan. Never silently
substitute a plan.

At creation, `--pg-major-version` accepts 16, 17 (default) or 18 (v2 clusters
only). The images include pgvector. Pass `--enable-postgis-support` at creation
for PostGIS, or see the [extension docs](https://docs.fly.io/postgres/extensions)
for enabling it later on v2.

## Launch a new app with a new database

Run from the app's source directory in a non-interactive shell. Continue only
when the previous step succeeds.

1. Confirm the org, an MPG-enabled region (see `fly platform regions`), and
   the database plan and cost with the user. In the commands below, set
   `org`, `region`, `app`, `db_name` (a unique cluster name), and `plan` to
   the agreed values. If a local `fly.toml` already exists, decide with the
   user whether to reuse its configuration before launching.
2. Create the app and its config without deploying.

   ```bash
   fly launch --name "${app:?}" --org "${org:?}" --region "${region:?}" --no-db --no-redis --no-object-storage --no-github-workflow --no-deploy
   ```

   Verify launch created a new app, and use its actual name from `fly.toml`
   for the remaining steps.
3. Create the cluster with a tool deadline. Create and attach can print
   credential URLs. Suppress both output streams, leave debug and verbose
   logging off, and keep flyctl logs private.

   ```bash
   fly mpg create --name "${db_name:?}" --org "${org:?}" --region "${region:?}" --plan "${plan:?}" >/dev/null 2>&1
   ```

   After a failed or unclear create, fork, or restore, check state with the
   list command below and stop. Report the result before any further attempt.
4. Find the new cluster by name and region in the confirmed org, and set
   `cluster_id` to its ID.

   ```bash
   fly mpg list --org "${org:?}"
   ```

   Wait for `ready` before attaching. Stop if the match is ambiguous, the
   cluster fails, or readiness times out. Use text status because JSON status
   includes credentials.

   ```bash
   fly mpg status "${cluster_id:?}"
   ```

5. Attach to stage the `DATABASE_URL` secret. Attach does not redeploy. The
   URL connects directly on Developer and through PgBouncer on Basic and above.

   ```bash
   fly mpg attach "${cluster_id:?}" --app "${app:?}" >/dev/null 2>&1
   ```

6. After attach succeeds, confirm `DATABASE_URL` is present with
   `fly secrets list --app "${app:?}"`. Deploy and check the app's health as
   in [deploy.md](deploy.md).

   ```bash
   fly deploy --app "${app:?}"
   ```

## Existing apps and clusters

`fly mpg detach` removes the attachment record and leaves the secret on the app.

For changes to a live database (swapping or removing `DATABASE_URL`, cutover, moving clusters, detach, restore, failed apply recovery, and destroy), confirm the plan with the user and follow the [Managed Postgres docs](https://docs.fly.io/postgres).

Managed Postgres endpoints are on the org's private network. For local access
see `fly mpg connect` or `fly mpg proxy`. For an existing Unmanaged Postgres
cluster, use `fly postgres list` to identify its app.

## Managed Postgres over MCP

Managed Postgres access requires a separate grant. Use `list_postgres_clusters`
and `get_postgres_cluster` to discover clusters and check readiness, and
`get_postgres_plans` to check plan availability. See the
[tool catalog](tools.md#managed-postgres-15-tools) for the available reads and
writes. For MCP create, confirm the billable plan and pass it explicitly.
Keep the returned cluster ID and wait for readiness before using it. The same
stop rule applies after a failed or unclear MCP create or fork. If CLI access
is unavailable, use `list_postgres_clusters` for the read-only check.
SQL results and active or slow query text can contain sensitive data.
Summarize findings without repeating sensitive values. Attach, detach, restore,
and destroy require flyctl.

Checked against flyctl v0.5.29 and the [Managed Postgres docs](https://docs.fly.io/postgres) on 2026-12-09.
