# Snap, Flatpak, AppImage — Universal Package Formats

Beyond `apt` / `dnf`, modern Linux has three "universal" formats that work across distros and run apps in sandboxes.

| Format | Sponsor | Sandbox | Updates | Notes |
|---|---|---|---|---|
| **Snap** | Canonical | Yes | Auto, mandatory | Ubuntu default; controversial |
| **Flatpak** | Community / GNOME | Yes | Manual / auto-set | Most popular for desktop apps |
| **AppImage** | Community | No (it's a self-contained binary) | Manual | "Just download and run" portable apps |

## Snap

### Basics

```bash
$ snap find vscode                     # search Snap Store
$ sudo snap install code --classic     # install (classic = no sandbox)
$ sudo snap install spotify            # install (default = sandbox)

$ snap list                            # what's installed
$ snap info code

$ sudo snap refresh                    # update all snaps
$ sudo snap refresh code               # update one
$ sudo snap remove spotify             # remove

$ snap services                        # snap-managed services
$ snap logs spotify
```

### Channels (release tracks)

Snaps can ship in **stable**, **candidate**, **beta**, **edge** channels:

```bash
$ snap info code                              # see all channels
$ sudo snap install code --channel=edge
$ sudo snap switch code --channel=stable && sudo snap refresh code
```

### Where snaps live

- Mounted under `/snap/<package>/<version>/` as squashfs.
- User data under `~/snap/<package>/`.

### Pros & cons of Snap

✅ Works across distros, auto-updates, sandboxed.
❌ Slow first launch, lots of loop devices in `mount`, controversial because of the proprietary backend (Snap Store) and forced auto-updates. On Ubuntu, `apt install firefox` actually installs the Snap.

## Flatpak

Mostly used on **Fedora** and GNOME-based distros, but works anywhere.

### Install Flatpak

```bash
$ sudo apt install flatpak              # Debian/Ubuntu
$ sudo dnf install flatpak              # Fedora (often pre-installed)

# Add the Flathub repository (the main app store)
$ flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

### Basic flatpak commands

```bash
$ flatpak search vscode
$ flatpak install flathub com.visualstudio.code
$ flatpak install flathub org.signal.Signal

$ flatpak list
$ flatpak update
$ flatpak uninstall com.spotify.Client

$ flatpak run com.visualstudio.code     # launch (or use Activities)
$ flatpak info com.visualstudio.code
```

### Sandboxing

Flatpak apps run in a sandbox. To give them more access:

```bash
$ flatpak override --filesystem=home com.visualstudio.code           # access $HOME
$ flatpak override --filesystem=host com.visualstudio.code           # access EVERYTHING (use sparingly)
$ flatpak permissions                                                  # see current grants
```

For per-user (no sudo): add `--user`.

### Pros & cons of Flatpak

✅ Cross-distro, sandboxed with control over permissions, open ecosystem.
❌ Bigger downloads (bundled runtimes), startup latency from sandbox setup.

## AppImage

Not a package manager — just a self-contained binary file. Download, `chmod +x`, run.

```bash
$ wget https://example.com/MyApp.AppImage
$ chmod +x MyApp.AppImage
$ ./MyApp.AppImage
```

That's it. No install, no admin. To "uninstall", delete the file.

### Optional: `appimagelauncher`

A helper that integrates AppImages into your menu and handles updates:

```bash
$ sudo apt install appimagelauncher
```

### Pros & cons of AppImage

✅ Zero install, fully portable (carry on a USB), runs on virtually every distro.
❌ No automatic updates, no sandbox, no central store, easy to ship outdated/insecure versions.

## Which to use, when?

- **CLI tools and servers** → use the system package manager (`apt` / `dnf`). Fast, no overhead.
- **Desktop apps not in the system repos** → Flatpak first (great sandboxing, Flathub has nearly everything).
- **Apps that require system integration (VS Code, Slack)** → Snap or Flatpak with file/IPC overrides. Often the vendor provides a `.deb` / `.rpm` too — prefer those if they install cleanly.
- **Try-once apps or pinned versions** → AppImage.

## Removing snaps entirely (some users prefer apt-only)

```bash
# List snaps
$ snap list

# Remove all snaps (carefully)
$ sudo snap remove --purge <each-snap>
$ sudo systemctl disable --now snapd.socket snapd.service
$ sudo apt purge snapd
```

(Replacing snap Firefox with the Mozilla `.deb` requires the `mozillateam` PPA on Ubuntu.)

## TL;DR

- **Snap** — Canonical, mandatory auto-updates, default on Ubuntu.
- **Flatpak** — community, granular sandbox, Flathub is the store.
- **AppImage** — just a downloadable executable, zero install.
- For servers and CLI, prefer apt/dnf. For desktop, Flatpak is the modern community favorite.

---

## Practice tasks

1. Install VS Code via Snap, Flatpak, and as a `.deb` from Microsoft — compare startup time.
2. Run `snap list` and `flatpak list` on your system.
3. Pick any open-source app you don't have, install via Flatpak from Flathub.
4. Download an AppImage of an open-source app and run it without installation.
5. Use `flatpak override` to give an app filesystem access to a specific folder.
6. Why might a security-conscious team avoid AppImages?

➡️ Section complete! Next: [08 — Networking](../08-networking/)
