# Filesystem Hierarchy Standard (FHS)

On Windows, drives have letters (`C:`, `D:`). On Linux, there are no drive letters. Everything starts from a single root directory called `/`. All other storage devices, USB drives, network shares — they all get "mounted" somewhere inside `/`.

```
/
├── bin   → essential user commands (ls, cp, cat...)
├── boot  → bootloader, kernel, initramfs
├── dev   → device files (disks, terminals, USBs)
├── etc   → system-wide configuration
├── home  → user home directories
├── lib   → essential shared libraries
├── media → auto-mounted removable media (USBs)
├── mnt   → manually mounted filesystems
├── opt   → optional / third-party software
├── proc  → virtual: running processes, kernel info
├── root  → root user's home dir (NOT same as /)
├── run   → runtime state (PIDs, sockets)
├── sbin  → system binaries (need root)
├── srv   → service data (web, ftp)
├── sys   → virtual: kernel & hardware info
├── tmp   → temporary files (cleared on reboot)
├── usr   → most installed programs and data
└── var   → variable data: logs, mail, databases
```

This layout is defined by a standard called the **Filesystem Hierarchy Standard (FHS)**. Every well-behaved Linux distro follows it. Let's go through each directory.

## The directories you will touch every day

### `/etc` — Configuration files
Pronounced "et-cee" or "etcetera". **System-wide configuration** lives here as plain text files.

```
/etc/hostname        → this machine's name
/etc/hosts           → static name → IP mappings (like /etc/hosts on Windows)
/etc/passwd          → user accounts (no passwords here, despite the name)
/etc/shadow          → encrypted user passwords (root-only)
/etc/group           → user groups
/etc/fstab           → filesystems to mount at boot
/etc/ssh/sshd_config → SSH server config
/etc/nginx/          → nginx web server config
/etc/systemd/        → systemd unit files
```

If a Linux program has configuration, it almost always lives somewhere under `/etc`. Knowing this lets you walk into a new server and find the knobs.

### `/home` — User data
Each user has a subfolder here: `/home/sakshi`, `/home/raj`, etc. This is where you put **your** documents, code, downloads, and dotfiles (`.bashrc`, `.gitconfig`).

```
$ cd ~              # ~ is shorthand for $HOME = /home/sakshi
$ ls -la
drwxr-xr-x sakshi  Documents/
drwxr-xr-x sakshi  Downloads/
-rw-r--r-- sakshi  .bashrc
-rw-r--r-- sakshi  .gitconfig
```

### `/var` — "Variable" files that grow and change
The opposite of `/etc` (which is static config). `/var` holds files that grow over time.

```
/var/log/           → log files (syslog, auth.log, nginx/access.log...)
/var/mail/          → user mail spools
/var/spool/cron/    → cron jobs per user
/var/lib/mysql/     → MySQL database files
/var/cache/         → cached data (apt downloads, etc.)
/var/www/           → traditionally where web sites live
```

When you debug a server problem, **the first stop is `/var/log`**.

### `/tmp` — Temporary scratch
Programs use it for short-lived files. On many systems, `/tmp` is **wiped on every reboot**. Don't put anything important here.

Anyone can write to `/tmp`, but you can only delete your own files (this is enforced by the **sticky bit**, more later).

### `/usr` — User programs
Confusing name — `/usr` does **not** mean "user data" (that is `/home`). It stands for **U**nix **S**ystem **R**esources. It is where most installed software lives.

```
/usr/bin/      → most user commands (firefox, python, vim...)
/usr/sbin/     → admin commands
/usr/lib/      → libraries for /usr/bin
/usr/local/    → manually installed software (not from package manager)
/usr/share/    → arch-independent data (docs, icons, fonts)
/usr/include/  → C header files
```

If you compile and install software yourself with `./configure && make && sudo make install`, it lands in `/usr/local/` by default.

## The directories you should know exist

### `/bin` and `/sbin`
"Essential" commands needed even when `/usr` is not mounted (rescue scenarios). On modern distros these are often just symlinks to `/usr/bin` and `/usr/sbin` (the **/usr merge**).

- `/bin` — for everyone (`ls`, `cat`, `cp`, `bash`).
- `/sbin` — for root (`fdisk`, `mkfs`, `iptables`, `reboot`).

### `/boot`
Files needed to boot Linux:
- `vmlinuz-*` — the compressed kernel image
- `initrd.img-*` / `initramfs-*` — initial RAM filesystem used during early boot
- `grub/` — bootloader config

> **Gotcha:** Never delete things from `/boot` randomly. You can make your machine unbootable.

### `/dev` — Devices as files
Beautiful Linux idea: hardware appears as files.

```
/dev/sda             → first SATA/SCSI/NVMe disk
/dev/sda1            → first partition on it
/dev/nvme0n1         → first NVMe disk
/dev/tty1            → first virtual terminal
/dev/null            → "the void". Write here and bytes vanish.
/dev/zero            → infinite stream of zeros
/dev/random          → random bytes
/dev/urandom         → fast random bytes
```

These are not "real" files on disk — they are interfaces the kernel exposes. You will use `/dev/null` constantly for discarding output: `command 2>/dev/null`.

### `/proc` — Process and kernel info as files
A **virtual filesystem**. Every running process gets a folder named after its PID.

```
$ ls /proc | head
1
10
12345
cpuinfo
meminfo
uptime
version
loadavg

$ cat /proc/cpuinfo | head -5
$ cat /proc/meminfo | head -5
$ cat /proc/uptime
```

Look inside `/proc/<pid>/` for everything about a process — its command line, environment, open files, memory map. Tools like `ps`, `top`, `htop` are basically pretty printers over `/proc`.

### `/sys` — Hardware and kernel as files
Like `/proc` but for hardware and kernel parameters. You can tune things like CPU frequency or GPU power by writing to files under `/sys`.

```
$ cat /sys/class/net/eth0/operstate
up
```

### `/run` — Runtime data
PID files, sockets, lock files. Lives in RAM (`tmpfs`). Cleared on reboot.

### `/opt`
"Optional" software, especially commercial / third-party that ships as a self-contained bundle. Example: `/opt/google/chrome/`.

### `/srv`
Data served by services. Not used much by modern distros — most web servers default to `/var/www` instead.

### `/lib`, `/lib32`, `/lib64`
Essential shared libraries for `/bin` and `/sbin`. On the **/usr merge** distros, these are symlinks to `/usr/lib*`.

### `/root`
Home directory **for the root user**. NOT the same as `/` (the filesystem root).

### `/media` and `/mnt`
Mount points for removable / temporary filesystems.
- `/media/` — auto-mounted by the desktop (USB sticks, DVDs).
- `/mnt/` — you mount things here manually (`sudo mount /dev/sdb1 /mnt`).

## A quick mental cheat-sheet

| You want… | Look in |
|---|---|
| A config file | `/etc/` |
| A log file | `/var/log/` |
| A user's stuff | `/home/<user>/` |
| A command's binary | `/usr/bin/`, `/usr/sbin/`, `/bin/`, `/sbin/` |
| Manually-installed software | `/usr/local/` or `/opt/` |
| Info about a running process | `/proc/<pid>/` |
| A disk / device | `/dev/` |
| To discard output | `/dev/null` |
| Boot files | `/boot/` |
| Temporary scratch | `/tmp/` |

## Try it yourself

```bash
$ ls /                          # list the root directory
$ ls /etc | head -20            # peek at configs
$ cat /etc/os-release           # info about this distro
$ ls /var/log/                  # what logs exist?
$ cat /proc/cpuinfo | grep "model name" | head -1
$ cat /proc/meminfo | grep MemTotal
$ ls /dev/sd* 2>/dev/null       # list any SATA disks
```

> **Tip:** Use `tree -L 1 /` to see the top-level layout visually. Install with `sudo apt install tree`.

## TL;DR

- Linux has **one root `/`** — no drive letters.
- Layout is defined by the **FHS** standard.
- Daily directories: `/etc` (config), `/home` (you), `/var` (changing data, logs), `/usr` (programs).
- Magic directories: `/proc` (processes), `/sys` (kernel/hardware), `/dev` (hardware as files).
- The first place to look when something breaks: `/var/log`.

---

## Practice questions

1. Where would you look for the SSH server's configuration?
2. What is the difference between `/root` and `/`?
3. Where do log files live? Name three logs you'd expect to find there.
4. What does `/proc` contain — is it on disk?
5. What is `/dev/null` and when do you use it?
6. If you compile a program from source on Linux, where does `make install` usually put it?
7. You see a folder named `/var/lib/mysql/` — what is in it likely to be?

➡️ Next: [Paths & Navigation](02-paths-navigation.md)
