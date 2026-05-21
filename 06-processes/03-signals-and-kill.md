# Signals & Killing

A **signal** is a message the kernel delivers to a process telling it to do something — usually to stop. Despite the name, `kill` does NOT necessarily kill — it just *sends a signal*.

## The common signals

| Number | Name | Default action | When you send it |
|---|---|---|---|
| 1 | SIGHUP | terminate | "hang up" — terminal closed; many daemons reload config |
| 2 | SIGINT | terminate | Ctrl+C |
| 3 | SIGQUIT | core dump + terminate | Ctrl+\ |
| 9 | **SIGKILL** | terminate (uncatchable) | nuclear option — process *cannot* refuse |
| 11 | SIGSEGV | core dump | segmentation fault (the program crashed) |
| 15 | **SIGTERM** | terminate | polite "please shut down" — default for `kill` |
| 17 | SIGCHLD | ignore | a child changed state |
| 18 | SIGCONT | continue | resume a stopped process |
| 19 | SIGSTOP | stop (uncatchable) | freeze the process |
| 20 | SIGTSTP | stop | Ctrl+Z — the *catchable* "please pause" |

```bash
$ kill -l            # list all signals
```

## `kill` command

```bash
$ kill 1234                # SIGTERM (15) by default
$ kill -15 1234            # explicit SIGTERM
$ kill -TERM 1234          # name form
$ kill -9 1234             # SIGKILL — last resort
$ kill -HUP 1234           # SIGHUP — most daemons reload their config
$ kill -STOP 1234          # freeze the process
$ kill -CONT 1234          # resume it
$ kill -0 1234             # signal 0 — checks if PID exists, sends nothing
```

### The graceful shutdown ritual

Always try SIGTERM first. Wait a few seconds. Only escalate to SIGKILL if it ignores you.

```bash
$ kill 1234
$ sleep 5
$ kill -0 1234 && kill -9 1234       # still alive? force-kill
```

## Why `kill -9` is bad first instinct

`SIGKILL` (and `SIGSTOP`) are the only signals a process **cannot catch or block**. They are delivered by the kernel directly. The process gets no chance to:

- finish writing buffered data to disk → **data loss possible**
- release locks / temp files → can leave the system in inconsistent state
- close database connections cleanly → connection pool issues, replicas may lag
- inform child processes → orphans

SIGTERM, by contrast, can be handled. Most well-written daemons have a signal handler that flushes data, removes pid files, closes sockets, then exits cleanly.

**Reach for `-9` only when `-15` was ignored.**

## `killall` — kill by name

```bash
$ killall nginx                    # SIGTERM all processes named "nginx"
$ killall -9 stuck                 # SIGKILL all "stuck"
$ killall -u sakshi                # all processes belonging to sakshi
```

> **Gotcha:** On Solaris, `killall` kills EVERY process — it does what its name says. On Linux it kills by name. Don't get confused on a mixed-OS environment.

## `pkill` — like killall but with patterns

```bash
$ pkill nginx                      # like killall nginx
$ pkill -f "python app.py"         # match full command line
$ pkill -u sakshi -9               # SIGKILL all of sakshi's procs (DON'T while logged in as sakshi)
$ pkill -P 1234                    # children of PID 1234
```

`pkill -f` is often the right tool when you want to kill "that one Python script" without affecting other Pythons.

## Sending SIGHUP for "reload config" (without restart)

Many daemons (nginx, sshd, syslog, postfix, hostapd, …) re-read their config on SIGHUP without dropping connections. Faster + safer than a full restart.

```bash
$ sudo nginx -t                   # validate config first
$ sudo kill -HUP $(cat /run/nginx.pid)
# or
$ sudo systemctl reload nginx     # systemd preferred way; same idea
```

## Trapping signals in your own scripts

Bash lets you catch signals with `trap`:

```bash
#!/usr/bin/env bash

cleanup() {
    echo "Cleaning up..."
    rm -f /tmp/lockfile
    exit 0
}

trap cleanup SIGINT SIGTERM EXIT

# ... your main script ...
```

Common pattern: ensure tempfiles are removed even if the script is interrupted.

## Stopping and resuming — Ctrl+Z, fg, bg

```bash
$ vim file.txt
# Ctrl+Z   → suspends vim, returns to shell. vim's state = T.
$ jobs
[1]+ Stopped     vim file.txt
$ fg %1                              # back into vim
```

Useful when you want to "peek out" of an editor to run a quick command without quitting.

## `wait` — wait for a background process

In scripts:

```bash
$ long_task &
$ PID=$!                  # PID of last backgrounded
$ wait $PID
$ echo "It finished with exit code $?"
```

## TL;DR

- `kill` sends signals. SIGTERM (15) is polite, SIGKILL (9) is uncatchable.
- Always try SIGTERM first. Use SIGKILL only when truly stuck.
- SIGHUP to many daemons means "reload config."
- `pkill`, `killall` for name-based killing. `pkill -f` matches full cmdline.
- `trap` in bash to clean up on Ctrl+C / exit.

---

## Practice tasks

1. Start `sleep 600 &`. Send it SIGSTOP. Confirm state. Send SIGCONT.
2. Send SIGTERM. Did it stop? If not, try SIGKILL.
3. Write a bash script that creates a temp file and traps SIGINT to delete it.
4. Reload nginx config without restarting nginx (need a test machine).
5. Find every `node` process and send SIGTERM. Use `pkill -f` to be safe.
6. What happens if you `kill -9` PID 1?

➡️ Section complete! Next: [07 — Package Management](../07-package-management/)
