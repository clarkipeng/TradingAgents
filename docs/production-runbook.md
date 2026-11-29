# Collector production runbook

This is the home for operating the deployed collector.
The research contract it feeds is [`global-event-v2.md`](global-event-v2.md); the mechanisms behind each guarantee below are in `scripts/deploy_collector.sh`, `scripts/fenced_machine_rollback.py`, `tradingagents/poller.py`, and their tests.

## Scope

Production is one continuously running evidence collector.
Forecasts, portfolio decisions, labels, and evaluations are offline research jobs: not daemons, and they place no orders.

```text
Fly collector -> managed Postgres -> immutable offline research artifacts
```

The retired paper-decision and price-marker Fly apps are not required; their staged secrets do not affect the collector, and no model or broker credential belongs on the collector app.

## Configuration

The Fly app in `fly.toml` is named `tradagent`.
Its secrets:

- `MEDIA_DB_URL`: a restricted collector-runtime Postgres DSN;
- `MEDIA_DB_DIRECT_URL`: an optional direct (session-affine) DSN for the singleton lease; a Fly MPG `pgbouncer.<cluster>.flympg.net` URL derives its private `direct.<cluster>.flympg.net` endpoint automatically, and an unknown database host fails closed without it;
- `X_BEARER_TOKEN`: the X API bearer token;
- `TRADINGAGENTS_ALERT_WEBHOOK_URL`: the required alert destination, which must be the checked-in [Google alert receiver](../integrations/google_alert_webhook/README.md).

`fly.toml` holds the non-secret policy, and its comments explain each value: broad global mode, hourly editorial-news cycles, one bounded daily X cycle, no ticker watchlist, no US-hours gate, no runtime migration, a private health listener on port `5500` that no Fly service publishes, and a required alert webhook.
Its checked-in `MEDIA_COLLECTION_ENABLED = "true"` is right only for the already-approved `tradagent`; a fresh fork or app sets it to `false` until setup and focused verification pass, so a first deploy cannot collect by accident.

The daily X cycle starts only between 21:00 and 23:45 UTC ([`global-event-v2.md`](global-event-v2.md) says why).
Before 21:00 today's X state is `scheduled`, which is healthy and silent; after 23:45 an unattempted cycle is `missing`; `--once` obeys the same window.

The same singleton worker also runs non-gating discovery shadow cycles ([`global-event-v2.md`](global-event-v2.md) describes what they collect and cost).
They add no worker, database, model, broker, secret, or schema migration, and their failures stay visible in receipts and audit output without affecting formal coverage or readiness.

When the checked-in receiver contract changes, update the receiver before deploying the collector, as its README's "Updating an existing receiver" describes.

## Credentials and diagnosis

Read this before any `fly`, database, or provider command.

- Never run, capture, or paste `fly mpg status --json` or raw `fly mpg status` output: current `flyctl` versions include plaintext cluster credentials in it.
  Use `fly status`, `fly checks list`, `fly releases`, `fly secrets list`, or `fly mpg users list <CLUSTER_ID>` for the narrow inventory you need.
- When any Fly or database diagnostic could return credentials, project allowlisted fields and redact them inside the same process before emitting anything; never save or inspect a raw response.
- Report only secret names, presence booleans, digests, and fixed-vocabulary outcomes, never a value, database URL, token, webhook URL, or raw environment variable.
- Never put secrets in `fly.toml`, command history, tickets, or logs.
  Pipe them to `fly secrets import --stage -a tradagent`, clear the shell variables, and confirm only names with `fly secrets list -a tradagent`; a staged secret takes effect on the next deploy or Machine update.
- X requests cost money: diagnose with the read-only modes in "Verify collection" or an isolated database or network probe, never a command that fetches from a provider.

## Deploy

Every production release goes through the wrapper, from a clean committed tree, never around its preflight or health gate:

```bash
scripts/deploy_collector.sh tradagent
fly status -a tradagent
fly checks list -a tradagent
fly logs -a tradagent
```

In a fresh app, activation is a reviewed configuration change, not a secret override: after focused tests and database preparation pass, set `MEDIA_COLLECTION_ENABLED` to `true` in `fly.toml`, review that diff, commit it, and deploy that commit.

### What the wrapper guarantees

- It refuses a dirty worktree and deploys only the exact commit the authenticated `origin/main` advertises, resolved before Fly is read and again after the rollback snapshot; it never trusts a local remote-tracking ref.
  `COLLECTOR_DEPLOY_TARGET_REF=<remote>/<branch>` picks another target; `COLLECTOR_DEPLOY_ALLOW_UNMERGED=true` allows a reviewed emergency rollout of another ref, for that one invocation only.
- It serializes deploys across hosts with a local per-app lock plus a non-forced `refs/heads/tradingagents-deploy-lock/<app>` on the target's remote, held from before the rollback snapshot until forward verification or fenced rollback completes, and released only by an exact `--force-with-lease`.
  `COLLECTOR_DEPLOY_LOCK_REMOTE`, if set, must repeat the target's remote name.
  That remote must have exactly one credential-free GitHub fetch URL and one push URL naming the same repository; any other shape fails before Fly is read.
  Git transport output and tracing are suppressed because remote URLs can carry credentials.
- Before changing Fly it saves the deployed image and configuration and requires the baseline Machine's `collector_health` check to pass.
- It builds an image stamped with the exact reviewed SHA (the build rejects anything else, so a raw `fly deploy` cannot make an untraceable image) plus a random per-attempt tag suffix and deployment incarnation.
- Fly runs the release preflight (below) on a temporary Machine, then replaces the worker with an immediate one-worker handoff; a PostgreSQL advisory lease independently blocks a second worker or manual one-shot from calling providers.
- Success requires the new process to finish a fresh cycle without a runtime failure, and the sole started Machine's private `/readyz` to report that exact Machine ID, revision, and incarnation, probed over loopback both after Fly's check passes and just before the final snapshot, since cached check status can describe an older process.
  The candidate's full identity (tag, Machine and instance IDs, digest, release ID and version, lineage, config fingerprint) and release history proving its predecessor is the saved baseline must also hold.
- During a bounded post-deploy window it waits through transient states (no Machine, the saved Machine not running, the candidate `created` or `starting`) that keep the exact saved or candidate identity; waiting never counts as success or authorizes rollback.
  A foreign image, a different Machine ID, or several Machines fail at once.
- A failed rollout is rolled back under Fly's exclusive lease on the candidate, to the digest-pinned saved baseline, with one submission reconciled by reads and never retried.
  `COLLECTOR_ROLLBACK_TIMEOUT_SECONDS` defaults to 90 and rejects values below 3.
- A same-commit deploy or configuration-only update from another host supersedes the attempt and is never rolled back; an empty, multi-Machine, or otherwise unbound state after an interrupted handoff fails closed without rollback.
- After `fly deploy` runs, the lock is released only on a verified healthy forward state or a verified completed rollback.
  A failed CLI acknowledgement, an unverifiable rollback, a failed lease release, or a signal during a mutating step leaves the lock for manual reconciliation.

The lock cannot stop a raw `fly deploy`, a direct Machines API call, or an administrator force-updating the lock ref; the identity, history, and health checks detect those and fail closed, but do not make them safe.
`fly releases --json` is finite: if enough failed attempts push the baseline out of that history, automatic rollback is unavailable; do not bypass it.
A failed release still advances Fly's app-level version while the sole started Machine stays on the last complete release, so check the running Machine's image and release, not only the app version.

### Recovering a stuck lock

A host crash leaves its remote lock in place; never auto-expire or force-delete it.
First prove no deploy process and no Fly mutation is in progress, then release only the exact owner SHA you inspected:

```bash
scripts/unlock_collector_deploy.sh inspect tradagent
# Copy the exact owner SHA printed above only after Fly reconciliation.
scripts/unlock_collector_deploy.sh release tradagent <exact-owner-sha>
```

Pass the same `COLLECTOR_DEPLOY_TARGET_REF` the deploy used, if any.
The helper applies the deploy wrapper's remote checks, deletes by exact compare-and-swap, and removes the local `$TMPDIR/tradingagents-tradagent.deploy.lock` only if its owner PID is dead.
If either command reports malformed state, a live PID, or a changed owner, stop: the lock is not yours.

### Legacy baseline break-glass

A legacy `deployment-<ULID>` baseline predates the `collector_health` check, so the wrapper refuses it unless one invocation opts in, after you review its exact image and configuration snapshot:

```bash
COLLECTOR_DEPLOY_ALLOW_UNHEALTHY_BASELINE=true \
  scripts/deploy_collector.sh tradagent
```

Never export or persist that variable.
Under it the wrapper restores the legacy image by its saved tag, and requires two stable observations plus a read-only build-identity and database-heartbeat probe, run on the live baseline before any mutation and again after a restore; it cannot certify that image to the normal standard.
Once a health-enabled image is the baseline, the exception is disabled and every rollback is digest-pinned, even if the variable is reused.

### Release preflight

Fly's release command runs `--global-only --preflight`, which reads the database without writing a receipt or calling a provider.
It validates the frozen collector configuration, the schema, and the restricted runtime role, and sends the alert receiver a silent nonce-bound contract probe that must be acknowledged and must not notify anyone.
Any nonzero result stops the deploy before the worker changes.

- **Schema:** it authenticates all 75 collector columns and the approved hash of each essential `CHECK` constraint.
  Never approve a new hash because PostgreSQL kept a different expression tree through an `ALTER TYPE`; restore the reviewed migration definition and rerun preflight.
- **Pooling:** it proves session affinity and cross-session advisory exclusion; CI recreates the contract on PostgreSQL 16 behind a real PgBouncer transaction pool.
- **X identity:** it checks every `x-daily` cycle stored for the current UTC day against the candidate's current and registered compatible identities and authenticates each terminal envelope.
  It does not certify evidence health (`x_evidence_health_validated=false`), so a release that repairs stricter validation can still deploy.
  A structurally complete prior-identity attempt whose strict replay fails but whose manifest replay succeeds shows as `checkpointed`: it blocks a duplicate paid request and satisfies runtime coverage, but research never reads it.
  Current identity IDs come from declarative manifests; read them from preflight or audit output, never copy one from a doc.
- **Failure output** names only a fixed stage and exception type: `configuration`, `build_identity`, `database_contract`, `database_clock`, `x_identity_inventory`, `x_cycle_replay`, `alert_receiver`, or `render` (for example `database_contract:OperationalError`).
  Read the failed release logs, `fly releases`, and the sole started Machine together, fix the connection or runtime contract, and redeploy through the wrapper; never bypass preflight or register the failed candidate as compatible.

## Health and alerts

Fly's `collector_health` check probes `/readyz` on the private network.
It passes once the current process finishes a fresh, non-throwing cycle, regardless of coverage.
`/healthz` is the strict coverage endpoint: it fails on any missing static slot or periodic requirement, including an incomplete current-day X cycle.
Neither endpoint can be satisfied by a prior image's receipts, and the port is not a public API.

A daemon runtime failure keeps both endpoints unhealthy, closes the store and lease, and retries with exponential backoff from 5 to 300 seconds.
Identical runtime incidents send one transition alert and at most one daily reminder; a failed alert retries hourly with the same idempotency key.
Any normally returned cycle clears the runtime incident; incomplete coverage stays a separate incident until a complete cycle, or for X an authenticated `checkpointed` attempt, recovers it.
`scheduled` X before 21:00 neither raises nor clears an X incident.

The wrapper sends no visible test alert.
After a webhook rotation, run the explicit test from the worker; it touches no database or provider and exits nonzero if delivery fails:

```bash
fly ssh console -a tradagent -C "tradingagents-poller --test-alert"
```

`fly checks list`'s "Last Updated" is when the status last changed, not when it last ran, so a critical check can show the first boot's error and time while checks continue.
One startup failure is transient; a check that stays critical means startup, runtime, or freshness has not recovered.
Readiness can pass while coverage is incomplete; inspect `/healthz` or the audit.

Absence of an alert is not proof of health: the private check covers a running but unhealthy process, and an independent monitor is still needed to notice Fly or the whole app being unreachable.

## Verify collection

```bash
fly ssh console -a tradagent -C "tradingagents-poller --stats"
fly ssh console -a tradagent -C "tradingagents-poller --audit"
fly ssh console -a tradagent -C "tradingagents-poller --audit-history"
```

`--stats` summarizes stored rows.
`--audit` reports current health only, so an old failure receipt cannot look like a present outage; `--audit-history` adds recent immutable receipts for incidents.
A healthy cycle has a successful receipt for every broad-news slot; a receipt may prove zero eligible stories with exact `0`/`[]` lineage, but a raw empty or failed provider response is unhealthy.
X runs once per UTC day within its window and its frozen budget ([`global-event-v2.md`](global-event-v2.md)); `missing`, `incomplete`, or `invalid` after the window warrants investigation.

The audit also reports `source-shadow-daily` and `x-shadow-daily`.
`missing` or `incomplete` there means exploratory data was unavailable, not a collector outage.
A terminal same-day shadow attempt is never retried, and a deploy that meets an older same-day shadow policy waits for the next UTC day.
`fetch_runs.cost_units` is a request-budget unit, not dollars.

## Pause safely

For an incident or schema change, stop writes at once:

```bash
fly scale count 0 -a tradagent
fly status -a tradagent
```

The worker restarts under Fly's `always` policy, so killing its process does not pause it; scaling to zero does.

Back up Postgres before changing schema, and apply migrations with a dedicated schema administrator, never `MEDIA_DB_URL`, following [`migrations/README.md`](../migrations/README.md).
The wrapper needs one known-good started Machine, so to resume, restart the previous Machine, verify it is stable, then deploy:

```bash
fly scale count 1 -a tradagent
fly status -a tradagent
scripts/deploy_collector.sh tradagent
```

## Rotate credentials

Rotate one secret at a time, set it without displaying it, and verify a real subsequent receipt.
A rollback cannot restore a previous secret (Fly never reveals it), so keep the old credential valid and in the password manager until the new one succeeds, and re-import it before revoking anything if verification fails.

- **X:** create the replacement token in the developer console, stage `X_BEARER_TOKEN` on `tradagent` only, deploy, verify the next `xtrend`/`x` receipt and daily request counters, then revoke the old token.
- **Webhook:** run `--test-alert` (above).
- **Database:** pause, rotate the restricted runtime role, update the secret, resume, and verify a completed write cycle and a read-only audit.

## Offline research

The research jobs and their rules are in the README's "Research workflows" and [`global-event-v2.md`](global-event-v2.md).
Collection can begin at once, but a few days of sessions prove only the plumbing, not performance.

## Incident guide

- **X authentication or quota failure:** confirm only that `X_BEARER_TOKEN` exists.
  A `401`/`403` usually means the token, entitlement, or app permission is wrong; a `429` may be the daily budget or the provider's rate limit.
  Never broaden queries or add ticker searches to compensate: news collection continues and the X absence stays explicit.
- **Partial news coverage:** find the failed slot in the receipts and retry only through the normal idempotent collection path.
  A story discovered late keeps its real receipt time and cannot become evidence for an earlier cutoff.
- **Database outage:** pause if failures persist; the collector never falls back to a local database.
  Resume once connectivity and permissions return; deduplication makes a re-poll safe.
- **Alert failure:** logs remain the fallback; fix or rotate the webhook and run `--test-alert`.
  Never paste the webhook URL into an issue or log excerpt.
- **Suspected corruption or rewritten evidence:** stop collection, preserve the database and logs, and work from a restored copy.
  Never repair historical content in place: record corrections as new vintages or a forward migration, and say which snapshots they affect.

## Release checklist

- Collector tests and migration checks pass, and the backup-and-restore procedure has been exercised.
- The release preflight succeeds, including its silent receiver probe.
- `collector_health` passes and the wrapper's two readiness probes bind the new Machine ID, revision, and incarnation.
- Only the collector runtime holds data-source secrets, and no runtime role can migrate schema.
- Receipts and heartbeat are current, and X requests stay within the frozen budget.
- Alert delivery succeeds.
- No documentation or dashboard implies that collected data is proven alpha.
