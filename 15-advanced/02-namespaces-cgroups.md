# Namespaces & cgroups — How Containers Work

A **container** is not magic. It is a regular Linux process with two kernel features applied:

- **Namespaces** — isolation of what the process can SEE (its own PID space, network, mounts, hostname).
- **cgroups (control groups)** — limits on what the process can USE (CPU, RAM, disk I/O, network bandwidth).

Together, they create the illusion of a separate machine while sharing the host kernel. Docker, Podman, LXC, and Kubernetes all build on these primitives.

## Namespaces — types and what each isolates

| Namespace | What it isolates |
|---|---|
| **PID** | process IDs (each ns has its own PID 1) |
| **NET** | interfaces, IP addresses, routing tables, sockets |
| **MNT** | mount points / filesystem view |
| **UTS** | hostname & domain name |
| **IPC** | System V IPC (rare today) |
| **USER** | UID/GID mapping (root inside, unprivileged outside — key for rootless containers) |
| **CGROUP** | the cgroup hierarchy view |
| **TIME** | (newer) system clocks |

You can inspect a process's namespaces:

```bash
$ sudo ls -l /proc/$$/ns/
lrwxrwxrwx 1 ... cgroup -> 'cgroup:[4026531835]'
lrwxrwxrwx 1 ... ipc    -> 'ipc:[4026531839]'
lrwxrwxrwx 1 ... mnt    -> 'mnt:[4026531840]'
lrwxrwxrwx 1 ... net    -> 'net:[4026531969]'
lrwxrwxrwx 1 ... pid    -> 'pid:[4026531836]'
lrwxrwxrwx 1 ... user   -> 'user:[4026531837]'
lrwxrwxrwx 1 ... uts    -> 'uts:[4026531838]'
```

Each number is a namespace ID. Two processes with the same ID share that namespace.

## Make your own namespace — `unshare`

```bash
# A new UTS namespace — change hostname without affecting host
$ sudo unshare --uts bash
# hostname inside this shell
$ hostname inside-ns
$ hostname
inside-ns
$ exit
$ hostname             # back to host's hostname

# A new mount namespace
$ sudo unshare --mount bash
$ mount -t tmpfs none /tmp
# /tmp is now tmpfs ONLY for this shell
$ exit

# A new network namespace
$ sudo ip netns add testns
$ sudo ip netns list
$ sudo ip netns exec testns ip a
1: lo: <LOOPBACK> mtu 65536 ...    # only loopback, fresh interface set
$ sudo ip netns delete testns

# A new PID namespace (you also need --fork & --mount-proc so /proc is sane)
$ sudo unshare --pid --fork --mount-proc bash
$ ps -ef                     # only this shell + ps
$ echo $$                     # PID 1!
```

Combine multiple `--*` flags and you have a "container" in miniature.

## Entering an existing namespace — `nsenter`

```bash
$ sudo nsenter -t <PID> -a       # enter ALL namespaces of process PID
$ sudo nsenter -t <PID> -n        # only network
$ sudo nsenter -t 1 -m -p          # join init's mount + pid namespaces
```

Useful for debugging: "I want to see what this container sees." Just `nsenter` into its PID.

## cgroups — resource limits

cgroups (v2 on modern distros) are a directory tree under `/sys/fs/cgroup/`:

```bash
$ mount | grep cgroup
cgroup2 on /sys/fs/cgroup type cgroup2 ...

$ ls /sys/fs/cgroup/
cgroup.controllers  cgroup.events ...  init.scope  system.slice  user.slice
```

Each directory is a **cgroup** — a set of processes with shared limits. The files in it are the controls:

- `cgroup.procs` — list of PIDs in this cgroup
- `cpu.max` — CPU quota (e.g., `50000 100000` = 50% of one core)
- `memory.max` — memory limit in bytes
- `io.max` — I/O bandwidth limit
- `pids.max` — max number of processes

systemd builds units on top of cgroups: every service unit lives in its own cgroup. Hence `systemd-cgls` and `systemd-cgtop`:

```bash
$ systemd-cgls        # cgroup tree
$ systemd-cgtop        # `top` for cgroups, sorted by CPU/RAM
```

### Constrain a service via systemd

The friendliest way to use cgroups directly is via systemd unit directives:

```ini
[Service]
ExecStart=/usr/bin/myapp
MemoryMax=512M
CPUQuota=50%
TasksMax=200
IOWeight=80
```

After `daemon-reload` and `restart`, the kernel enforces these limits.

### Manual cgroups (v2)

```bash
$ sudo mkdir /sys/fs/cgroup/mygroup
$ echo "+memory +cpu" | sudo tee /sys/fs/cgroup/cgroup.subtree_control      # enable controllers
$ echo "200M" | sudo tee /sys/fs/cgroup/mygroup/memory.max
$ echo "50000 100000" | sudo tee /sys/fs/cgroup/mygroup/cpu.max          # 50%

$ sudo bash -c 'echo $$ > /sys/fs/cgroup/mygroup/cgroup.procs'   # put current shell into mygroup
# Now memory is capped at 200M and CPU at half a core for this shell + children
```

## Why this matters

- **Containers** = namespaces + cgroups + an `overlayfs` mount + a stripped image.
- **Kubernetes** schedules pods (groups of containers) → each pod's containers share PID + network namespaces.
- **systemd** uses cgroups to isolate every service. That's why `systemctl status nginx` can show "Memory: 12M" — it knows the cgroup totals.

## Putting it together — a hand-built micro-container

```bash
# Run a shell isolated from the host
sudo unshare --pid --fork --mount-proc --uts --net --ipc bash
hostname container-1
ps -ef                       # only this shell + ps
mount -t tmpfs none /tmp
exit
```

Add a chroot of a stripped distro image and you've reinvented Docker (poorly, but instructively).

## TL;DR

- **Namespaces** isolate what a process sees.
- **cgroups** limit what a process uses.
- Modern Linux uses cgroup v2 (one unified hierarchy under `/sys/fs/cgroup/`).
- systemd makes cgroups easy: `MemoryMax=`, `CPUQuota=`, etc. in unit files.
- Docker/containers/Kubernetes are layers on top of these primitives.

---

## Practice tasks

1. Run `unshare --pid --fork --mount-proc bash` and confirm you are PID 1 inside.
2. Create a network namespace, list its interfaces, then delete it.
3. Use `nsenter` to peek inside another process's namespaces.
4. Inspect a systemd service's cgroup via `systemd-cgls`.
5. Add `MemoryMax=256M` to a unit file and reload. Verify with `systemctl status` (Memory line).
6. (Advanced) Manually create a cgroup, set a CPU limit, run a stress test inside it.

➡️ Next: [Performance Tools](03-performance.md)
