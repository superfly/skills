# Managed Postgres

Use Managed Postgres (MPG) for new work. A cluster belongs to an organization
and is identified by its cluster ID.

## Choose a plan

Use Developer (`developer`) for development and hobby apps, and Basic or
above for production. Developer includes up to 5 GB of storage and starts at
1 GB unless you set `--volume-size` to an initial size of up to 5 GB.
Basic and above bill for storage separately.

| Plan | CPU | RAM | Price/month |
| --- | --- | --- | --- |
| Developer | shared ×1 | 256 MB | $4 |
| Basic | shared ×2 | 1 GB | $38 |
| Starter | shared ×2 | 2 GB | $72 |
| Launch | performance ×2 | 8 GB | $282 |
| Scale | performance ×4 | 32 GB | $962 |
| Performance | performance ×8 | 64 GB | $1,922 |

Always pass `--plan` to `fly mpg create`. Non-interactive create without it
defaults to Basic ($38/month plus storage) when Basic is available, or to the
cheapest eligible plan if the org cannot use Basic. If the plan is unavailable
for the org, tell the user and get approval before choosing a different plan.
Never silently substitute a plan.

At creation, `--pg-major-version` accepts 16 or 17 (default); 18 is
available only where it is enabled for the org.
The images include pgvector. Pass `--enable-postgis-support` at creation
for PostGIS.

## Launch a new app with a new database

Run from the app's source directory in a non-interactive shell. Continue only
when the previous step succeeds. First run `fly auth whoami`. If it fails,
ask the user to sign in with `fly auth login` before continuing. These steps
assume the latest flyctl: run `fly version upgrade`, then check that
`fly version` reports the latest release. If it does not, stop and tell the
user.

1. Confirm the org, an MPG-enabled region (see `fly platform regions`), and
   the database plan and cost with the user. In the commands below, set
   `org`, `region`, `app`, `db_name` (a unique cluster name), and `plan` to
   the agreed values. If a local `fly.toml` already exists, decide with the
   user whether to reuse its configuration before launching.
2. Create the app and its config without deploying. Set `copy_config` to
   `true` to reuse the existing `fly.toml` (`--copy-config`), or `false`
   to replace it (`--copy-config=false`), according to the user's decision.
   If there is no existing file, set it to `false`.

   ```bash
   fly launch --name "${app:?}" --org "${org:?}" --region "${region:?}" --copy-config="${copy_config:?}" --no-db --no-redis --no-object-storage --no-github-workflow --no-deploy </dev/null
   ```

   Verify launch created a new app, and use its actual name from `fly.toml`
   for the remaining steps. Continue to the database once launch closed with
   ``Your app is ready! Deploy with `flyctl deploy` ``. Any other closing
   text is launch's advice for this app, and it may ask for changes before
   deploying: act on it or settle it with the user, without deploying, then
   continue.
   No closing text means a blank app: stop and tell the user. If `fly.toml`
   has a `[deploy]` `seed_command`, the first deploy will not run it: before
   creating the database, agree with the user how to run it once after the
   release command and before the app needs the data, or stop.
3. Give create a tool deadline of at least 10 minutes. It waits for the
   cluster to be ready, then fetches credentials; if the wait is cut off, the
   cluster may still be provisioning or may already be ready.
   Suppress stdout because it can contain credentials, and keep stderr visible
   for errors. Leave debug and verbose logging off and keep flyctl logs private.

   ```bash
   fly mpg create --name "${db_name:?}" --org "${org:?}" --region "${region:?}" --plan "${plan:?}" >/dev/null
   ```

   After a failed or unclear create, fork, or restore, check state with the
   list command below using the mutation's org. To diagnose a create error,
   you may also run `fly version`. Report the result and stop.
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
   Suppress both output streams because even errors can include credentials.

   ```bash
   fly mpg attach "${cluster_id:?}" --app "${app:?}" >/dev/null 2>&1
   ```

6. After attach succeeds, confirm `DATABASE_URL` is present with
   `fly secrets list --app "${app:?}"`. Then deploy and check the app's
   health as in [deploy.md](deploy.md). This `fly deploy` stands in for the
   one `fly launch` would have run; step 2 checked launch's go-ahead. Launch
   passes its own deploy two more things:
   - Set `ha=false` if launch printed "This organization has no payment
     method, so high availability is turned off", and `ha=true` otherwise.
     A plain `fly deploy` defaults to high availability and can add a spare
     Machine for each process group that has services and no mounts.
   - If `fly.toml` has a `[deploy]` `seed_command`, run it as agreed in
     step 2. The deploy will not run it.

   ```bash
   fly deploy --app "${app:?}" --ha="${ha:?}"
   ```

## Existing apps and clusters

`fly mpg detach` removes the attachment record and leaves the secret on the app.

For a new app that will use an existing Managed Postgres cluster, and for changes to a live database (swapping or removing `DATABASE_URL`, cutover, moving clusters, detach, restore, failed apply recovery, adding PostGIS support to an existing cluster (a rolling restart), and destroy), confirm the plan with the user and follow the [Managed Postgres docs](https://docs.fly.io/postgres). For a new app, do this before its first deploy.

## Inspect and connect

Set `org` to the target org slug and `cluster_id` to the target cluster ID.
Use text status to keep credentials out of the output. Managed Postgres
endpoints are private. Use `connect` for an interactive psql session or
`proxy` for a local client, and close the session or proxy when finished.

```bash
fly mpg list --org "${org:?}"
fly mpg status "${cluster_id:?}"
fly mpg databases list "${cluster_id:?}"
fly mpg backup list "${cluster_id:?}" --all
fly mpg users list "${cluster_id:?}"
```

Then, as needed, one of these; each stays open until you close it:

```bash
fly mpg connect "${cluster_id:?}"   # interactive psql
```

```bash
fly mpg proxy "${cluster_id:?}"     # local port for your own client
```

For an existing Unmanaged Postgres cluster, use `fly postgres list` to identify
its app. To give a new app access to it, confirm the app with the user and, before
the new app's first deploy, run
`fly postgres attach "${pg_app:?}" -a "${app:?}" >/dev/null` (its stdout contains the
password). Confirm with `fly secrets list -a "${app:?}"`.

## Managed Postgres over MCP

Managed Postgres access requires a separate grant. Use `list_postgres_clusters`
and `get_postgres_cluster` to discover clusters and check readiness, and
`get_postgres_plans` to check plan availability. Use the cluster IDs these
tools return; never infer a cluster from a similarly named app. See the
[tool catalog](tools.md#managed-postgres-15-tools) for the available reads and
writes. For MCP create or fork, confirm the billable plan and pass it explicitly.
Keep the returned cluster ID and wait for readiness before using it. The same
stop rule applies after a failed or unclear MCP create or fork. If CLI access
is unavailable, use `list_postgres_clusters` for the read-only check.
SQL results and active or slow query text can contain sensitive data.
Summarize findings without repeating sensitive values. Attach, detach, restore,
and destroy require flyctl.

Checked against flyctl v0.5.29 and the [Managed Postgres docs](https://docs.fly.io/postgres) on 2026-12-09.
