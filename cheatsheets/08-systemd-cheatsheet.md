# Cheatsheet — systemd & journalctl

## Services

```bash
sudo systemctl start NAME
sudo systemctl stop NAME
sudo systemctl restart NAME
sudo systemctl reload NAME              # signal config reload
sudo systemctl reload-or-restart NAME
sudo systemctl enable NAME              # at boot
sudo systemctl disable NAME
sudo systemctl enable --now NAME        # both
sudo systemctl is-active NAME
sudo systemctl is-enabled NAME
sudo systemctl mask NAME                # permanently unavailable
sudo systemctl unmask NAME

systemctl status NAME                   # state + recent logs
systemctl cat NAME                      # show unit file
systemctl show NAME                     # all properties
systemctl show NAME -p MainPID,ExecStart

systemctl --failed                      # all failed units
systemctl list-units --type=service
systemctl list-unit-files --type=service
systemctl list-timers
systemctl list-dependencies NAME
```

## After editing a unit file

```bash
sudo systemctl daemon-reload
sudo systemctl restart NAME

sudo systemctl edit NAME                # drop-in override
sudo systemctl cat NAME                 # confirm
sudo systemctl revert NAME              # remove the override
```

## journalctl

```bash
journalctl                              # all
journalctl -e                           # jump to end
journalctl -r                           # newest first
journalctl -n 100                       # last 100
journalctl -f                           # follow (tail -f)

journalctl -u NAME                      # specific service
journalctl -u NAME -f                   # follow it
journalctl -u NAME -n 200
journalctl -xeu NAME                    # explain + extended (the magic combo)

journalctl --since "1 hour ago"
journalctl --since "today" --until "now"
journalctl -p err                       # priority err or worse (emerg|alert|crit|err|warning|notice|info|debug)
journalctl -k                           # kernel only (like dmesg)
journalctl -b                           # current boot
journalctl -b -1                        # previous boot
journalctl --list-boots
journalctl _PID=1234
journalctl _COMM=sshd

journalctl --disk-usage
sudo journalctl --vacuum-time=2weeks
sudo journalctl --vacuum-size=500M
```

## Targets (runlevels)

```bash
systemctl get-default                   # current default
sudo systemctl set-default multi-user.target    # text mode at boot
sudo systemctl set-default graphical.target     # GUI at boot
sudo systemctl isolate rescue.target            # drop into rescue mode now

sudo systemctl reboot
sudo systemctl poweroff
sudo systemctl suspend
```

## Boot analysis

```bash
systemd-analyze
systemd-analyze blame              # what's slow at boot
systemd-analyze critical-chain
systemd-analyze plot > boot.svg    # nice visualization
```

## Minimal unit file template

```ini
[Unit]
Description=My App
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/run
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal

# Sandboxing
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/var/lib/myapp

[Install]
WantedBy=multi-user.target
```

## Timer template

```ini
# myjob.timer
[Unit]
Description=Run myjob daily

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true
RandomizedDelaySec=600

[Install]
WantedBy=timers.target
```

```bash
systemd-analyze calendar "*-*-* 03:00:00"   # test calendar spec
```
