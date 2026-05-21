# Linux Distributions

There is no single thing called "Linux" you install. You install a **distribution** (or "distro") — a complete OS built around the Linux kernel, with a particular choice of tools, package manager, default desktop, release schedule, and philosophy.

There are **600+** distributions. You only need to know about a dozen.

## What a distribution actually bundles

```
DISTRIBUTION = Linux kernel
             + GNU userland (bash, coreutils, gcc...)
             + Package manager (apt, dnf, pacman...)
             + Desktop environment (GNOME, KDE, XFCE) — optional
             + Default applications
             + Installer
             + Release & update policy
             + Community / commercial support
```

## The two big families

Most distros descend from one of two ancestors. This matters because **the package manager is different**, and that is the command you will type 50 times a week.

### 1. Debian family (uses `apt` / `.deb` packages)

```
Debian (1993)
   ├── Ubuntu (2004)
   │     ├── Linux Mint
   │     ├── Pop!_OS
   │     ├── Elementary OS
   │     └── Kubuntu, Xubuntu (Ubuntu with different desktops)
   └── Kali Linux (security/pentesting)
```

### 2. Red Hat family (uses `dnf` / `yum` / `.rpm` packages)

```
Red Hat Enterprise Linux — RHEL (commercial, 1994)
   ├── Fedora (community, bleeding edge)
   ├── CentOS Stream (rolling preview of RHEL)
   ├── Rocky Linux (free RHEL clone)
   └── AlmaLinux (free RHEL clone)
```

### Other notable families

- **Arch family** (uses `pacman`): Arch Linux, Manjaro, EndeavourOS — for users who want full control.
- **SUSE family** (uses `zypper`): openSUSE, SUSE Linux Enterprise.
- **Independent**: Alpine (tiny, used in Docker images), Gentoo (compile everything from source), NixOS (declarative system config).

## The distributions you should actually know about

### 🟢 Ubuntu
**Made by:** Canonical (UK company)
**Based on:** Debian
**Package manager:** `apt`
**Release cycle:** Every 6 months; LTS (Long Term Support) every 2 years with 5 years of updates.
**Strengths:** Most popular Linux. Huge community, easy installer, tons of tutorials online.
**Weaknesses:** Some controversial decisions (snap packages, telemetry).
**Use when:** You are a beginner, or running web servers, or just want it to work.

### 🔵 Debian
**Made by:** Debian community (volunteers, no company)
**Package manager:** `apt`
**Release cycle:** Slow. Stable releases every ~2 years. Famously rock-solid.
**Strengths:** Most stable. Used by sysadmins who want zero surprises. Free in every sense.
**Weaknesses:** Older software versions (because stability > novelty).
**Use when:** Production servers where uptime matters more than having the latest features.

### 🔴 Red Hat Enterprise Linux (RHEL)
**Made by:** Red Hat / IBM (commercial)
**Package manager:** `dnf` (newer) / `yum` (older)
**Release cycle:** Major releases every ~3 years, supported 10 years.
**Strengths:** Industry standard in big enterprises and government. Certified support.
**Weaknesses:** Paid subscription required for updates.
**Use when:** You work at a bank, telco, government, or a Fortune-500 — they all run RHEL.

### 🟢 Fedora
**Made by:** Red Hat community
**Package manager:** `dnf`
**Release cycle:** Every 6 months, very current software.
**Strengths:** Cutting edge but stable. What Linus Torvalds himself uses. Great for developers.
**Weaknesses:** Short support window per release (~13 months).
**Use when:** You are a developer who wants modern packages on a Red Hat-flavored system.

### 🟣 Rocky Linux / AlmaLinux
**Why they exist:** Red Hat changed CentOS's role in 2020. These are 1:1 free clones of RHEL, made for people who want RHEL without the price tag.
**Use when:** You want enterprise-grade stability for free.

### ⚫ Arch Linux
**Made by:** Arch community
**Package manager:** `pacman`
**Release cycle:** Rolling release — no big "version updates", always current.
**Strengths:** Minimal, fast, you build the system you want. Famous wiki (best Linux docs anywhere).
**Weaknesses:** Steep learning curve. You install from a CLI. Things break sometimes if you do not read changelogs.
**Use when:** You want to learn Linux deeply, or want a fully customized system.

### 🐧 Linux Mint
**Made by:** Mint community
**Based on:** Ubuntu
**Strengths:** Beginner-friendly UI close to Windows. Great for first-time Linux desktop users.

### 🐳 Alpine Linux
**Made by:** Alpine community
**Package manager:** `apk`
**Strengths:** Tiny (~5 MB base image). Used in **almost every Docker container in the world**. Uses `musl libc` and `busybox` instead of GNU.
**Use when:** Building containers, embedded devices.

### 🔒 Kali Linux
**Made by:** Offensive Security
**Based on:** Debian
**Use when:** Penetration testing, ethical hacking, CTFs. Comes with hundreds of security tools pre-installed.

## How to choose a distribution

Most decisions reduce to a small set of questions:

| If you are… | Use… |
|---|---|
| A total beginner on desktop | **Ubuntu** or **Linux Mint** |
| Learning Linux for DevOps / cloud | **Ubuntu** (most cloud VMs default to it) |
| Working at an enterprise | **RHEL / Rocky / AlmaLinux** |
| Running a personal server | **Debian** (rock solid) or **Ubuntu LTS** |
| A developer who wants modern tools | **Fedora** |
| Hardcore, want full control | **Arch** |
| Building Docker images | **Alpine** (in your `FROM`) |
| Doing security work | **Kali** |

> **Practical tip:** Pick **Ubuntu LTS** as your first distro. The biggest community = the easiest help when you get stuck. You can explore others after a few months.

## What changes between distros (and what does not)

**Stays the same** across all distros (because they are all Linux):
- The Linux kernel
- File system layout (`/etc`, `/home`, `/var`, …)
- Shell (`bash` is default almost everywhere)
- Core commands (`ls`, `cp`, `grep`, `awk`, `sed`, `ssh`, `find`, …)
- System administration concepts

**Changes** between distros:
- Package manager — `apt` vs `dnf` vs `pacman`
- Default desktop environment — GNOME, KDE, XFCE, etc.
- Init system — almost all use `systemd` today, but some (Alpine, Devuan) do not.
- Release cadence and stability philosophy
- Default config file locations (sometimes)
- Default user/permission policies

That is why if you learn Linux on Ubuntu, **95%** of what you know transfers to RHEL. Only the package manager and some service paths change.

## Desktop environments — not the same as distros

A distribution can ship with different **desktop environments** (DE) — the UI layer:

| DE | Feel | Heavy? |
|---|---|---|
| **GNOME** | Modern, minimal, like macOS | Heavy |
| **KDE Plasma** | Highly customizable, Windows-like | Medium |
| **XFCE** | Lightweight, classic | Light |
| **Cinnamon** | Mint's default, Windows-like | Medium |
| **MATE** | Old-school GNOME 2 feel | Light |
| **i3 / Sway** | Tiling window manager, keyboard-driven | Very light |

Many distros come in flavors (e.g., **Ubuntu** = GNOME, **Kubuntu** = KDE, **Xubuntu** = XFCE) so you can pick the look without switching distros.

## TL;DR

- A **distribution** = Linux kernel + tools + installer + policy.
- Two big families: **Debian** (`apt`) and **Red Hat** (`dnf`/`yum`). Plus **Arch**, **SUSE**, **Alpine** independents.
- For learning and most jobs: start with **Ubuntu LTS**.
- The skills transfer between distros — only the package manager and small things change.

---

## Practice questions

1. What is the difference between a distribution and the Linux kernel?
2. Which package manager does Debian use? Which one does Fedora use?
3. Why is Alpine Linux popular for Docker containers?
4. Name two reasons someone would choose RHEL over Ubuntu for a production server.
5. What is a "rolling release" distro, and which famous distro uses that model?
6. If you learn Linux on Ubuntu, what percentage of your knowledge transfers to RHEL? What changes?

➡️ Next: [Shell & Terminal](05-shell-and-terminal.md)
