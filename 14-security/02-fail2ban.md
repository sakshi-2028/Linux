# fail2ban — Block Brute Force Attacks

If your server has port 22 open to the internet, you're seeing thousands of brute-force SSH attempts daily. fail2ban watches log files for repeated failures and **temporarily blocks** the offender's IP via iptables/nftables/ufw.

## Install

```bash
$ sudo apt install fail2ban         # Debian/Ubuntu
$ sudo dnf install fail2ban         # RHEL/Fedora (needs EPEL)
$ sudo systemctl enable --now fail2ban
```

## Basic concepts

- **Filter** — regex patterns matched against log lines (e.g., "Failed password for invalid user ...").
- **Jail** — a combination of *filter* + *action* + parameters.
- **Action** — what to do on match (e.g., add iptables DROP rule).

Default config lives in `/etc/fail2ban/`. **Don't edit `*.conf` files** (they get overwritten on upgrades). Create `.local` overrides.

## The minimum config

`/etc/fail2ban/jail.local`:

```ini
[DEFAULT]
# Ban time and limits
bantime  = 1h
findtime = 10m
maxretry = 5
backend  = systemd          # use journald instead of file polling

# Whitelist (never ban these)
ignoreip = 127.0.0.1/8 ::1 10.0.0.0/8 192.168.0.0/16

[sshd]
enabled  = true
port     = ssh
maxretry = 5
findtime = 10m
bantime  = 1h
```

Parameters:

- **`maxretry`** — number of failures before banning.
- **`findtime`** — within how long.
- **`bantime`** — how long to ban (1h, 1d, -1 = forever).
- **`backend = systemd`** — read from journald (better on modern systems).

Apply:

```bash
$ sudo systemctl reload fail2ban
$ sudo fail2ban-client status sshd
```

## Useful runtime commands

```bash
$ sudo fail2ban-client status                       # list all jails
$ sudo fail2ban-client status sshd                  # banned IPs for sshd
$ sudo fail2ban-client set sshd unbanip 1.2.3.4     # un-ban manually
$ sudo fail2ban-client set sshd banip 1.2.3.4        # manually ban an IP

$ sudo journalctl -u fail2ban -f                     # live logs
$ sudo tail -f /var/log/fail2ban.log
```

## Other jails worth enabling

fail2ban ships with predefined filters for many services. Enable in `jail.local`:

```ini
[apache-auth]
enabled = true
filter  = apache-auth
logpath = /var/log/apache2/error.log

[nginx-http-auth]
enabled = true
filter  = nginx-http-auth
logpath = /var/log/nginx/error.log

[postfix]
enabled = true

[recidive]                # "repeat offender" — long bans for those banned multiple times
enabled  = true
bantime  = 1w
findtime = 1d
maxretry = 3
```

`recidive` is great: it bans IPs that keep coming back after their initial bans expire, for a much longer time.

## Custom filter

Create `/etc/fail2ban/filter.d/myapp-auth.conf`:

```ini
[Definition]
failregex = ^.*Failed login from <HOST>.*$
ignoreregex =
```

The `<HOST>` token matches any IP. Then add a jail to `jail.local` referencing this filter and the right `logpath`.

## Permanent ban for repeat offenders

```ini
[sshd]
enabled  = true
maxretry = 3
bantime  = 1d

[recidive]
enabled  = true
bantime  = -1      # permanent
findtime = 1d
maxretry = 5
```

## Caveats

- Don't lock yourself out — keep an SSH session open while testing config.
- Make sure your IP is in `ignoreip` if you have a static admin IP.
- fail2ban requires properly working logs; if logs are rotated/empty, it can't see attacks.

## TL;DR

- Watches logs, bans IPs after N failures in M minutes.
- Drop a `jail.local` (don't edit `.conf` files directly).
- Always enable `sshd`. Add `recidive` to catch persistent attackers.
- Manage at runtime with `fail2ban-client status/banip/unbanip`.

---

## Practice tasks

1. Install fail2ban, write a `jail.local` enabling sshd, reload.
2. Confirm `fail2ban-client status sshd` works.
3. From another machine, intentionally fail SSH 6 times in 10 minutes. Confirm your IP is banned.
4. Unban yourself with `fail2ban-client set sshd unbanip ...`.
5. Add `recidive` and `nginx-http-auth` jails.
6. Look at `/var/log/fail2ban.log` to see your action history.

➡️ Next: [SSH Hardening](03-ssh-hardening.md)
