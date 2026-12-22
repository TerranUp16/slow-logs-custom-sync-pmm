# Upgrading a sink to a newer version

This is for sinks that are already running. For a new sink, follow
[RUNBOOK.md](RUNBOOK.md); it always installs the current version.

Most sinks upgrade with three commands (see [Standard upgrade](#standard-upgrade)).
The one exception is a sink whose `setup.sh` and `destruct.sh` were edited with
`sed` to change the PMM service name. Before 13 November 2026 that was the only
way to run more than one sink against one PMM Server. Those sinks need the steps
in [Sinks with the `sed` edit](#sinks-with-the-sed-edit) instead.

To upgrade PMM itself, the PMM Server and each sink's `pmm-client`, see
[Upgrading PMM](#upgrading-pmm).

All commands run on the sink Droplet, as root, in the repo directory (the
RUNBOOK clones it to `~/slow-logs-custom-sync-pmm`).

---

## What you're running now

```bash
cd ~/slow-logs-custom-sync-pmm
git log -1 --format='%h %cs'    # the commit you're on, and its date
git status --short              # files you've changed by hand
```

`git status --short` normally prints nothing, because `.env` and `certs/`
are ignored by git. If it lists ` M setup.sh` and ` M destruct.sh`, the sink has
the `sed` edit: go to [Sinks with the `sed` edit](#sinks-with-the-sed-edit).
Lines starting with `??` are files you added yourself. They don't block an
upgrade.

Find your commit in this table; the commit IDs are the same in the
DO-Solutions repo. Upgrading picks up the changes from every row after yours.

| Commit | Date | What it changed for a sink that's already running |
|---|---|---|
| `5b95d56` and earlier | up to 15 Jul 2026 | The original version, with a hardcoded service name, `do-managed-mysql` |
| `b22aac1` | 13 Nov 2026 | Fixes QAN going silent a day after deploy (the daemon kept writing to the rotated log), and once the processed log reached 1 GiB (PMM's own log rotation renamed the symlink away). Fixes the last slow query before each quiet period being dropped, and every line being keyed to host `unknown`. `setup.sh` now restarts the daemon and socat proxy so the new code actually runs, and sets `.env` to mode `0600` |
| `956c77a` | 13 Nov 2026 | Adds `PMM_SERVICE_NAME`, `PMM_NODE_NAME` and the label settings to `.env`. All are optional, and the defaults keep the old names. A re-run keeps the existing PMM node instead of re-creating it, and refuses to take over another sink's node or service name. Adds `mysql-sink-reconcile.timer`, which follows `slow_query_log_file` across DB failovers |
| `20669cc` | 13 Nov 2026 | The daemon no longer reads lines rsyslog is still writing. That bug dropped a slow query every few hours |
| `b3f7a0a` | 25 Nov 2026 | The daemon saves its place in the incoming log, so a restart, including a later upgrade, no longer skips slow queries |
| `4d36bea` | 25 Nov 2026 | `setup.sh` explains why it stopped and what to do. Nothing changes on a running sink |

None of these changes needs a new `.env` setting.

---

## Standard upgrade

For a sink with no hand edits (`git status --short` shows no ` M` lines):

```bash
cd ~/slow-logs-custom-sync-pmm
git pull
bash setup.sh
bash diagnose.sh
```

What `setup.sh` does to a running sink:

- **PMM node:** kept as is (same node ID and agent ID), as long as this Droplet
  is registered and connected under the same node name. Leave `PMM_NODE_NAME`
  unset if it was never set: the default is the Droplet's hostname, which is
  also what older versions used.
- **PMM service:** gets the current `.env`, under the same name. How depends
  on the PMM versions, which `setup.sh` prints:
  - PMM 3.11.0 or newer on both the PMM Server and this sink's `pmm-client`:
    `setup.sh` updates the service in place (`pmm-admin update`) and prints
    `updating it in place`, followed by the settings that changed. The
    password is always listed, as `--password (new value)`, because it can't
    be compared. The service and its agents keep their PMM IDs.
  - PMM 3.10.0 or earlier on either side: `setup.sh` removes the service and
    adds it again. The service gets a new PMM ID. QAN history stays available,
    because QAN filters by service name. To get the in-place update, upgrade
    PMM first (see [Upgrading PMM](#upgrading-pmm)).
- **Restarts:** rsyslog, the daemon and the socat proxy restart to run the new
  code. QAN can miss up to a minute of queries while PMM's agent restarts,
  and the rsyslog restart can drop a second or two of what DO was sending.
- **From before `b3f7a0a` only:** the old daemon doesn't save its place, so
  the upgrade skips the slow queries that arrive while the daemon restarts, a
  few seconds' worth. `journalctl -u slow-query-sink` shows
  `No saved position (first start)` once, from the restart that comes with
  rsyslog's. `setup.sh`'s own restart a few seconds later already resumes
  (`Resuming … at byte …`), and so do all restarts after it.
- **From before `956c77a` only:** `setup.sh` prints
  `NOTE: PMM_SERVICE_NAME not set — using the default 'do-managed-mysql'`.
  That's expected: the service keeps its old name. To silence it, add
  `PMM_SERVICE_NAME=do-managed-mysql` to `.env`.

Then check the result (see [After any upgrade](#after-any-upgrade)).

---

## Sinks with the `sed` edit

Before `956c77a` (13 November 2026), the PMM service name was hardcoded as
`do-managed-mysql`. Service names must be unique on a PMM Server, so a second
sink needed its own name. The way to give it one was to run this before
`setup.sh`:

```bash
sed -i 's/do-managed-mysql/<name>/g' setup.sh destruct.sh
```

That edit changed only the service name, and the name is now a `.env`
setting. On such a sink, `git pull` refuses:

```text
error: Your local changes to the following files would be overwritten by merge:
	destruct.sh
	setup.sh
Please commit your changes or stash them before you merge.
Aborting
```

The refusal leaves your files as they were. To upgrade:

1. **Find the service name the edit set.** It's the `Service name` on the
   `MySQL` line:

   ```bash
   cd ~/slow-logs-custom-sync-pmm
   pmm-admin list
   ```

2. **Check what you changed.** `git status --short` lists the files and
   `git diff` shows the edits. With only the `sed` edit, `git diff` shows
   `do-managed-mysql` replaced by your name in both files and nothing else. If
   it shows other changes, read them before step 3 discards them. The current
   code may already fix what they worked around. If it doesn't, re-apply them
   by hand after the upgrade; step 3 saves them to a patch file.

3. **Keep a copy of your edits, then drop them:**

   ```bash
   git diff > ~/local-edits-before-upgrade.patch
   git checkout -- setup.sh destruct.sh
   ```

   If `git status --short` listed other files, restore them the same way
   (`git checkout -- <file>`), or `git pull` refuses again.

4. **Set the same name in `.env`.** Use exactly the name from step 1:

   ```bash
   printf '\nPMM_SERVICE_NAME=%s\n' '<name from step 1>' >> .env
   ```

   Leave `PMM_NODE_NAME` out. The old version registered the node under the
   Droplet's hostname, which is the default.

5. **Upgrade:**

   ```bash
   git pull
   bash setup.sh
   bash diagnose.sh
   ```

   `setup.sh` should print both of these lines:

   ```text
   This machine is already registered and connected as node '<hostname>' — keeping that registration.
   Service '<name>' already registered on this node — re-registering it with the current .env.
   ```

   With PMM 3.11.0 or newer on both the server and the sink, the second line
   says `updating it in place with the current .env` instead. The node ID
   stays the same, and so does the service name. Everything in
   [Standard upgrade](#standard-upgrade) about restarts applies here too.

Once QAN shows new data under the old service name, you can delete
`~/local-edits-before-upgrade.patch`.

### If you ran `setup.sh` before adding `PMM_SERVICE_NAME`

Without the setting, `setup.sh` uses the default name, `do-managed-mysql`.

- **If another sink on the same PMM Server still uses `do-managed-mysql`:**
  `setup.sh` stops before changing anything. It prints
  `ERROR: PMM service name 'do-managed-mysql' is already used by another node`
  and names that node. Do step 4 and run `bash setup.sh` again.
- **If no other sink uses it:** `setup.sh` registers this sink's database as
  `do-managed-mysql` and removes the service with the old name. It prints
  `Removing this sink's previous service '<name>'`. Do step 4 and run
  `bash setup.sh` again. That moves the service back to its old name and
  removes `do-managed-mysql`. Any queries QAN recorded between the two runs
  stay under `do-managed-mysql`.

---

## After any upgrade

- `bash diagnose.sh` should report 0 failed. A warning about rsyslog TLS
  errors from earlier in the day is usually internet scanners on port 6514; see
  the RUNBOOK's Troubleshooting table.
- In PMM, QAN shows new queries under the same service name within a few
  minutes.
- **MySQL 8.0 clusters:** the `host=unknown` fix in `b22aac1` was tested on
  MySQL 8.4, because DO no longer creates 8.0 clusters. After upgrading a sink
  for an 8.0 cluster, check that the daemon reads the DB node's name from the
  forwarded lines. This runs the daemon's own parser over recent lines:

  ```bash
  grep -m 50 '\[SlowQuery\]' /var/log/mysql_sink/incoming/combined_mysql.log |
    python3 -c 'import sys; from transform_logs import SYSLOG_HOST_RE as R; print(sorted({m[1] if (m := R.match(l)) else "unknown" for l in sys.stdin}))'
  ```

  It should print your DB node names, for example `['<cluster>-1']`. If
  `'unknown'` appears, the daemon doesn't recognise this cluster's line format.
  Report it to the repo's maintainers with one line from `combined_mysql.log`.

To move to a new Droplet instead of upgrading in place, see "Re-deploying to a
new sink Droplet" in the RUNBOOK. For the PMM Server, see
[Upgrading PMM](#upgrading-pmm).

---

## Upgrading PMM

Upgrade the PMM Server first, then each sink's `pmm-client`. Percona requires
the server's version to be the same as the client's or newer, and `setup.sh`
and `diagnose.sh` warn when a client is newer. With PMM 3.11.0 or newer on
both sides, `setup.sh` updates the sink's service in place instead of
re-adding it.

### PMM Server

These steps are for a PMM Server running in Docker, which is how both the
DigitalOcean Marketplace image and Percona's install script run it. Neither
sets up the component the PMM web UI uses to upgrade itself (Watchtower), so
upgrade from the command line, on the PMM Server Droplet. They follow Percona's
[Docker upgrade steps](https://docs.percona.com/percona-monitoring-and-management/3/pmm-upgrade/upgrade_docker.html),
with a backup and two additions noted below.

1. **Note the container's settings**, to give the new container the same ones:

   ```bash
   docker inspect pmm-server --format '{{.HostConfig.NetworkMode}}'
   docker inspect pmm-server --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -E '^(PMM|PERCONA)_'
   ```

   On the Marketplace image these print `pmm-net`, then
   `PERCONA_TELEMETRY_DISABLE=1` and
   `PMM_PERCONA_PLATFORM_ADDRESS=https://check.percona.com`.

2. **Download the new version** while the old one keeps running:

   ```bash
   docker pull percona/pmm-server:3
   ```

3. **Stop PMM and back up its data.** PMM can't be downgraded: the new version
   converts the data, so the backup is the only way back.

   ```bash
   docker stop pmm-server
   mkdir -p /root/pmm-backup
   docker run --rm --volumes-from pmm-server -v /root/pmm-backup:/backup \
     --user root --entrypoint tar percona/pmm-server:3 \
     -czf /backup/srv-$(date +%F).tgz -C / srv
   ```

4. **Keep the old container, but stop it from ever starting again**, then
   start the new one with the settings from step 1:

   ```bash
   docker rename pmm-server pmm-server-old
   docker update --restart=no pmm-server-old
   docker run --detach --restart always --network pmm-net --publish 443:8443 \
     --volumes-from pmm-server-old \
     -e PERCONA_TELEMETRY_DISABLE=1 \
     -e PMM_PERCONA_PLATFORM_ADDRESS=https://check.percona.com \
     --name pmm-server percona/pmm-server:3
   ```

   Use your own `--network` and `-e` values from step 1. `docker update
   --restart=no` isn't in Percona's steps: without it, Docker would start the
   old container again the next time Docker itself restarts, for example after
   a reboot, and it would run against the same data.

5. **Check it.** `docker ps` should show `pmm-server` as `healthy` within a
   minute or so. Then, from an address the PMM firewall allows:

   ```bash
   echo | openssl s_client -alpn h2,http/1.1 -connect <PMM_SERVER_IP>:443 2>/dev/null | grep 'ALPN protocol'
   ```

   It should print `ALPN protocol: h2`. On a Marketplace Droplet first created
   with PMM 3.10.0, if `pmm-mitigate-nginx2root.service` exists, keep it
   disabled (`systemctl disable pmm-mitigate-nginx2root.service`). It was
   written for 3.10.0's nginx and turns HTTP/2 off at every boot.

The sinks reconnect by themselves once the server is healthy: in testing, two
did so at once and one about 20 seconds later. While the server is down, each sink's pmm-agent keeps its QAN
reports and sends them once it reconnects (see docs/architecture.md). In
testing, the upgrade took PMM down for about 3 minutes, most of it the backup,
and QAN lost none of those minutes on sinks whose client wasn't newer than the
server.

Once QAN looks right, remove the old container with `docker rm pmm-server-old`.
Keep the backup until you're sure you won't need it.

**PMM 3.9.1 or earlier:** once PMM 3.13.0 is out (expected January 2027), it
can't upgrade these directly. Upgrade to a version from 3.10.0 through 3.12.x
first; see Percona's
[PostgreSQL 14 removal notes](https://docs.percona.com/percona-monitoring-and-management/3/pmm-upgrade/prepare_postgresql_14_removal.html).

### Sinks (`pmm-client`)

On each sink, once the PMM Server is upgraded:

```bash
apt-get update
apt-get install --only-upgrade pmm-client
cd ~/slow-logs-custom-sync-pmm
git pull
bash setup.sh
bash diagnose.sh
```

- `--only-upgrade` installs the newest `pmm-client`. If the PMM Server isn't on
  the newest release, install its version instead: `apt-cache madison
  pmm-client` lists the versions, and `apt-get install pmm-client=<version>`
  installs one, for example `pmm-client=3.12.0-1.noble`.
- The package upgrade restarts pmm-agent and keeps its registration. In
  testing, the node, service and agent IDs were unchanged.
- `setup.sh` then updates the service in place: it prints
  `updating it in place … (PMM client 3.12.0, server 3.12.0)`.
- `diagnose.sh` prints both versions, and warns if the client is newer than
  the server.

---

## How this was tested

### PMM upgrade and in-place service updates (22 December 2026)

- **The test environment's PMM Server** (Marketplace image, PMM 3.10.0) was
  upgraded to 3.12.0 with the steps in [PMM Server](#pmm-server). Its two
  long-running sinks were then upgraded:
  - one on Ubuntu 24.04, in two passes: the new code with `pmm-client` 3.10.0
    (the service was re-added), then `pmm-client` 3.12.0 (updated in place);
  - one on Ubuntu 26.04, in the order in [Sinks](#sinks-pmm-client). Its
    service and agent IDs never changed.
  Both ended with `diagnose.sh` at 17 passed, 0 warnings, 0 failed.
- **Two new 26.04 sinks**, each with its own forked database and workload,
  covered the other combinations:
  - a fresh install against the 3.12.0 Marketplace image (`pmm-client`
    3.12.0), then re-runs that updated the service in place, including a
    label change and a removed label;
  - a fresh install against the 3.10.0 server: `setup.sh` installed
    `pmm-client` 3.10.0 rather than the newest, 3.12.0. Re-runs removed and
    re-added the service.
  - The same sink with `pmm-client` 3.12.0 against the 3.10.0 server: the
    version warnings, and the service re-added. After the server upgrade, the
    re-run updated it in place.
  - An upgrade from `20669cc`, from before the saved position: the daemon
    logged `No saved position (first start)` once, then
    `Resuming … at byte …`, and no warnings.

### Sinks with the `sed` edit (4 December 2026)

On 4 December 2026, two Ubuntu 24.04 sinks were deployed from `5b95d56`, the
last version before `PMM_SERVICE_NAME`, and both reported to one PMM 3.10.0
Server. One had the `sed` edit and the other didn't.

Each sink had its own database: a fork of a MySQL 8.4 test cluster, with its
own slow-query workload and a single Log Forwarding destination pointing at
that sink. QAN had data for both services before the upgrade. Each sink was
then upgraded to `4d36bea` with the steps above:

- Both kept their PMM node ID, agent ID and service name.
- `diagnose.sh` reported 17 passed, 0 warnings, 0 failed on both.
- QAN kept receiving queries under the same service names.
- After the upgrade, a daemon restart resumed from its saved position.
- Both outcomes in "If you ran `setup.sh` before adding `PMM_SERVICE_NAME`"
  were reproduced, including the recovery.
- `destruct.sh` then removed each sink's own node and service, and nothing
  else.

Ubuntu 22.04 sinks weren't tested.
