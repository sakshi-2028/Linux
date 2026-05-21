# Process Basics

## What is a process?

A **process** is an instance of a running program. It has:

- A **PID** (Process ID) — a unique number.
- A **PPID** (Parent PID) — the process that started it.
- A user owner (UID) and group (GID).
- Memory (RAM allocation).
- Open file descriptors (stdin/stdout/stderr + open files).
- A current working directory.
- An environment (env vars).
- A state (`R` running, `S` sleeping, `D` uninterruptible sleep, `Z` zombie, `T` stopped).

## The process tree

Every process is started by another process. The very first one is **PID 1** — `init` or, on modern Linux, `systemd`. Everything else is a descendant.

```bash
$ pstree                    # tree view of all processes
$ pstree -p                 # with PIDs
$ pstree -u                 # with users
$ pstree sakshi             # just one user's tree
```

```
systemd(1)
├── sshd(820)
│   └── sshd(2451)─┬─bash(2452)
│                   └─grep(2500)
├── nginx(900)
└── ...
```

## fork() and exec() — how processes are born

When a shell runs a command:

1. **fork()** — the shell duplicates itself, creating a child process (a clone).
2. **exec()** — the child replaces its own program with the target binary.
3. The shell **wait()s** for the child to finish.

This is the "fork-exec" pattern. It's why every shell command is a separate process.

```bash
$ bash               # spawn a new shell
$ echo $$            # PID of current shell
$ echo $PPID         # PID of the parent shell
$ exit
```

`$$` is your shell's PID. `$BASHPID` is identical for bash.

## States — `R`, `S`, `D`, `Z`, `T`

| State | Meaning |
|---|---|
| `R` | Running or runnable (waiting for CPU) |
| `S` | Sleeping (waiting for an event — usually I/O) |
| `D` | Uninterruptible sleep (usually disk I/O — can't be killed normally) |
| `Z` | Zombie — process finished, but parent hasn't `wait`ed |
| `T` | Stopped (e.g., by Ctrl+Z) |

Zombies are not dangerous individually but indicate a buggy parent that isn't reaping children. Many zombies = bug somewhere.

## Foreground vs background

A command runs in the **foreground** by default — the shell waits for it before returning the prompt.

Run in background by appending `&`:

```bash
$ sleep 100 &
[1] 4521              # job number, PID
$ jobs
[1]+  Running   sleep 100 &
$ fg %1               # bring job 1 to foreground
$ Ctrl+Z              # suspend (state = T)
[1]+  Stopped   sleep 100
$ bg %1               # resume in background
$ jobs                # list jobs in this shell
$ kill %1             # kill by job number
```

## Detached processes — surviving logout

By default, when you log out of a shell, the shell sends `SIGHUP` to its jobs — and they die. To make a process survive logout:

### Option 1: `nohup`

```bash
$ nohup ./long_running.sh &
[1] 5512
nohup: ignoring input and appending output to 'nohup.out'
```

`nohup` ignores SIGHUP. Stdout/stderr go to `nohup.out` by default.

### Option 2: `disown`

After starting a job with `&`, detach it:

```bash
$ ./long.sh &
$ disown -h %1            # remove from shell's job table; SIGHUP no longer reaches it
```

### Option 3 (best): `screen` or `tmux`

Terminal multiplexers — they run a persistent shell on the server that survives your SSH disconnect. You re-attach later. Far better than `nohup` for any real work.

```bash
# tmux quickstart
$ tmux                                # start a new session
# ... run anything you want ...
# Ctrl+B then D = detach (session keeps running)
$ tmux ls                             # list sessions
$ tmux attach -t 0                    # re-attach

# screen quickstart
$ screen
$ Ctrl+A then D = detach
$ screen -ls                          # list
$ screen -r                           # re-attach
```

> **Real-world rule:** Anything that takes longer than 30 seconds on an SSH session — run it in tmux/screen. If your Wi-Fi blips, you don't lose the work.

### Option 4 (for services): `systemd`

For permanent long-running services, don't use nohup — write a systemd unit file. See [11 — Services & systemd](../11-services-systemd/).

## Inspect a single process

`/proc/<pid>/` exposes everything about a running process:

```bash
$ pidof nginx                    # find PID by name
$ pgrep nginx                    # same idea
$ pgrep -fl nginx                # show full cmdline

$ cat /proc/<PID>/cmdline        # how it was started (NULs between args)
$ cat /proc/<PID>/status         # human-readable status
$ ls -l /proc/<PID>/cwd          # current working dir (symlink)
$ ls -l /proc/<PID>/exe          # the binary
$ ls /proc/<PID>/fd/             # open file descriptors
$ cat /proc/<PID>/environ | tr '\0' '\n'   # env vars
```

This is how tools like `ps` and `htop` get their data.

## Niceness — CPU priority

Each process has a "niceness" value from **-20** (highest priority) to **19** (lowest). Default = 0. Only root can decrease nice value (make a process higher priority).

```bash
$ nice -n 10 ./script.sh             # start with niceness 10 (lower priority)
$ renice 5 -p 1234                    # change niceness of running PID
$ renice -n 5 -p 1234                 # equivalent (newer syntax)
```

## TL;DR

- Process = running program, with a PID, parent PPID, state, owner.
- PID 1 is `systemd` (or `init`).
- `&` runs in background; `fg`/`bg`/`jobs` manage them.
- Use `tmux` or `screen` to survive SSH disconnects.
- For permanent services, write a systemd unit (next section).

---

## Practice tasks

1. Run `pstree -p` and trace your shell back to PID 1.
2. Start `sleep 1000 &`. Find its PID with `jobs` and with `pgrep`.
3. Suspend it with Ctrl+Z. Show its state in `ps`. Resume it with `bg`.
4. Run `tmux`, run `top` inside it, detach with `Ctrl+B D`, re-attach with `tmux attach`.
5. Look in `/proc/$$/` and explore what's there.
6. Start a long-running command with `nohup`. Log out and back in. Verify it's still running.

➡️ Next: [Inspecting Processes](02-ps-top-htop.md)
