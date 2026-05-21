# Reading & Rotating Logs — logrotate

A long-running service's log file grows forever. If you don't rotate, you fill the disk. **`logrotate`** is the standard tool for rotating, compressing, deleting, and post-processing log files.

## How logrotate runs

- On most distros it runs once a day via `/etc/cron.daily/logrotate` or a systemd timer (`logrotate.timer`).
- Config: `/etc/logrotate.conf` (defaults) + `/etc/logrotate.d/<package>` (per-app configs that packages drop in).

## Anatomy of a logrotate config

```conf
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 14
    missingok
    notifempty
    compress
    delaycompress
    sharedscripts
    create 0640 myapp myapp
    postrotate
        systemctl reload myapp >/dev/null 2>&1 || true
    endscript
}
```

Decode:

| Directive | Effect |
|---|---|
| `daily` / `weekly` / `monthly` | rotation frequency |
| `rotate 14` | keep 14 old copies |
| `missingok` | don't error if log file is missing |
| `notifempty` | don't rotate if log is empty |
| `compress` | gzip rotated files |
| `delaycompress` | wait one rotation cycle before compressing (so the previous log is still plain text for grep) |
| `create 0640 user group` | recreate an empty log with these perms after rotation |
| `copytruncate` | copy + truncate (use when the daemon won't reopen its log file) |
| `size 100M` | rotate when size exceeds 100M |
| `dateext` | append date to rotated filename |
| `postrotate ... endscript` | run command after rotation (often `kill -HUP` to make daemon reopen) |
| `sharedscripts` | run postrotate ONCE per config block (not per matching log) |

## What rotation looks like

```bash
$ ls /var/log/nginx/
access.log
access.log.1            ← yesterday
access.log.2.gz         ← 2 days ago
access.log.3.gz
...
access.log.14.gz        ← 14 days ago (the limit)
```

With `delaycompress`, today's just-rotated file is `.1` (uncompressed) so you can still tail/grep it without `zgrep`.

## Testing your logrotate config

```bash
$ sudo logrotate -d /etc/logrotate.d/myapp     # debug = dry run, shows what would happen
$ sudo logrotate -f /etc/logrotate.d/myapp     # FORCE rotation right now (for testing)
$ sudo logrotate -v /etc/logrotate.d/myapp     # verbose
```

State is in `/var/lib/logrotate/status` — when each file was last rotated. Helpful when troubleshooting "why isn't it rotating?"

## Reading compressed logs

```bash
$ zcat   access.log.5.gz                  # like cat
$ zless  access.log.5.gz                  # like less
$ zgrep  "404" access.log.5.gz            # like grep
$ zgrep -h "404" access.log*.gz | head
```

## `copytruncate` — when to use it

If a daemon keeps writing to a file via its open file descriptor (e.g., apps that won't honor SIGHUP to reopen), the "rename + signal" pattern leaves them writing to an invisible old file. Solution:

```conf
copytruncate
```

This makes logrotate copy the file contents to a new name, then **truncate** the original to zero bytes. The daemon's FD still works.

Trade-off: a small race window where new writes can be lost. For most apps, "reopen on SIGHUP" is cleaner — `copytruncate` is the fallback.

## journald — its own rotation

journald rotates its binary logs automatically based on `journald.conf` (`SystemMaxUse=`, `MaxRetentionSec=`). You don't need logrotate for journald.

## Practical patterns

### Rotate when big AND keep history

```conf
/var/log/bigapp/*.log {
    rotate 30
    size 500M
    compress
    delaycompress
    missingok
    notifempty
    create 0644 bigapp bigapp
    postrotate
        kill -HUP $(cat /var/run/bigapp.pid)
    endscript
}
```

### Compress yesterday's nginx error log

Nginx ships with `/etc/logrotate.d/nginx` on most distros — read it for an example:

```bash
$ cat /etc/logrotate.d/nginx
```

## TL;DR

- logrotate runs daily via cron / systemd timer.
- Each app drops a config in `/etc/logrotate.d/`.
- Key directives: `daily`/`weekly`, `rotate N`, `compress`, `delaycompress`, `create MODE OWNER GROUP`, `postrotate`.
- Use `copytruncate` when the app won't reopen its log file on SIGHUP.
- `logrotate -d /path/conf` for a dry-run; `-f` to force.

---

## Practice tasks

1. Find the logrotate config for nginx and read it.
2. Write a logrotate config for a custom app that:
   - rotates daily, keeps 7
   - compresses after 1 day
   - reloads the service via systemctl after rotation
3. Force-rotate one config with `-f` and confirm the new `.1` file exists.
4. Use `zgrep` to search inside `.gz` rotated logs.
5. Why might `copytruncate` cause a small loss of log lines, and when is it acceptable?

➡️ Next: [Monitoring Basics](03-monitoring.md)
