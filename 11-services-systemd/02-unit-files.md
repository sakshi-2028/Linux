# Writing Unit Files

To make your own daemon start at boot, restart on crash, and integrate with `journalctl` — write a **unit file**. systemd then manages it as a first-class citizen.

## Where unit files live

| Path | Purpose |
|---|---|
| `/usr/lib/systemd/system/` | shipped by packages — don't edit |
| `/etc/systemd/system/` | local admin overrides / your own units |
| `~/.config/systemd/user/` | per-user units |

Files in `/etc/` override files in `/usr/lib/`. Anything you write yourself goes in `/etc/systemd/system/`.

## Minimal service unit

`/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My App
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/myapp
Restart=on-failure
RestartSec=5
User=myapp
Group=myapp

[Install]
WantedBy=multi-user.target
```

Enable & start:

```bash
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now myapp.service
$ systemctl status myapp
```

## The three sections, explained

### `[Unit]` — metadata and dependencies

```ini
[Unit]
Description=My App
Documentation=https://github.com/me/myapp
After=network-online.target postgresql.service
Wants=postgresql.service
Requires=mountpoint-mounted.mount
ConditionPathExists=/etc/myapp/config.yml
```

- **`After=`** — start AFTER these (ordering, not dependency).
- **`Wants=`** — soft dependency. Start them if you can, but don't fail if they aren't running.
- **`Requires=`** — hard dependency. If these fail, we fail too.
- **`Conditions*=`** — only run if condition is true (don't fail otherwise).

### `[Service]` — how to run

```ini
[Service]
Type=simple
ExecStart=/usr/local/bin/myapp --config /etc/myapp/config.yml
ExecReload=/bin/kill -HUP $MAINPID
ExecStop=/bin/kill -TERM $MAINPID
Restart=on-failure
RestartSec=5s
StartLimitBurst=3
StartLimitIntervalSec=60
User=myapp
Group=myapp
WorkingDirectory=/var/lib/myapp
Environment="LOG_LEVEL=info"
EnvironmentFile=/etc/myapp/env
StandardOutput=journal
StandardError=journal
```

#### `Type=`

| Value | Use when |
|---|---|
| `simple` (default) | your binary stays in the foreground and IS the main process |
| `exec` | like simple, but systemd waits until exec() succeeds |
| `forking` | your binary daemonizes (forks then parent exits) — older daemons |
| `oneshot` | run once and exit (use for setup tasks); pair with `RemainAfterExit=yes` |
| `notify` | the service notifies systemd when ready (via sd_notify) |
| `dbus` | service is dbus-activated |

Most modern apps should run as `simple` and NOT daemonize — let systemd handle process management.

#### `Restart=`

| Value | Effect |
|---|---|
| `no` | never restart |
| `on-failure` | restart only if exit code != 0 or killed by signal |
| `on-abnormal` | only on signal/timeout, NOT on clean exit failure |
| `always` | restart no matter how it exited |

`Restart=on-failure` + `RestartSec=5` is the typical "respawn my daemon" pattern.

#### Sandboxing / security (recommended for any production service)

```ini
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
PrivateDevices=true
ReadWritePaths=/var/lib/myapp /var/log/myapp
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX
LockPersonality=true
RestrictRealtime=true
MemoryDenyWriteExecute=true
CapabilityBoundingSet=
AmbientCapabilities=
```

This shrinks the service's blast radius significantly. systemd has many more options — see `man systemd.exec`.

### `[Install]` — what happens on `systemctl enable`

```ini
[Install]
WantedBy=multi-user.target
```

`WantedBy=multi-user.target` means "include me when multi-user.target boots." This is what `enable` actually does — creates a symlink under `multi-user.target.wants/`.

For services that should run only when a user is graphically logged in, use `default.target` (user instance).

## Editing & overrides — without forking the upstream file

When a package ships `/usr/lib/systemd/system/nginx.service` and you want to tweak it, **don't edit that file** (it'll be overwritten by package updates). Use a drop-in:

```bash
$ sudo systemctl edit nginx
# Opens an editor with an empty file at /etc/systemd/system/nginx.service.d/override.conf
```

Add only what you want to override:

```ini
[Service]
LimitNOFILE=65535
Environment="PASSENGER_ENABLED=on"
```

Save → systemd auto-reloads. Verify with:

```bash
$ systemctl cat nginx        # shows base + overrides
```

Remove the override with `sudo systemctl revert nginx`.

## A realistic example — a Python web app

`/etc/systemd/system/myweb.service`:

```ini
[Unit]
Description=MyWeb Python App
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
Type=simple
User=myweb
Group=myweb
WorkingDirectory=/opt/myweb
EnvironmentFile=/etc/myweb/env
ExecStart=/opt/myweb/venv/bin/gunicorn -b 0.0.0.0:8000 app:app
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal
KillSignal=SIGTERM
TimeoutStopSec=30

# Sandboxing
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/var/log/myweb

[Install]
WantedBy=multi-user.target
```

```bash
$ sudo useradd -r -s /usr/sbin/nologin myweb
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now myweb
$ systemctl status myweb
$ journalctl -fu myweb
```

## Socket activation — start on demand

You can have systemd listen on a port and only start the service when a connection arrives.

`/etc/systemd/system/myapp.socket`:

```ini
[Unit]
Description=MyApp Socket

[Socket]
ListenStream=8080
Accept=no

[Install]
WantedBy=sockets.target
```

Then a matching `myapp.service` reads the socket FD from systemd. Useful for low-traffic services (saves RAM).

## Validating before reload

```bash
$ sudo systemd-analyze verify /etc/systemd/system/myapp.service
```

Will warn about deprecated keys, missing After=, etc.

## TL;DR

- Unit file lives in `/etc/systemd/system/<name>.service`.
- Three sections: `[Unit]`, `[Service]`, `[Install]`.
- `Type=simple`, `Restart=on-failure`, `User=`, sandboxing options.
- `daemon-reload` after every unit edit; `enable --now` to start + persist.
- Tweak packaged units via `systemctl edit` (drop-ins), not by editing the original.

---

## Practice tasks

1. Write a unit file for a simple script: it just echoes the date to a log every minute (sleep loop). Make it restart on failure.
2. `systemctl edit nginx` and add a drop-in setting `LimitNOFILE=65535`. Verify with `systemctl cat nginx`.
3. Use `systemd-analyze verify` on your custom unit.
4. Add sandboxing options (`ProtectSystem=strict`, `PrivateTmp=true`, …) to a service.
5. Make a `Type=oneshot` service that runs a setup script at boot and stays "active" afterwards.

➡️ Next: [journalctl](03-journalctl.md)
