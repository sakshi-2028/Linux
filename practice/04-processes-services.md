# Practice — Processes & Services

## Inspecting processes

1. Find the top 5 processes by CPU usage right now.
2. Find the top 5 processes by memory usage.
3. Show the process tree, with PIDs, of every process owned by your user.
4. Find the PID of any running `bash` process owned by you, then look in `/proc/<PID>/` and identify its working directory and command-line args.
5. Use `lsof` to find every process holding `/var/log/syslog` open.
6. Find what process is bound to port 22 (without `lsof`).

## Signals

7. Start `sleep 600 &`. Suspend it. Confirm its state is `T`. Resume it.
8. Start two `sleep` processes. Kill them both with one `pkill` command, but be careful not to affect other users.
9. Send SIGHUP to nginx (or any daemon that supports reload). Confirm via journal that it reloaded without restarting.
10. Why is `kill -9` usually a bad first instinct? Demonstrate by writing a tiny script that traps SIGTERM and cleans up a tempfile.

## Background & foreground

11. Run a long command, then suspend it with Ctrl+Z, resume it in the background, then bring it back to foreground.
12. Start a long task with `nohup`. Log out completely from your shell session. Log back in — is the task still running? Verify.
13. Start `tmux`. Run `htop` inside it. Detach. Reattach.

## systemd — managing services

14. Pick a service like `cron` or `ssh`. Show its status, then stop, start, restart, and reload it. Observe `systemctl status` after each.
15. Disable a service from starting at boot, then re-enable it. What's the difference between disable and mask?
16. Find every failed service on your system: `systemctl --failed`.
17. Tail nginx logs (or any daemon) via `journalctl -fu` in one terminal while triggering events in another.
18. Read the unit file of `cron.service` (or `crond.service`). Identify its `ExecStart`, `Type`, and `User`.

## Write a unit file

19. Create a tiny shell script that echoes the date to `/tmp/heartbeat.log` every second (loop). Write a systemd service that runs it as a non-root user, restarts on failure, and logs to journal. Enable + start it. Tail logs with `journalctl -fu`.

## systemd timers

20. Convert the heartbeat job above into a one-shot service that runs every 2 minutes (via a timer instead of a sleep loop). Verify with `systemctl list-timers`.

## journalctl

21. Find every authentication failure in the last 24 hours.
22. Find every error-level event from the previous boot.
23. Pipe `journalctl -u nginx --since "1 hour ago" -o json` into `jq` and extract only `MESSAGE` fields where `PRIORITY` is `<= 3`.

➡️ Next: [05-networking.md](05-networking.md)
