# cron & crontab

`cron` is a daemon that runs commands on a schedule. Each user has their own **crontab** (cron table), plus there are system-wide ones in `/etc/`.

## The crontab time format

```
*  *  *  *  *  command_to_run
│  │  │  │  │
│  │  │  │  └─ day of week (0–6, Sunday=0;  or  sun,mon,...)
│  │  │  └──── month (1–12;  or  jan,feb,...)
│  │  └─────── day of month (1–31)
│  └────────── hour (0–23)
└───────────── minute (0–59)
```

### Examples

```cron
*  *  *  *  *   /usr/local/bin/script.sh         # every minute
*/5 * * * *     /usr/local/bin/check.sh          # every 5 minutes
0  *  *  *  *   /usr/local/bin/hourly.sh         # at the top of every hour
0  3  *  *  *   /usr/local/bin/nightly-backup    # 03:00 every day
30 2  *  *  0   /usr/local/bin/weekly.sh         # 02:30 every Sunday
0  0  1  *  *   /usr/local/bin/monthly.sh        # midnight on the 1st of every month
0  9  *  *  1-5 /usr/local/bin/workday-9am.sh    # weekdays at 9
15,45 * * * *   /usr/local/bin/twice-per-hour   # at :15 and :45 every hour
```

Useful field shortcuts:

```
@reboot   → at boot
@yearly   → 0 0 1 1 *
@monthly  → 0 0 1 * *
@weekly   → 0 0 * * 0
@daily    → 0 0 * * *
@hourly   → 0 * * * *
```

## Editing your crontab

```bash
$ crontab -e                  # opens YOUR crontab in $EDITOR
$ crontab -l                  # list current
$ crontab -r                  # remove ALL entries (careful!)
$ crontab -u alice -e         # edit alice's (root only)
```

After `:wq`, the new schedule is active immediately. No `systemctl reload cron`.

## System-wide cron

Apart from per-user crontabs, there are system locations:

- `/etc/crontab` — system crontab with an extra **USER** field.
- `/etc/cron.d/` — drop-in files, same format as `/etc/crontab`.
- `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, `/etc/cron.monthly/` — drop a script here, cron runs it on that interval.

`/etc/crontab` format adds a user field:

```cron
30 2 * * * root /usr/local/bin/backup.sh
```

This is great for "run as a specific user" cron jobs.

## The PATH gotcha

cron runs with a minimal PATH, often just `/usr/bin:/bin`. Commands in `/usr/local/bin` may "not be found." Solutions:

```cron
# Set PATH at the top of the crontab:
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

0 3 * * * /usr/local/bin/script.sh
```

Or use absolute paths inside your scripts.

## The environment gotcha

cron does NOT source your `.bashrc` / `.profile`. None of your aliases or env vars are visible. To set environment variables, declare them at the top of the crontab:

```cron
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=admin@example.com

0 3 * * * /usr/local/bin/backup.sh
```

`MAILTO=` controls where cron mails command output. Empty `MAILTO=""` disables email.

## Logging cron output

By default cron emails any output to the user. On a server without mail set up, the output **disappears**. Always redirect output explicitly:

```cron
0 3 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
0 4 * * * /usr/local/bin/cleanup.sh > /dev/null 2>&1     # discard if not needed
```

`>>` append, `2>&1` merge stderr into stdout.

## Inspecting cron jobs

```bash
$ crontab -l                                # mine
$ sudo crontab -u root -l                   # root's
$ sudo cat /etc/crontab                     # system
$ sudo ls /etc/cron.d/                      # system drop-ins
$ sudo ls /etc/cron.daily/                  # daily drop-ins
```

## Seeing cron activity / debugging

```bash
$ sudo journalctl -u cron --since today       # Debian/Ubuntu
$ sudo journalctl -u crond --since today      # RHEL/Fedora
$ sudo grep CRON /var/log/syslog               # older systems
```

If you see "Aug 10 03:00:01 host CRON[1234]: (sakshi) CMD (/path/script)" your job ran. Failure messages also appear here.

## Cron tips & best practices

- **Use absolute paths** inside scripts.
- **Test by running the exact line** in your shell first.
- **Log explicitly** to a file you can grep.
- **Use lockfiles** (`flock`) to prevent overlapping runs:
  ```cron
  */5 * * * * /usr/bin/flock -n /tmp/myjob.lock /path/to/script.sh
  ```
- **Don't `cd` blindly** — script directory matters; use `cd /correct/dir && ...`.
- **Add a heartbeat or healthcheck** — services like cronitor.io / healthchecks.io ping if a cron silently stops running.

## Restricting who can use cron

`/etc/cron.allow` and `/etc/cron.deny`:

- If `cron.allow` exists, only listed users may use cron.
- Otherwise, anyone except those in `cron.deny` may use cron.

## TL;DR

- 5 fields: minute hour dom month dow → command.
- `crontab -e/-l/-r` for per-user.
- `/etc/cron.{daily,weekly,...}/` for drop-in scripts.
- ALWAYS handle output redirection and absolute paths.
- For new infra prefer systemd timers (next).

---

## Practice tasks

1. Schedule an `echo "$(date) hi" >> /tmp/cron.log` job every minute. Verify it runs.
2. Schedule a "backup" script for 03:00 every Sunday with logs going to `/var/log/backup.log`.
3. Use `flock` to ensure your script doesn't overlap with a previous run.
4. Find out where your distro's cron logs go and how to read them.
5. Disable cron emails by setting `MAILTO=""`.
6. Put a script in `/etc/cron.daily/` — make sure it's executable and has no extension.

➡️ Next: [systemd timers](02-systemd-timers.md)
