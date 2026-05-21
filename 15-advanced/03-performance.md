# Performance Tools

When a system is slow, the question is always: **what's the bottleneck — CPU, memory, disk, or network?** Linux has a layered set of tools for finding out.

## The USE method

For each resource, check three things:

- **Utilization** — how busy is it?
- **Saturation** — is there a queue / backlog?
- **Errors** — any failure events?

Resources: CPU, memory, disk, network. The tools below help answer USE per resource.

## CPU

```bash
$ top / htop                     # per-process CPU
$ mpstat -P ALL 1                # per-core utilization
$ vmstat 1                        # `r` column = run queue (saturation)
$ uptime                          # load averages
$ pidstat -u 1                    # per-process CPU
$ sar -u 1 5                      # CPU history with sysstat
$ perf top                        # what kernel/user functions are hot?
```

Signs of CPU bottleneck:
- `top` shows %CPU ~ 100% across cores
- `vmstat` `r` consistently > #cores
- `mpstat` shows one core pegged (single-threaded process)

## Memory

```bash
$ free -h
$ vmstat 1                        # si/so columns = swap activity (saturation)
$ ps aux --sort=-%mem | head
$ pidstat -r 1                    # per-process RSS, page faults
$ slabtop                          # kernel slab cache usage
$ smem                             # nicer per-process memory accounting
$ cat /proc/meminfo
```

Signs of memory pressure:
- `free -h` shows tiny `available`
- `vmstat` shows non-zero `si`/`so`
- dmesg shows OOM killer messages
- swap usage rising over time

## Disk

```bash
$ iostat -xz 1                    # per-device: util%, await (latency), r/s, w/s
$ iotop                            # per-process disk I/O (need install + sudo)
$ pidstat -d 1
$ vmstat 1                         # `bi`/`bo` = blocks in/out
```

Signs of disk bottleneck:
- `iostat -x` shows `%util` near 100%
- `await` (per-IO latency) is high (>10ms for SSD, >30ms for HDD)
- `vmstat`'s `wa` (iowait) % is high

```bash
$ sudo iotop -oP
Total DISK READ : 8.50 M/s | Total DISK WRITE : 12.4 M/s
PID  PRIO USER  DISK READ  DISK WRITE  COMMAND
1234 be/4 mysql 1.2  M/s   8.5  M/s    mysqld
```

## Network

```bash
$ iftop                            # per-flow bandwidth (need install)
$ nethogs                          # per-process bandwidth
$ sar -n DEV 1 5                   # interface stats over time
$ ss -s                             # socket counts
$ tcpdump -i any -nn host X         # ground truth: packets
```

Signs of network bottleneck:
- Interface RX/TX bytes near link capacity
- Lots of retransmissions (`ss -i` shows `retrans:N/...`)
- High `await` on a network mount (NFS)

## `strace` — see syscalls

Whenever "program is doing something but I don't know what," `strace` shows every syscall:

```bash
$ strace -p 1234                       # attach to running PID
$ strace -e openat,read,write -p 1234   # only specific syscalls
$ strace -c -p 1234                     # summary count (Ctrl-C to print)

$ strace -f ./script                    # follow forks
$ strace -tt -p 1234                    # timestamps
```

Output looks scary but is readable: `openat(AT_FDCWD, "/etc/foo", O_RDONLY) = -1 ENOENT`. You can immediately see "ah it's trying to open a file that doesn't exist."

## `ltrace` — library calls

Like `strace` but for shared-library calls:

```bash
$ ltrace ./prog
```

Less common but useful for "what malloc/glibc function is it calling."

## `perf` — sampling profiler

```bash
$ sudo apt install linux-tools-common linux-tools-$(uname -r)

$ sudo perf top                          # live "where is CPU spent?"
$ sudo perf record -F 99 -a -g -- sleep 30
$ sudo perf report                        # interactive flame view

# Per-PID:
$ sudo perf record -F 99 -p 1234 -g -- sleep 30
$ sudo perf report
```

`perf top` is the quickest way to see "what kernel/user functions are hot right now."

## `bpftrace` / `bcc` — eBPF tools

eBPF lets you write tiny programs that run inside the kernel for tracing/observability with minimal overhead. The `bcc` tools (Brendan Gregg's collection) are pre-built one-liners.

```bash
$ sudo apt install bpfcc-tools
# Tools live as /usr/sbin/*-bpfcc

$ sudo opensnoop-bpfcc                   # every file open, system-wide
$ sudo execsnoop-bpfcc                   # every process exec, system-wide
$ sudo biolatency-bpfcc                   # disk IO latency histogram
$ sudo tcpconnect-bpfcc                   # every new TCP connection
$ sudo runqlat-bpfcc                      # CPU run-queue latency
```

These are PRODUCTION-grade observability tools. Worth knowing they exist.

## A "system is slow" recipe

1. `uptime` — what's load? historical?
2. `vmstat 1 5` — CPU vs IO vs swap.
3. `free -h` — RAM pressure?
4. `df -h` — disk full?
5. `iostat -xz 1 3` — disk saturation?
6. `top` or `htop` — top consumers?
7. `pidstat -d 1` — who's doing IO?
8. `strace -p <suspect>` — what's it actually doing?
9. `sudo perf top` — what's burning CPU at the function level?
10. `journalctl -p err --since "10 min ago"` — any errors?

Within a minute or two, you've usually located the bottleneck.

## TL;DR

- USE method: utilization, saturation, errors — per resource.
- CPU → top/htop/mpstat/vmstat/perf.
- Memory → free/vmstat/pidstat/smem.
- Disk → iostat/iotop/pidstat -d.
- Network → iftop/nethogs/sar -n DEV.
- For "what is this process doing?" → strace, perf, eBPF/bcc.

---

## Practice tasks

1. Run the "system is slow" recipe on your box. Note baseline numbers.
2. Generate CPU load (`stress-ng --cpu 2`) and observe what changes in `vmstat`, `top`, `mpstat`.
3. Generate disk load (`dd if=/dev/zero of=/tmp/big bs=1M count=2000 oflag=direct`) and observe `iostat -xz 1`.
4. Use `strace -c sleep 1` to see syscall count.
5. Try `sudo execsnoop-bpfcc` and watch every command launched on your box.
6. Use `perf top` and identify the hottest kernel symbol.

➡️ Section complete! Next: [16 — DevOps Essentials](../16-devops-essentials/)
