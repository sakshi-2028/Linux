# APT — Debian & Ubuntu Package Management

`apt` is the friendly wrapper. `apt-get` and `apt-cache` are the lower-level tools (still around, used in scripts). `dpkg` is the underlying engine that installs individual `.deb` files.

```
                  apt          ← human-friendly, default
                   |
            apt-get / apt-cache  ← classic, scriptable
                   |
                  dpkg         ← single-package operations
                   |
                .deb files
```

## Updating package lists vs upgrading packages

Most confusing concept for beginners:

```bash
$ sudo apt update              # REFRESH the local cache of available packages
                                # (does NOT install anything!)
$ sudo apt upgrade             # actually install newer versions of packages you have
$ sudo apt full-upgrade        # like upgrade, but also remove packages if needed for dependencies
$ sudo apt dist-upgrade        # old name for full-upgrade
```

The typical "fresh server" command is:

```bash
$ sudo apt update && sudo apt upgrade -y
```

> **Gotcha:** `apt update` alone does not install anything. It only refreshes "what's available." Always pair with `upgrade` to actually update.

## Installing & removing

```bash
$ sudo apt install nginx                     # install
$ sudo apt install nginx curl git            # multiple
$ sudo apt install -y nginx                  # auto-confirm prompts
$ sudo apt install nginx=1.24.0-1            # specific version
$ sudo apt install ./local-package.deb       # local file

$ sudo apt remove nginx                      # remove binary (keeps config)
$ sudo apt purge nginx                       # remove binary AND config files
$ sudo apt autoremove                        # remove auto-installed deps no longer needed
$ sudo apt autoremove --purge                # also purge their configs
```

`purge` vs `remove` matters when you want a clean reinstall. `remove` leaves `/etc/<pkg>/` so your custom config survives. `purge` wipes it.

## Searching and information

```bash
$ apt search nginx                  # search package names + descriptions
$ apt show nginx                    # detailed info: version, deps, size, description
$ apt list --installed              # everything you have
$ apt list --installed | grep nginx
$ apt list --upgradable             # what would `apt upgrade` change?
$ apt depends nginx                 # dependencies
$ apt rdepends nginx                # reverse — what depends on nginx?
```

## Sources — where APT fetches from

APT reads `/etc/apt/sources.list` and `/etc/apt/sources.list.d/*.list` for repository URLs. Example line:

```
deb http://archive.ubuntu.com/ubuntu jammy main restricted universe multiverse
```

- `deb` = binary packages (vs `deb-src` for sources)
- URL → mirror
- `jammy` → Ubuntu codename (release)
- `main restricted universe multiverse` → components (license/support tiers)

### Adding a third-party repo (e.g., Docker)

The modern, secure approach uses **keyrings in `/etc/apt/keyrings/`**:

```bash
$ sudo install -m 0755 -d /etc/apt/keyrings
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
$ sudo chmod a+r /etc/apt/keyrings/docker.gpg

$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list

$ sudo apt update
$ sudo apt install docker-ce
```

> **Old way (`apt-key add`) is deprecated.** Don't use it.

### PPAs (Ubuntu only)

A PPA = Personal Package Archive, hosted on Launchpad. Easy to add:

```bash
$ sudo add-apt-repository ppa:fish-shell/release-3
$ sudo apt update && sudo apt install fish
```

To remove a PPA:

```bash
$ sudo add-apt-repository --remove ppa:fish-shell/release-3
```

## `dpkg` — the low-level tool

When you have a `.deb` file directly:

```bash
$ sudo dpkg -i package.deb                  # install single file
$ sudo apt install -f                        # fix any broken deps after dpkg install
$ sudo dpkg -r package_name                  # remove
$ sudo dpkg -P package_name                  # purge

$ dpkg -l                                    # list ALL installed packages
$ dpkg -l | grep nginx
$ dpkg -L nginx                              # list files installed BY nginx
$ dpkg -S /etc/nginx/nginx.conf              # which package owns this file?
nginx-common: /etc/nginx/nginx.conf

$ dpkg --status nginx                        # current installed info
$ dpkg-reconfigure tzdata                    # re-run a package's interactive setup
```

`dpkg -S` is a lifesaver: "which package put this random file on my system?"

## Holding a package back

Want to prevent a package from being upgraded?

```bash
$ sudo apt-mark hold nginx                   # don't upgrade nginx
$ sudo apt-mark unhold nginx                  # release the hold
$ apt-mark showhold
```

## Cleaning up

```bash
$ sudo apt autoremove                         # purge unused auto-installed deps
$ sudo apt clean                              # delete cached .deb files in /var/cache/apt/archives
$ sudo apt autoclean                          # delete only old/obsolete cached files
```

If `/var` is filling up, these help.

## Useful one-shots

```bash
# How big is the apt cache?
$ du -sh /var/cache/apt

# Largest installed packages
$ dpkg-query -W -f='${Installed-Size}\t${Package}\n' | sort -nr | head

# Recently installed packages
$ grep " install " /var/log/dpkg.log | tail

# Reinstall a package (rare, but useful for repair)
$ sudo apt install --reinstall openssh-server
```

## Upgrading the whole distro release (do-release-upgrade)

For jumping Ubuntu LTS releases:

```bash
$ sudo apt update && sudo apt upgrade -y
$ sudo apt install update-manager-core
$ sudo do-release-upgrade
```

> Always **back up** before a release upgrade. Best done on a snapshot you can roll back.

## TL;DR

- `apt update` refreshes; `apt upgrade` installs. Always run together.
- `apt install/remove/purge`, `apt search/show`, `apt list --installed`.
- `dpkg -i file.deb` for local files; `apt install -f` to fix broken deps.
- `dpkg -L`/`dpkg -S` for "what files / which package."
- Third-party repos go in `/etc/apt/sources.list.d/`, keys in `/etc/apt/keyrings/`.

---

## Practice tasks

1. Update the cache and upgrade all packages.
2. Install `htop`, `tree`, `tmux`, `curl` in one command.
3. Show how big each installed package is and find the 5 biggest.
4. Which package owns `/usr/bin/ssh`?
5. List all files installed by the `openssh-server` package.
6. Hold the `kernel` packages so they don't auto-upgrade. Then unhold.
7. Add the Node.js NodeSource repository the "modern" keyring way (search docs first).

➡️ Next: [DNF / YUM (RHEL / Fedora)](02-dnf-yum-rhel-fedora.md)
