# systemd Timers

A systemd timer is a unit (file ending in `.timer`) that triggers another unit (`.service`) on a schedule. Compared to cron:

✅ Logs flow into `journalctl`.
✅ Service definition is reusable for manual + scheduled runs.
✅ Can depend on other services, run on boot, accept randomization to avoid thundering herd.
✅ Catches missed runs after downtime (`Persistent=true`).
❌ More verbose than a crontab line for trivial jobs.

## Two-file pattern

You always need **two unit files**: the timer and its service.

### `/etc/systemd/system/mybackup.service`

```ini
[Unit]
Description=My backup
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
User=backup
StandardOutput=journal
StandardError=journal
```

`Type=oneshot` because the job runs and exits.

### `/etc/systemd/system/mybackup.timer`

```ini
[Unit]
Description=Run mybackup every day at 03:00

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
```

### Enable

```bash
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now mybackup.timer
```

You enable the **timer**, not the service. The service gets triggered by the timer.

## `OnCalendar=` syntax

Format: `DayOfWeek Year-Month-Day Hour:Minute:Second`.

```
OnCalendar=*-*-* 03:00:00       # daily at 03:00
OnCalendar=Mon..Fri *-*-* 09:00 # weekdays at 09:00
OnCalendar=*-*-* 0/15:00        # every 15 minutes
OnCalendar=hourly               # shortcuts: minutely, hourly, daily, weekly, monthly, yearly
OnCalendar=*-*-1 04:00          # 1st of every month, 04:00
OnCalendar=Sat *-*-* 02:30      # every Saturday at 02:30
```

`*` = any. `0/15` = "every 15 starting from 0". Test it:

```bash
$ systemd-analyze calendar "*-*-* 03:00:00"
Original form: *-*-* 03:00:00
Normalized form: *-*-* 03:00:00
   Next elapse: Wed 2026-05-22 03:00:00 IST
       (in UTC): Tue 2026-05-21 21:30:00 UTC
       From now: 13h left
```

A great way to debug expressions.

## Other trigger types

```ini
[Timer]
OnBootSec=15min            # 15 min after boot
OnUnitActiveSec=1h         # 1h after the service was last active
OnStartupSec=5min          # 5 min after systemd itself started
OnUnitInactiveSec=30min    # 30 min after the service became inactive
```

These compose nicely. Example: "run 5 min after boot, then every hour":

```ini
[Timer]
OnBootSec=5min
OnUnitActiveSec=1h
```

## `Persistent=true` — catch up missed runs

If the system was off when a timer was supposed to fire, set `Persistent=true` and systemd will run it immediately on next boot. Cron has no such feature.

## `RandomizedDelaySec=` — stagger thundering herd

Worried about 100 machines hitting your backup server at exactly 03:00? Add a random delay:

```ini
RandomizedDelaySec=600       # spread over 10 minutes
```

## Inspecting & debugging timers

```bash
$ systemctl list-timers                          # all timers, next fire times
$ systemctl list-timers --all                    # include inactive

$ systemctl status mybackup.timer                # the timer itself
$ systemctl status mybackup.service              # the service that gets triggered
$ journalctl -u mybackup.service                  # what did it do last time?
$ sudo systemctl start mybackup.service           # trigger manually NOW
```

`list-timers` output is gold — it tells you "NEXT" (when this will fire), "LAST" (when it last ran), "PASSED" (how long since), and the unit name.

## Disabling / removing

```bash
$ sudo systemctl disable --now mybackup.timer
$ sudo rm /etc/systemd/system/mybackup.timer
$ sudo rm /etc/systemd/system/mybackup.service
$ sudo systemctl daemon-reload
```

## When to pick cron vs timers

- **One-off "every day at 3am" job** — cron is shorter.
- **Anything you want logs from** — timers (journalctl).
- **Needs to catch up missed runs after downtime** — timers (`Persistent=true`).
- **Many similar jobs on multiple servers** — timers (uniform tooling).
- **Wide ecosystem familiarity / tutorials** — cron.

For modern infrastructure I default to systemd timers. For ad-hoc home server tasks, cron is faster to write.

## TL;DR

- A timer is two files: `.service` + `.timer`, both under `/etc/systemd/system/`.
- `OnCalendar=` accepts cron-like + shortcut formats. Test with `systemd-analyze calendar`.
- `enable --now mybackup.timer` (not the service).
- `systemctl list-timers` is your dashboard.
- `Persistent=true` + `RandomizedDelaySec=` are the two features cron lacks.

---

## Practice tasks

1. Write a service + timer that appends the current date to `/tmp/timer.log` every 2 minutes.
2. Use `systemctl list-timers` to verify NEXT fire time.
3. Trigger the service manually with `systemctl start`.
4. Reschedule the timer for daily at 06:30. Add `Persistent=true` and `RandomizedDelaySec=300`.
5. Read logs of one execution with `journalctl -u …`.
6. Use `systemd-analyze calendar "Mon..Fri 09:00"` to test a calendar spec.

➡️ Next: [`at` — one-shot scheduling](03-at.md)
