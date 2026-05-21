# journalctl — The systemd Logger

systemd has its own structured logging system (**journald**). Every service that writes to stdout/stderr is captured here, with metadata (which unit, which PID, what severity). `journalctl` is the query tool.

If you came from older Linux, journald complements (and often replaces) `/var/log/syslog`. On most distros, journald is the source of truth.

## Quick wins

```bash
$ journalctl                      # everything, oldest → newest
$ journalctl -e                   # jump to end (latest)
$ journalctl -r                   # reverse (newest first)
$ journalctl -n 100               # last 100 lines
$ journalctl -f                   # follow (like tail -f)
$ journalctl --since "1 hour ago"
$ journalctl --since "today"
$ journalctl --since "2026-05-21 09:00"  --until "2026-05-21 12:00"
$ journalctl --since yesterday --until now
```

## Filtering

### By unit / service

```bash
$ journalctl -u nginx                       # only nginx
$ journalctl -u nginx -u postgresql         # multiple units
$ journalctl -u nginx -f                     # follow nginx
$ journalctl -u nginx -n 200                 # last 200 lines of nginx
$ journalctl -xeu nginx                      # last+extended help for nginx
$ journalctl -u nginx --since "10 min ago" | grep -i error
```

The `-xeu nginx` shortcut is the magic command when you want "last bits of nginx logs with context." Memorize it.

### By priority (severity)

Severity levels mirror syslog:

| Level | Name | Use |
|---|---|---|
| 0 | emerg | system unusable |
| 1 | alert | act immediately |
| 2 | crit | critical |
| 3 | err | error |
| 4 | warning | warning |
| 5 | notice | notable normal events |
| 6 | info | informational |
| 7 | debug | debug |

```bash
$ journalctl -p err                          # only err or worse
$ journalctl -p err..warning                  # err and warning
$ journalctl -p err -u nginx --since today
```

### By kernel only

```bash
$ journalctl -k                              # kernel messages (like dmesg)
$ journalctl -k --since "1h ago"
```

### By process / user

```bash
$ journalctl _PID=1234
$ journalctl _UID=1000
$ journalctl _COMM=sshd                      # by command name
$ journalctl _SYSTEMD_UNIT=ssh.service       # exact unit
$ journalctl /usr/bin/python3                # logs from that executable
```

## Output formats

```bash
$ journalctl -u nginx -o short              # default
$ journalctl -u nginx -o short-iso           # ISO timestamps
$ journalctl -u nginx -o json                # machine-readable
$ journalctl -u nginx -o json-pretty
$ journalctl -u nginx -o cat                  # MESSAGE only (no timestamps)
$ journalctl -u nginx -o verbose              # all fields
```

`-o json` lets you pipe into `jq` for filtering:

```bash
$ journalctl -u nginx -o json --since "10 min ago" \
  | jq -r 'select(.PRIORITY|tonumber <= 3) | .MESSAGE'
```

## Boot navigation

journald keeps logs across reboots:

```bash
$ journalctl --list-boots                    # list previous boots
$ journalctl -b                              # current boot
$ journalctl -b 0                            # current
$ journalctl -b -1                           # previous boot
$ journalctl -b -1 -u nginx                  # nginx logs from last boot
```

Great for "what happened just before the crash."

## Disk usage and rotation

```bash
$ sudo journalctl --disk-usage              # how much disk does the journal use?
$ sudo journalctl --vacuum-time=2weeks      # delete anything older than 2 weeks
$ sudo journalctl --vacuum-size=500M        # keep at most 500MB
$ sudo journalctl --vacuum-files=10
```

Persistent settings live in `/etc/systemd/journald.conf`:

```ini
[Journal]
SystemMaxUse=2G
SystemKeepFree=1G
SystemMaxFiles=10
MaxRetentionSec=1month
ForwardToSyslog=no
```

Restart journald after changes:

```bash
$ sudo systemctl restart systemd-journald
```

## Persistent vs runtime storage

If `/var/log/journal/` exists, journald stores logs persistently (survives reboots). Otherwise it stores them in `/run/log/journal/` which is wiped on reboot.

To enable persistence:

```bash
$ sudo mkdir -p /var/log/journal
$ sudo systemd-tmpfiles --create --prefix /var/log/journal
$ sudo systemctl restart systemd-journald
```

## Useful combinations

```bash
# Tail nginx errors in real time
$ journalctl -fu nginx -p err

# Find every "Out Of Memory" event
$ journalctl -k --since today | grep -i "out of memory"

# Show what crashed in the last hour
$ journalctl --since "1 hour ago" -p err

# Whose sudo commands ran today?
$ journalctl _COMM=sudo --since today

# Top 10 services producing the most log lines
$ journalctl --since today -o cat | wc -l
$ journalctl --since today --output=json --no-pager 2>/dev/null \
  | jq -r '._SYSTEMD_UNIT' | sort | uniq -c | sort -rn | head
```

## Sending custom log messages

From the shell:

```bash
$ logger "Hello from the shell"
$ logger -p user.err "Something went wrong"
$ logger -t mytag "Custom tag in the journal"
```

In a script:

```bash
echo "step done" | systemd-cat -t myapp -p info
```

These show up in `journalctl` with the rest.

## TL;DR

- `journalctl -xeu UNIT` is the diagnostic incantation.
- `journalctl -u UNIT -f` to tail a service's logs.
- Filter by `--since/--until`, `-p` priority, `-b` boot, `_PID=`, `_COMM=`.
- Cap disk usage with `SystemMaxUse=` in `journald.conf`.
- Use `-o json | jq` for power queries.

---

## Practice tasks

1. Tail nginx (or sshd) logs live with `journalctl`.
2. Show all errors from the last 24 hours.
3. Compare logs from the current boot to the previous boot.
4. Find every sudo command run today.
5. Configure journald to use at most 1GB on disk.
6. Use `systemd-cat` from inside a script to log a custom message.

➡️ Section complete! Next: [12 — Cron & Scheduling](../12-cron-scheduling/)
