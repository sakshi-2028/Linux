# Cheatsheet — Processes & Signals

## See processes

```bash
ps aux                    # all processes (BSD style)
ps -ef                    # all processes (SysV style)
ps aux | grep nginx
ps -u sakshi              # by user
ps --forest               # tree
pstree -p                 # tree with PIDs

top                       # live
htop                      # better top (install separately)
```

## Top consumers

```bash
ps -eo pid,user,%cpu,%mem,comm --sort=-%cpu | head
ps -eo pid,user,%cpu,%mem,comm --sort=-%mem | head
```

## Find / target processes

```bash
pidof nginx                # PIDs by exact name
pgrep nginx                # PIDs by name (substring/regex)
pgrep -fl python          # match full cmdline + show it
pgrep -u sakshi            # by user
pgrep -P 1234              # children of PID

sudo lsof -p 1234          # what does PID 1234 have open
sudo lsof -i :80           # who has port 80
sudo lsof | grep deleted   # deleted-but-open files

cat /proc/<pid>/cmdline | tr '\0' ' '
ls -l /proc/<pid>/cwd      # working dir
ls /proc/<pid>/fd/         # open file descriptors
```

## Signals & kill

| Sig | Name | Default | Use |
|---|---|---|---|
| 1 | SIGHUP | terminate | reload config (many daemons) |
| 2 | SIGINT | terminate | Ctrl+C |
| 9 | SIGKILL | uncatchable terminate | last resort |
| 15 | SIGTERM | terminate | polite stop (default) |
| 18 | SIGCONT | continue | resume |
| 19 | SIGSTOP | uncatchable stop | freeze |

```bash
kill 1234                  # SIGTERM (15) by default
kill -9 1234               # SIGKILL — only when stuck
kill -HUP 1234             # reload config
kill -0 1234               # check if PID exists (no signal sent)

killall nginx              # by exact name
pkill -f "python app.py"   # by cmdline pattern
pkill -u sakshi -9         # all of sakshi's procs (careful)
```

## Background / foreground

```bash
sleep 100 &                # run in background
jobs                       # list this shell's jobs
fg %1                      # bring job 1 to foreground
bg %1                      # resume in background
Ctrl+Z                     # suspend foreground job

nohup ./long.sh &          # survive logout (output → nohup.out)
disown -h %1               # detach from shell

tmux new -s work           # better: terminal multiplexer
tmux attach -t work
# Inside tmux: Ctrl+B then D to detach
```

## Memory + load

```bash
free -h
vmstat 1
uptime                    # load averages: 1, 5, 15 min
htop                       # F2 for setup, F5 tree, F9 kill, F10 quit
```

## Trace / profile

```bash
strace -p 1234              # all syscalls
strace -c ./prog             # syscall summary
strace -e openat,read ls    # specific syscalls

sudo perf top               # what's hot
sudo perf record -F 99 -ag -- sleep 10 && sudo perf report
```
