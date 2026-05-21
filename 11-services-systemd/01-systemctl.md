# systemctl — Managing Services

`systemd` runs as PID 1 and manages **units** — services, sockets, timers, mounts, devices, targets. `systemctl` is the command to control them.

## The most-used commands

```bash
$ systemctl status nginx                 # is nginx running? recent log lines?
$ sudo systemctl start nginx             # start
$ sudo systemctl stop nginx              # stop
$ sudo systemctl restart nginx           # stop + start
$ sudo systemctl reload nginx            # signal config reload (no full restart)
$ sudo systemctl reload-or-restart nginx # reload if possible, else restart

$ sudo systemctl enable nginx            # start at boot
$ sudo systemctl disable nginx           # don't start at boot
$ sudo systemctl enable --now nginx      # enable AND start right now
$ sudo systemctl is-enabled nginx
$ sudo systemctl is-active nginx
```

### `enable` vs `start` — different things!

- `start` — start the service **right now**.
- `enable` — set the service to **start automatically at boot**.

You need BOTH for a service to start now AND survive reboot. Hence the convenience `enable --now`.

## Listing units

```bash
$ systemctl list-units                            # active units (loaded + running)
$ systemctl list-units --type=service             # only services
$ systemctl list-units --type=service --state=failed   # failed only
$ systemctl list-units --state=running

$ systemctl list-unit-files                       # ALL unit files (enabled/disabled state)
$ systemctl list-unit-files --type=service
```

## Inspecting a unit

```bash
$ systemctl status nginx                          # short status + recent logs
$ systemctl cat nginx                              # show the unit file
$ systemctl show nginx                             # all properties (verbose)
$ systemctl show nginx --property=ExecStart,Restart,User

$ systemctl list-dependencies nginx                # what nginx depends on / requires
```

`systemctl status` output highlights:

```
● nginx.service - A high performance web server
   Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
   Active: active (running) since Wed 2026-05-21 12:34:11 IST; 4h ago
   Main PID: 1023 (nginx)
   Tasks: 5 (limit: 4915)
   CGroup: /system.slice/nginx.service
           ├─1023 nginx: master process /usr/sbin/nginx
           └─1024 nginx: worker process
May 21 12:34 myhost nginx: ...
```

- **Loaded** — unit file path + boot-time state.
- **Active** — current runtime state.
- **Main PID** — the process tree root.
- **CGroup** — every process spawned by the service (helpful when "did nginx fork something I should worry about?")

## Failures and how to investigate

```bash
$ systemctl --failed                              # list all failed units
$ systemctl status nginx                           # see why it failed
$ journalctl -u nginx -n 50 --no-pager            # last 50 lines of its logs
$ journalctl -xeu nginx                            # explain (recent + extended help)
```

Common reasons services fail:
- Bad config file
- Port already in use
- File / directory permission issue
- Dependency not started

## Masking — make a unit permanently unavailable

```bash
$ sudo systemctl mask nginx        # symlinks unit file to /dev/null — cannot be started
$ sudo systemctl unmask nginx
```

Useful for daemons you never want running on a particular host (e.g., disabling Bluetooth on a server).

## Targets — runlevel equivalents

A **target** is a unit grouping. Booting "into a target" runs all the units the target depends on. The two you care about:

- `multi-user.target` — text-mode multi-user (servers default to this).
- `graphical.target` — desktop / X / GUI.

```bash
$ systemctl get-default                            # current default target
$ sudo systemctl set-default multi-user.target     # disable GUI at boot

$ sudo systemctl isolate rescue.target             # drop into rescue mode (single user) NOW
$ sudo systemctl isolate multi-user.target         # back to multi-user
```

Other useful targets: `rescue.target`, `emergency.target`, `default.target` (alias to current default), `reboot.target`, `poweroff.target`.

## Stopping/starting the whole system

```bash
$ sudo systemctl reboot
$ sudo systemctl poweroff
$ sudo systemctl suspend
$ sudo systemctl hibernate
$ sudo systemctl halt
```

Same as `reboot`, `shutdown -h now`, etc. — different paths to the same thing.

## Service uptime and resource usage

```bash
$ systemd-analyze                  # total boot time
$ systemd-analyze blame            # which units took longest at boot
$ systemd-analyze critical-chain   # longest blocking chain
$ systemctl status nginx           # shows Tasks, Memory if available
```

## Per-user systemd

systemd also runs a per-user instance. Drop user-scoped units under `~/.config/systemd/user/`:

```bash
$ systemctl --user status pulseaudio
$ systemctl --user start my-script.service
$ systemctl --user enable --now my-timer.timer
```

User services don't auto-start unless `loginctl enable-linger <user>` is set (so they run even when the user isn't logged in — useful on servers).

## When you edit a unit file

After modifying or creating a unit file:

```bash
$ sudo systemctl daemon-reload    # reread unit files
$ sudo systemctl restart nginx
```

`daemon-reload` is required for changes to **the unit file itself** to take effect — `restart` alone won't notice the change.

## TL;DR

- `systemctl start/stop/restart/reload SERVICE` for runtime control.
- `systemctl enable --now SERVICE` to also start at boot.
- `systemctl status SERVICE` first, `journalctl -xeu SERVICE` second when things break.
- After editing unit files: `daemon-reload`, then restart.

---

## Practice tasks

1. List all running services.
2. Find any services in a failed state.
3. Pick a service (e.g., `cron`, `ssh`, `nginx`). Stop, start, restart, reload — observe `status` at each step.
4. Disable a service from auto-starting at boot. Re-enable it.
5. `systemd-analyze blame` — find the 3 slowest things at boot.
6. Open the unit file of `cron` (or `cron.service`) and read it.

➡️ Next: [Writing unit files](02-unit-files.md)
