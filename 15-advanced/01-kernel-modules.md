# Kernel & Modules

## The kernel — what version, where, and how to update

```bash
$ uname -r                  # 6.5.0-21-generic
$ uname -a                  # Linux ubuntu 6.5.0-21-generic #21-Ubuntu SMP x86_64 GNU/Linux
$ cat /proc/version
```

The running kernel lives in `/boot/`:

```bash
$ ls /boot/
vmlinuz-6.5.0-21-generic
initrd.img-6.5.0-21-generic
config-6.5.0-21-generic
System.map-6.5.0-21-generic
grub/
```

- `vmlinuz-<version>` — compressed kernel image.
- `initrd.img` — initial RAM filesystem used during early boot.
- `config-<version>` — what was enabled when this kernel was compiled.
- `System.map` — symbol table for crash debugging.

Kernels are installed via packages just like anything else:

```bash
$ apt list --installed 2>/dev/null | grep linux-image
$ dnf list installed kernel*
```

Removing an older kernel:

```bash
$ sudo apt autoremove --purge                # also cleans old kernels
```

> **Don't delete `/boot/*` manually** — use the package manager. Otherwise you can leave GRUB pointing to a missing file → unbootable.

## Boot process — what happens between power-on and prompt

1. **BIOS / UEFI** — initializes hardware, reads the boot device.
2. **Bootloader (GRUB)** — shows kernel choices, loads selected kernel + initramfs.
3. **Kernel** — initializes drivers, mounts root FS read-only via initramfs.
4. **initramfs** — userspace tools needed to find / mount real root (e.g., LVM, encrypted).
5. **`/sbin/init` (=systemd)** — PID 1; mounts everything, starts services per its targets.
6. **getty / login / display manager** — gives you a prompt or GUI.

`journalctl -b` shows you the full boot log.

## Kernel parameters

Booting parameters can be edited in GRUB temporarily (press `e` at boot menu) or permanently via `/etc/default/grub` then `sudo update-grub`.

Useful examples:

- `quiet splash` — quiet boot (default on desktop distros).
- `init=/bin/bash` — drop straight into bash for emergency recovery.
- `single` or `1` — boot into single-user / rescue mode.
- `nomodeset` — disable kernel mode setting (graphics troubleshooting).

After editing `/etc/default/grub`:

```bash
$ sudo update-grub               # Debian/Ubuntu
$ sudo grub2-mkconfig -o /boot/grub2/grub.cfg     # RHEL
```

## Runtime kernel tuning — `sysctl`

`/proc/sys/` exposes hundreds of tunable kernel parameters as files. `sysctl` is the friendly interface.

```bash
$ sudo sysctl -a | head                                 # all parameters
$ sudo sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 0

$ sudo sysctl -w net.ipv4.ip_forward=1                  # set runtime only
$ sudo sysctl -w vm.swappiness=10
```

To persist across reboots, drop a file under `/etc/sysctl.d/`:

```bash
# /etc/sysctl.d/99-mytuning.conf
net.ipv4.ip_forward = 1
vm.swappiness = 10
fs.file-max = 2097152

$ sudo sysctl --system           # reload all sysctl.d files
```

Common knobs:

| Parameter | Common use |
|---|---|
| `vm.swappiness` | how aggressively to swap (0–100, default 60; lower for servers with lots of RAM) |
| `vm.overcommit_memory` | memory allocation strategy |
| `net.ipv4.ip_forward` | enable IP forwarding (routers, Docker, k8s) |
| `net.core.somaxconn` | max listen() backlog |
| `fs.file-max` | system-wide max open file descriptors |
| `net.ipv4.tcp_keepalive_time` | TCP keepalive timing |

## Kernel modules — loadable drivers

Modules are kernel code you can load and unload without a reboot. Filesystem drivers, hardware drivers, networking modules — all are modules on modern kernels.

```bash
$ lsmod                                  # currently loaded modules
$ lsmod | head
Module                  Size  Used by
nls_iso8859_1          12288  0
overlay               147456  0
ext4                  954368  1
nvme                  53248   2

$ modinfo ext4                            # detailed info about a module
$ sudo modprobe usb_storage               # load a module
$ sudo modprobe -r usb_storage            # unload a module
$ sudo depmod -a                           # rebuild module dependency tree
```

Module config files in `/etc/modprobe.d/` let you blacklist or configure modules:

```
# /etc/modprobe.d/blacklist-bluetooth.conf
blacklist bluetooth
```

Load modules at boot via `/etc/modules-load.d/`:

```
# /etc/modules-load.d/myhardware.conf
i2c-dev
```

## `dmesg` — kernel messages

```bash
$ sudo dmesg -T | tail                  # human-readable timestamps
$ sudo dmesg -w                          # follow
$ sudo dmesg | grep -i error
$ sudo dmesg | grep -i "out of memory"
```

Hardware events, OOM-kills, driver errors — all here.

## Loading a different kernel temporarily

You can choose at boot via the GRUB menu. Or you can `kexec` to a new kernel without a full reboot (advanced, requires `kexec-tools`).

## TL;DR

- Kernel files in `/boot`, installed via packages.
- Boot flow: BIOS/UEFI → GRUB → kernel → initramfs → systemd → user.
- Tune kernel knobs with `sysctl` (live) and `/etc/sysctl.d/*.conf` (persistent).
- Modules with `lsmod` / `modprobe`; blacklist / autoload via `/etc/modprobe.d/` and `/etc/modules-load.d/`.

---

## Practice tasks

1. What kernel version are you on? When was it compiled? (`uname -r`, `/proc/version`)
2. List the 5 largest loaded modules by Size.
3. Check `vm.swappiness` and explain what 60 means.
4. Persistently set `net.ipv4.ip_forward = 1`.
5. Use `dmesg -T` to look for any error messages in the past hour.
6. Read `/etc/default/grub` and identify which params your kernel boots with.

➡️ Next: [Namespaces & cgroups](02-namespaces-cgroups.md)
