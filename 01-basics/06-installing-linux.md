# Installing / Getting Linux

To practice everything in this repo, you need a working Linux environment. You have four practical options, ranked from easiest to most committed.

## Option 1 — WSL2 (Windows users — start here)

**WSL** = Windows Subsystem for Linux. A real Linux kernel inside Windows. Free, fast, no reboot needed. Best for development on Windows.

```powershell
# In PowerShell (Run as Administrator)
wsl --install
```

That single command installs WSL2 and Ubuntu by default. After a reboot, you will have a working Ubuntu terminal accessible by typing `wsl` or by opening the **Ubuntu** app from the Start menu.

To install a specific distro:

```powershell
wsl --list --online             # see available distros
wsl --install -d Debian
```

**Pros:** Zero overhead, integrates with VS Code, shares files with Windows.
**Cons:** Some systemd / GUI quirks (though WSL2 supports both now).

## Option 2 — Multipass / VM (macOS users — start here)

On macOS, you cannot run Linux natively (different kernel), but you can run a VM. The easiest tool is **Multipass** by Canonical.

```bash
brew install --cask multipass
multipass launch --name dev      # spin up a default Ubuntu VM
multipass shell dev              # log into it
```

Other VM options:
- **UTM** (free, GUI VM manager for Mac, supports Apple Silicon)
- **VirtualBox** (free, runs on Intel Macs; ARM support is beta)
- **VMware Fusion** (free for personal use)

**Pros:** Real Linux. Reset / destroy / recreate freely.
**Cons:** Some performance overhead. GUI is slower than native.

## Option 3 — Dual boot

Install Linux alongside Windows (or macOS) on the same machine. You pick which OS to boot at startup. Best performance — you are running on real hardware.

**Steps (high level):**
1. Back up your data. Seriously, back it up.
2. Download an ISO (`ubuntu.com/download/desktop`).
3. Flash it to a USB stick with **Rufus** (Windows) or **balenaEtcher** (cross-platform).
4. Boot from the USB stick (press F12 / F2 / Esc at boot — depends on your laptop).
5. Choose "Install Ubuntu alongside Windows" in the installer.
6. Let the installer shrink your Windows partition and create Linux partitions.
7. Restart — choose Ubuntu or Windows at the boot menu (GRUB).

**Pros:** Full hardware performance, real Linux desktop experience.
**Cons:** Setup risk if you mis-click in the installer. Battery drivers / Wi-Fi sometimes need tweaking.

## Option 4 — Cloud VM

Rent a Linux server in the cloud and SSH into it. Best for learning server-side Linux because that is exactly what professionals do all day.

**Free tier options:**
- **AWS EC2** — 750 hours/month free for 12 months (t2.micro).
- **Google Cloud Compute Engine** — free tier (e2-micro).
- **Oracle Cloud Always Free** — generous, no credit card expiry.

**Cheap paid options ($4–$6 / month):**
- **DigitalOcean** "droplet"
- **Linode** / **Akamai**
- **Hetzner** (cheapest in Europe)
- **Vultr**

After signup, you launch an **Ubuntu Server LTS** instance, get an IP address, and connect:

```bash
ssh user@your.server.ip
```

**Pros:** Real server experience, accessible from anywhere, no impact on your laptop.
**Cons:** Costs money if you go beyond free tier. Need a stable internet connection.

## What to install for this course

For going through this whole repo end-to-end, my recommendation:

- **Windows users:** Install WSL2 + Ubuntu 22.04. Open VS Code, install the *WSL* extension, and work from there.
- **Mac users:** Install Multipass (or UTM) + an Ubuntu 22.04 VM.
- **Already on Linux:** You are good. Skip to the next section.
- **Curious about real servers:** Spin up a $5/month DigitalOcean droplet with Ubuntu 22.04. You will use it for the networking / security / DevOps sections.

## Verify your install works

After your environment is ready, open a terminal and run:

```bash
$ uname -a
Linux ubuntu 6.5.0-21-generic ... GNU/Linux

$ cat /etc/os-release
NAME="Ubuntu"
VERSION="22.04.4 LTS (Jammy Jellyfish)"
...

$ sudo apt update
[sudo] password for sakshi: ...
Hit:1 http://archive.ubuntu.com/ubuntu jammy InRelease
...

$ echo "Linux is alive"
Linux is alive
```

If those all worked, you are ready.

## A safe playground habit

When experimenting with potentially destructive commands, do it in a **disposable** environment:

- A WSL distro you can `wsl --unregister Ubuntu` and reinstall in 2 minutes.
- A Multipass VM you can `multipass delete dev && multipass purge` and recreate.
- A cheap cloud VM you can destroy at any time.

This way you can `rm -rf` your way around with confidence. **Do not** practice destructive commands on a machine where you have files you care about.

## TL;DR

- Windows → **WSL2 + Ubuntu**
- Mac → **Multipass + Ubuntu** (or UTM)
- Real Linux experience → **DigitalOcean / AWS free tier**
- Always keep a disposable practice machine

---

## Practice tasks

1. Set up your Linux environment using one of the four methods above.
2. Verify it works by running `uname -a`, `cat /etc/os-release`, and `sudo apt update` (or your distro equivalent).
3. Open the terminal. Run `whoami`, `hostname`, `pwd`. Read what they output.
4. Run `man bash` and skim the first page. Do not panic — it is long. Just notice the structure.

➡️ Section complete! Next section: [02 — Filesystem](../02-filesystem/)
