# Inspecting Processes — ps, top, htop

## `ps` — snapshot of processes

`ps` has multiple syntaxes (BSD, SysV, GNU). Most-used invocations:

```bash
$ ps                              # processes in current shell only
$ ps aux                          # ALL processes (BSD syntax) — most common
$ ps -ef                          # ALL processes (SysV syntax) — equally common
$ ps aux | grep nginx             # filter
$ ps -u sakshi                    # only sakshi's processes
$ ps -p 1234                      # specific PID
$ ps --forest                     # tree view (similar to pstree)
```

### Reading `ps aux`

```
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.4 169832 13312 ?        Ss   May20   0:05 /sbin/init
nginx     2451  0.0  0.2  56324  6420 ?        S    May20   0:00 nginx: worker
sakshi    4521  3.2  1.8 765432 92340 pts/0    R+   13:42   0:12 python app.py
```

- **USER** — owner
- **PID** — process ID
- **%CPU** — recent CPU usage
- **%MEM** — resident memory as % of total
- **VSZ** — virtual memory size (KB) — includes mapped but unused
- **RSS** — Resident Set Size (KB) — actual physical RAM in use
- **TTY** — controlling terminal (`?` = none, daemon)
- **STAT** — state (R/S/D/Z/T) + flags (`s` session leader, `+` foreground, `l` multi-threaded, `<` high priority, `N` low)
- **START** — start time
- **TIME** — cumulative CPU time used
- **COMMAND** — command line

### Custom output — `-o`

```bash
$ ps -eo pid,ppid,user,%cpu,%mem,comm --sort=-%cpu | head
$ ps -eo pid,comm,etime,stat --sort=etime
$ ps -eo pid,comm,wchan       # what is each process waiting on?
```

`--sort=-%cpu` = sort by CPU descending. `-mem`, `-rss`, `-start_time` are all valid.

## `top` — live process monitor

Press `top` and you get a live, updating dashboard.

```bash
$ top
```

Top of the screen shows:

```
top - 13:42:11 up 5 days,  6:12,  3 users,  load average: 0.42, 0.31, 0.28
Tasks: 184 total,   1 running, 183 sleeping,   0 stopped,   0 zombie
%Cpu(s):  3.2 us,  1.1 sy,  0.0 ni, 95.6 id,  0.0 wa,  0.0 hi,  0.1 si
MiB Mem :   7872.4 total,    412.5 free,   3201.8 used,   4258.1 buff/cache
```

- **load average** — 1, 5, 15 minute averages of runnable+uninterruptible processes. On an N-core CPU, sustained load > N means saturated.
- **Tasks** — total + by state
- **%Cpu(s)** — us (user), sy (system/kernel), ni (nice), id (idle), **wa (iowait)**, hi/si (hardware/software interrupts)
- **Mem** — used, free, **buff/cache** (filesystem cache — counted as "used" but available to programs)

### Interactive keys inside top

| Key | Effect |
|---|---|
| `q` | quit |
| `P` | sort by CPU |
| `M` | sort by memory |
| `T` | sort by cumulative time |
| `N` | sort by PID |
| `c` | toggle full command line |
| `u` | filter by user |
| `k` | kill a PID (asks PID, then signal) |
| `r` | renice a PID |
| `1` | per-CPU breakdown |
| `H` | show threads |
| `f` | choose fields |

## `htop` — top, but human

```bash
$ sudo apt install htop
$ htop
```

Colorful, mouse-aware, F-keys for actions, easy tree view (F5). Almost always preferred over `top` once you discover it.

| Key | Action |
|---|---|
| F2 | setup |
| F3 | search |
| F4 | filter |
| F5 | tree view |
| F6 | sort by column |
| F9 | send signal (kill) |
| F10 | quit |
| `/` | search |
| `\` | filter |
| `t` | tree mode |
| `H` | toggle user threads |

Highly recommended.

## Other useful tools

### `pgrep` / `pkill` — find / kill by name

```bash
$ pgrep nginx                       # PIDs of all nginx procs
$ pgrep -fl python                  # match full cmdline, show it
$ pgrep -u sakshi                   # only my processes
$ pgrep -P 1234                     # children of PID 1234

$ pkill nginx                       # send default SIGTERM to all nginx
$ pkill -9 nginx                    # SIGKILL
$ pkill -u sakshi                   # kill all of sakshi's processes
```

### `pidof` — get PID by exact name

```bash
$ pidof nginx
2451 2452 2453
```

### `lsof` — list open files (and sockets, and ports)

```bash
$ sudo lsof -p 1234                # everything PID 1234 has open
$ sudo lsof /var/log/syslog        # who has this file open?
$ sudo lsof -i :80                  # what's listening on port 80?
$ sudo lsof -i TCP -sTCP:LISTEN     # all TCP listeners
$ sudo lsof | grep deleted          # files held open after deletion (disk-full root cause)
```

### `fuser` — find what uses a file/dir/port

```bash
$ sudo fuser -v /var/log/syslog
$ sudo fuser -v 80/tcp              # who's on port 80
$ sudo fuser -k 80/tcp              # kill them all
```

### `strace` — trace syscalls

```bash
$ strace ls                          # show every syscall ls makes
$ strace -p 1234                     # attach to running PID
$ strace -c ls                       # summary count of each syscall
$ strace -e openat ls                # only show specific syscalls
```

Indispensable when "why is this program slow/hanging" needs an answer.

## Memory analysis quick tour

```bash
$ free -h
              total        used        free      shared  buff/cache   available
Mem:           7.7Gi       3.1Gi       402Mi       234Mi       4.2Gi       4.1Gi
Swap:          2.0Gi       0.0Ki       2.0Gi
```

`available` is the number that matters — that's RAM that can be made available to a new process without swapping (buff/cache will be evicted if needed).

```bash
$ vmstat 1 5             # virtual memory stats, refresh every 1s, 5 times
$ free -m                # MB
$ cat /proc/meminfo      # everything
```

## TL;DR

- `ps aux` / `ps -ef` for snapshot, `top` / `htop` for live.
- `pgrep`, `pkill`, `pidof` to find/kill by name.
- `lsof` for "who has this file/port open?"
- `free -h` for memory; `vmstat`, `iostat` for deeper perf.
- `strace` to see syscalls when debugging.

---

## Practice tasks

1. Find the top 5 memory-hogging processes.
2. Find the top 5 CPU-hogging processes.
3. Show all processes belonging to your user, in tree form.
4. Use `lsof` to see what is listening on port 22.
5. Find and kill every `sleep` process you started (without affecting other users).
6. Use `strace -c ls` and read the syscall summary.

➡️ Next: [Signals & Killing](03-signals-and-kill.md)
