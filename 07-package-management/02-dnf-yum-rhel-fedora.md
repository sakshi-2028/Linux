# DNF / YUM — RHEL & Fedora Package Management

On Red Hat-based systems (RHEL, Rocky, AlmaLinux, Fedora, CentOS), the package manager is **`dnf`** (modern) or **`yum`** (older — still around as a symlink). They install `.rpm` packages. The lower-level tool is **`rpm`**.

```
                  dnf (or yum)        ← high-level
                       |
                      rpm             ← single .rpm operations
                       |
                  .rpm files
```

## Side-by-side mapping (apt → dnf)

| Task | Debian/Ubuntu (`apt`) | RHEL/Fedora (`dnf`) |
|---|---|---|
| Refresh cache | `apt update` | `dnf check-update` |
| Install | `apt install x` | `dnf install x` |
| Remove | `apt remove x` | `dnf remove x` |
| Purge (with config) | `apt purge x` | (no exact equivalent; `dnf remove x` + manual rm of `/etc/x`) |
| Upgrade all | `apt upgrade` | `dnf upgrade` |
| Search | `apt search x` | `dnf search x` |
| Show info | `apt show x` | `dnf info x` |
| List installed | `apt list --installed` | `dnf list installed` |
| Which package owns file | `dpkg -S /path` | `rpm -qf /path` or `dnf provides /path` |
| List files in package | `dpkg -L x` | `rpm -ql x` |
| Install local .deb / .rpm | `apt install ./file.deb` | `dnf install ./file.rpm` |

> **One huge difference:** `dnf check-update` is NOT required before `dnf install` — dnf checks repos automatically. Whereas with apt, `apt update` is essential first.

## Core dnf commands

```bash
$ sudo dnf install nginx
$ sudo dnf install -y nginx curl git              # auto-yes
$ sudo dnf install ./local.rpm                    # local file

$ sudo dnf remove nginx
$ sudo dnf upgrade                                # upgrade all
$ sudo dnf upgrade nginx                          # upgrade one

$ dnf search nginx
$ dnf info nginx
$ dnf list installed
$ dnf list available | head
$ dnf list updates
$ dnf provides /usr/bin/curl                      # which package provides this file?
```

## Groups — install many related packages at once

```bash
$ dnf group list
$ sudo dnf group install "Development Tools"      # gcc, make, etc.
$ sudo dnf group install "Server with GUI"
```

## Repos — `/etc/yum.repos.d/`

Each `.repo` file describes one repo:

```
[docker-ce-stable]
name=Docker CE Stable - $basearch
baseurl=https://download.docker.com/linux/centos/$releasever/$basearch/stable
enabled=1
gpgcheck=1
gpgkey=https://download.docker.com/linux/centos/gpg
```

### Add Docker repo on Fedora/RHEL

```bash
$ sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
$ sudo dnf install docker-ce docker-ce-cli containerd.io
```

### EPEL — Extra Packages for Enterprise Linux

A community repo with packages not shipped by Red Hat (e.g., `htop` on RHEL).

```bash
$ sudo dnf install epel-release
$ sudo dnf install htop
```

## Rolling back transactions

DNF maintains a **transaction history**. You can undo installs.

```bash
$ sudo dnf history                       # list past transactions with IDs
$ sudo dnf history info 42
$ sudo dnf history undo 42               # roll back transaction 42
$ sudo dnf history rollback 30           # undo back to state at transaction 30
```

This is one of DNF's killer features.

## `rpm` — the low-level tool

```bash
$ sudo rpm -ivh package.rpm                # install (verbose, hash progress)
$ sudo rpm -Uvh package.rpm                # upgrade or install
$ sudo rpm -e package_name                  # erase (remove)

$ rpm -qa                                   # query ALL installed packages
$ rpm -qa | grep nginx
$ rpm -ql nginx                             # files installed by nginx
$ rpm -qf /etc/nginx/nginx.conf             # which package owns this file?
$ rpm -qi nginx                             # info
$ rpm -V nginx                              # verify files vs original (modified? deleted?)
```

`rpm -V` is great for "did someone change this config?" audits.

## `dnf-automatic` — auto-updates

For unattended updates (security patches):

```bash
$ sudo dnf install dnf-automatic
$ sudo vi /etc/dnf/automatic.conf             # tune what gets applied (security only? all?)
$ sudo systemctl enable --now dnf-automatic.timer
```

## Cleaning the cache

```bash
$ sudo dnf clean all                         # blow away cached metadata + packages
$ sudo dnf makecache                          # rebuild
```

## Useful one-shots

```bash
# Recently installed
$ sudo grep " Installed: " /var/log/dnf.log* | tail

# 10 largest installed packages
$ rpm -qa --queryformat='%{size} %{name}\n' | sort -nr | head

# Show package change log (security notes etc.)
$ dnf updateinfo info nginx

# List enabled repos
$ dnf repolist
$ dnf repolist enabled
$ dnf repolist disabled
```

## Modular packages (DNF modules)

Some packages ship as **modules** with multiple "streams" (e.g., `nodejs:18`, `nodejs:20`):

```bash
$ dnf module list nodejs
$ sudo dnf module enable nodejs:20
$ sudo dnf module install nodejs:20/default
```

## yum vs dnf — quick note

On RHEL 8+ / Fedora 22+, `yum` is just a symlink to `dnf`. You can use either name. On older systems (RHEL 7 and below), `yum` is the real tool with a slightly different (older) feature set. Behavior is mostly the same; just remember `yum` doesn't have `history rollback` in older versions.

## TL;DR

- `dnf install/remove/upgrade/search/info`. Roughly mirrors apt.
- `dnf provides /path` answers "which package owns this?"
- `dnf history` + `dnf history undo N` for rollbacks.
- Use `rpm -qa`, `rpm -ql`, `rpm -qf` for low-level queries.
- Enable EPEL on RHEL/Rocky for community packages like `htop`.

---

## Practice tasks (on a Fedora/RHEL/Rocky box)

1. Update all packages.
2. Install `htop`, `tmux`, `git`.
3. Search for a "screen" package and inspect its info.
4. Find which package owns `/usr/bin/python3`.
5. List files installed by the `nginx` package.
6. List dnf transactions and roll back the last one (in a test VM).
7. Enable EPEL repo if not already, and install something that requires it.

➡️ Next: [Snap, Flatpak, AppImage](03-snap-flatpak-appimage.md)
