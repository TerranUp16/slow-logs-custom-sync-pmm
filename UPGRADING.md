# Upgrading a sink to a newer version

This is for sinks that are already running. For a new sink, follow
[RUNBOOK.md](RUNBOOK.md); it always installs the current version.

Most sinks upgrade with three commands (see [Standard upgrade](#standard-upgrade)).
The one exception is a sink whose `setup.sh` and `destruct.sh` were edited with
`sed` to change the PMM service name. Before 13 November 2026 that was the only
way to run more than one sink against one PMM Server. Those sinks need the steps
in [Sinks with the `sed` edit](#sinks-with-the-sed-edit) instead.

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
- **PMM service:** re-registered under the same name, so it picks up the
  current `.env`. The service gets a new PMM ID. QAN history stays available,
  because QAN filters by service name.
- **Restarts:** rsyslog, the daemon and the socat proxy restart to run the new
  code. QAN can miss up to a minute of queries while PMM's agent re-registers,
  and the rsyslog restart can drop a second or two of what DO was sending.
- **From before `b3f7a0a` only:** the old daemon doesn't save its place, so
  the upgrade skips the slow queries that arrive while the daemon restarts, a
  few seconds' worth. The daemon restarts twice, a few seconds apart. The first
  restart comes with rsyslog's: the daemon depends on rsyslog, so it runs the
  new code under the old systemd unit, which has nowhere to save a position.
  The second restart is `setup.sh` installing the new unit. So
  `journalctl -u slow-query-sink` shows `No saved position (first start)`
  twice, with one `WARNING Can't write …/position.json` and one
  `ERROR Couldn't save position …` between them, all within the `setup.sh`
  run. That's expected. Restarts after that resume where the daemon stopped
  (`Resuming … at byte …`).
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

   The node ID stays the same, and so does the service name. Everything in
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
new sink Droplet" in the RUNBOOK. For the PMM Server, see RUNBOOK Step 1: after
upgrading PMM, check that HTTP/2 is still on.

---

## How this was tested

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
