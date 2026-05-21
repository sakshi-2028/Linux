# Log Locations

Linux has TWO sources of logs running side by side on most modern systems:

- **journald** (binary, queried via `journalctl`) — covered in [11 — systemd](../11-services-systemd/).
- **Plain text files** in `/var/log/` — managed by `rsyslog` or `syslog-ng`, the classic UNIX logger.

Many distros forward journald to rsyslog so both exist. Apps that log to files directly (nginx, mysql) bypass journald entirely.

## The `/var/log` map

```
/var/log/
├── syslog            (Debian/Ubuntu) — general system log
├── messages          (RHEL/Fedora) — same idea
├── auth.log          (Debian) — authentication, sudo, ssh
├── secure            (RHEL) — auth equivalent
├── kern.log          — kernel ring buffer captures
├── dpkg.log          — apt/dpkg install/remove history (Debian/Ubuntu)
├── dnf.log / yum.log — package history (RHEL/Fedora)
├── apt/term.log      — full apt sessions
├── boot.log          — boot output
├── btmp              — failed logins (binary; read with `lastb`)
├── wtmp              — login/logout history (binary; read with `last`)
├── lastlog           — last login per user (binary; read with `lastlog`)
├── faillog           — failed login counts
├── cron.log          — cron activity (some distros)
├── mail.log          — mail server logs (if installed)
├── nginx/            — per-app dir
│   ├── access.log
│   └── error.log
├── apache2/          — same for Apache
├── mysql/
├── postgresql/
└── journal/          — journald binary logs (per-machine)
```

## The most-checked files

### Authentication — `/var/log/auth.log` (Debian) or `/var/log/secure` (RHEL)

```bash
$ sudo tail -f /var/log/auth.log
```

What's logged:
- ssh login attempts (successes + failures)
- sudo invocations (with the command run)
- su sessions
- PAM events

A failed brute-force shows up as a flood of "Failed password for invalid user ..." lines.

### System messages — `/var/log/syslog` (Debian) or `/var/log/messages` (RHEL)

Generic catch-all for daemons that use syslog. tail it during weird system behavior:

```bash
$ sudo tail -f /var/log/syslog
$ sudo grep -i error /var/log/syslog | tail
```

### Kernel — `dmesg` and `/var/log/kern.log`

```bash
$ sudo dmesg                       # current kernel ring buffer
$ sudo dmesg -T                    # human-readable timestamps
$ sudo dmesg -w                    # follow (like tail -f)
$ sudo dmesg -l err,warn           # only errors / warnings
$ sudo dmesg | grep -i "out of memory"
```

dmesg shows kernel messages: hardware init, driver loads, OOM-kills, USB plug events. The "ring buffer" is in-memory and rotates; persistent copies are in `kern.log` and journald.

### Login history — `last`, `lastb`, `lastlog`

```bash
$ last                             # who has logged in (and when)?
$ last -n 20
$ last sakshi                      # only sakshi
$ last reboot                      # boot history

$ sudo lastb                       # FAILED logins (security)
$ lastlog                          # last login time per user
```

### Package history — apt / dnf

```bash
$ grep " install " /var/log/dpkg.log | tail
$ sudo grep " Installed: " /var/log/dnf.log* | tail
```

What was installed today? Last week? Useful when "something broke after I installed X".

### Application logs

Each app writes to its own subdir of `/var/log/`:

```bash
$ sudo tail -f /var/log/nginx/error.log
$ sudo tail -f /var/log/postgresql/postgresql-15-main.log
$ sudo tail -f /var/log/redis/redis-server.log
```

## The "go-to" set of commands when something's wrong

```bash
# 1. Is the host alive and what's load?
uptime
free -h
df -h

# 2. Recent system messages
sudo journalctl --since "10 min ago" -p err -e
sudo dmesg -T | tail
sudo tail -100 /var/log/syslog                # or /var/log/messages

# 3. Failed services
systemctl --failed
systemctl status THE_FAILING_SERVICE

# 4. Specific service logs
sudo journalctl -xeu nginx
sudo tail -200 /var/log/nginx/error.log

# 5. Recent authentication events
sudo tail -50 /var/log/auth.log
sudo lastb | head
```

## Forwarding logs centrally (preview)

In production, you don't read logs on each host — you ship them to a central system:

- **rsyslog → remote syslog**
- **journald-remote**
- **Fluent Bit / Fluentd**
- **Vector**
- **Promtail → Loki**
- Cloud: CloudWatch, Stackdriver, Datadog, Splunk

For a small fleet, journald + rsyslog forwarding is plenty. For a big fleet, use a real log pipeline.

## TL;DR

- `/var/log/auth.log` (or `/var/log/secure`) for SSH/sudo audit.
- `/var/log/syslog` (or `/var/log/messages`) for general system.
- `dmesg -T` for kernel.
- `last` / `lastb` / `lastlog` for login activity.
- App logs live under `/var/log/<app>/`.
- Don't forget `journalctl` — many of the same events are there too.

---

## Practice tasks

1. Show the last 50 lines of your distro's general system log.
2. Find every failed ssh login attempt in the past hour.
3. List who has logged into the system in the last day.
4. Run `dmesg -T | tail`. Read what the kernel was up to recently.
5. What's the most common error pattern in `/var/log/syslog` today? (`grep -i error | sort | uniq -c | sort -rn`)
6. Check `dpkg.log` (or `dnf.log`) for installs from yesterday.

➡️ Next: [Reading & Rotating Logs](02-logrotate.md)
