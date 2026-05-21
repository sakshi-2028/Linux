# Linux — From Scratch to Advanced

A comprehensive, hands-on Linux learning repository. Built to take you from "what even is an operating system" all the way to writing shell scripts, managing systemd services, hardening servers, and using Linux as a DevOps platform.

Every topic includes theory, real commands, examples you can run, common pitfalls, and practice questions.

---

## How to use this repo

1. Read topics in order if you are new. Each builds on the previous.
2. Open a terminal next to the notes and actually **type** the commands. Reading is not learning — running is.
3. Use the `cheatsheets/` folder for quick revision before interviews or when you forget a flag.
4. Solve problems in the `practice/` folder once you finish each section.

> Practice machine: any Linux distro works. If you are on Windows or macOS, use **WSL2** (Windows) or a **multipass / UTM / VirtualBox VM** (mac). Ubuntu 22.04 LTS is the safest default for beginners.

---

## Table of Contents

### Foundation
- [01 — Basics](01-basics/) — What is an OS, what is Linux, kernel vs shell vs userland, distros, why Linux dominates servers.
- [02 — Filesystem](02-filesystem/) — Linux filesystem hierarchy (FHS), paths (absolute vs relative), navigation (`pwd`, `cd`, `ls`).

### Daily-driver skills
- [03 — File Operations](03-file-operations/) — `cp`, `mv`, `rm`, `ln`, `find`, `locate`, `touch`, `mkdir`, wildcards.
- [04 — Text Processing](04-text-processing/) — `cat`, `less`, `head`, `tail`, `grep`, `sed`, `awk`, `cut`, `sort`, `uniq`, `wc`, redirection, pipes.
- [05 — Users & Permissions](05-users-permissions/) — Users, groups, `chmod`, `chown`, `sudo`, `/etc/passwd`, special bits (setuid, sticky).

### System internals
- [06 — Processes](06-processes/) — Process lifecycle, `ps`, `top`, `htop`, signals, foreground/background, `nohup`.
- [07 — Package Management](07-package-management/) — `apt`, `dpkg` (Debian/Ubuntu), `dnf`, `yum`, `rpm` (RHEL/Fedora), `snap`, `flatpak`.
- [08 — Networking](08-networking/) — `ip`, `ss`, `netstat`, `ping`, `traceroute`, `curl`, `wget`, `ssh`, `scp`, `rsync`, ports.

### Automation & administration
- [09 — Shell Scripting](09-shell-scripting/) — Bash from zero: variables, conditionals, loops, functions, arguments, error handling, real scripts.
- [10 — Disk & Storage](10-disk-storage/) — `df`, `du`, `lsblk`, `mount`, `fdisk`, `parted`, LVM, `/etc/fstab`, filesystems (ext4, xfs, btrfs).
- [11 — Services & systemd](11-services-systemd/) — `systemctl`, unit files, `journalctl`, targets, enabling services at boot.
- [12 — Cron & Scheduling](12-cron-scheduling/) — `cron`, `crontab`, `at`, systemd timers.
- [13 — Logs & Monitoring](13-logs-monitoring/) — `/var/log`, `journalctl`, `dmesg`, `logrotate`, monitoring basics.

### Advanced
- [14 — Security](14-security/) — Firewall (`ufw`, `iptables`, `nftables`), `fail2ban`, SELinux/AppArmor, SSH hardening, key management.
- [15 — Advanced Topics](15-advanced/) — Kernel, modules, namespaces, cgroups, `strace`, `perf`, performance tuning.
- [16 — DevOps Essentials](16-devops-essentials/) — Docker on Linux, Nginx basics, SSH keys, server provisioning, deploying a real app.

### Reference
- [Cheatsheets](cheatsheets/) — One-page references per topic.
- [Practice](practice/) — Exercises with solutions.

---

## Learning path suggestions

**Total beginner (4–6 weeks):** 01 → 02 → 03 → 04 → 05 → 06 → 09 (basics) → practice daily.

**Aspiring sysadmin (8–10 weeks):** Complete all topics in order, focus heavily on 05, 07, 09, 11, 14.

**Aspiring DevOps (8–12 weeks):** All topics, then deep dive into 09 (scripting), 11 (systemd), 14 (security), 16 (devops).

**Interview prep (2 weeks):** Skim 01–04, drill cheatsheets, solve practice exercises, focus on 06, 08, 09.

---

## Conventions used in these notes

- `$` prefix = a regular user command. Example: `$ ls -la`
- `#` prefix = a root/sudo command. Example: `# apt update`
- `<placeholder>` = replace with your value. Example: `ssh <user>@<host>`
- Code blocks with `bash` syntax are runnable on any modern Linux.
- "Try it" boxes have real commands to type yourself.
- "Gotcha" boxes flag common mistakes.

---

## Contributing / using these notes

This is a personal study repo. Feel free to fork, copy, or use any of it for your own learning. PRs that fix mistakes are welcome.

---

**Author:** sakshi-2028
**License:** MIT (notes are free to use, copy, modify)
