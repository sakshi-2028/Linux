# What is Linux?

## Start at the start: What is an Operating System?

When you press the power button on a computer, a lot has to happen before you can open a browser:

- The CPU has to start executing instructions.
- The screen has to show something.
- Your keyboard has to be listened to.
- Files on disk need to be accessible.
- Multiple programs need to run at the same time without crashing each other.

Doing all that coordination is the job of an **Operating System (OS)**. The OS is the layer of software that sits between your **hardware** (CPU, RAM, disk, network card, keyboard, screen) and your **applications** (browser, code editor, games).

Without an OS, every application would have to know how to talk to every model of every piece of hardware. With an OS, applications just say "open this file" or "send these bytes over the network" and the OS handles the messy details.

Famous operating systems:

| OS | Made by | Used on |
|---|---|---|
| **Windows** | Microsoft | Desktops, laptops, some servers |
| **macOS** | Apple | Macs only |
| **Linux** | Community (kernel by Linus Torvalds) | Servers, Android, embedded, cloud, supercomputers, desktops |
| **iOS / Android** | Apple / Google | Phones (Android is built on Linux) |

## So… what is Linux exactly?

**Linux is, strictly speaking, just a kernel.**

A **kernel** is the core piece of an operating system — the piece that actually talks to the hardware. The Linux kernel was created in 1991 by a Finnish university student named **Linus Torvalds**.

But in everyday speech, when people say "Linux" they usually mean **a full operating system built around the Linux kernel** — for example Ubuntu, Fedora, Debian, Arch, etc. These full systems are called **distributions** (or "distros").

A distribution = the Linux kernel + a bunch of utilities (GNU tools, package managers, desktop environment, installer, etc.).

> **Gotcha:** This is why purists say "GNU/Linux" — because the GNU project provided the userland tools that turn the kernel into a usable OS. In casual speech everyone just says "Linux".

## Why is Linux so important?

Linux runs **the internet**. Look around:

- **Servers:** ~96% of the top 1 million web servers run Linux.
- **Cloud:** AWS, Google Cloud, Azure — almost every VM and container runs Linux.
- **Android:** 3+ billion phones run a Linux kernel under the hood.
- **Supercomputers:** 100% of the top 500 supercomputers in the world run Linux.
- **Embedded:** routers, smart TVs, cars, fridges, ATMs, the Mars rover.
- **DevOps & containers:** Docker, Kubernetes — all designed for Linux.

If you want a job in backend, DevOps, cloud, cybersecurity, data engineering, or systems programming, Linux is not optional. It is **the** platform.

## Why is Linux free and how does that work?

Linux is **open source**. That means:

- The source code is public — anyone can read it, copy it, change it, redistribute it.
- It is licensed under the **GPL (GNU General Public License)**, which forces anyone who modifies it and distributes the modification to also share their source code.
- Thousands of developers worldwide (paid by companies like Red Hat, Google, Intel, Meta) contribute to it.
- No single company owns it. The **Linux Foundation** coordinates development.

This is why Linux is free to download and free to use — even commercially. Companies make money on Linux by selling **support and services** (Red Hat, SUSE, Canonical), not the software itself.

## Linux vs Windows vs macOS — a quick mental model

| Aspect | Windows | macOS | Linux |
|---|---|---|---|
| Cost | Paid license | Bundled with Mac | Free |
| Source code | Closed | Mostly closed (Darwin core is open) | Fully open |
| Customization | Limited | Limited | Total — you can swap anything |
| Default UI | One UI | One UI | Hundreds of choices (GNOME, KDE, XFCE…) |
| Package install | `.exe` installers, Store | `.dmg`, App Store, brew | Package manager (`apt`, `dnf`…) |
| Where it dominates | Desktops, gaming | Designers, devs (mac is UNIX-like) | Servers, cloud, mobile, embedded |
| Command line culture | Optional | Optional | Central — the terminal is the main tool |

## Common myths about Linux

- **"Linux is hard."** It used to be. Today, Ubuntu / Fedora install in 10 minutes and "just work." The reason people say it is hard is because Linux gives you **power** — and with power, you can break things. Windows hides these levers; Linux exposes them.
- **"Linux has no software."** False. Browsers, IDEs (VS Code, JetBrains), Slack, Discord, Steam — all work on Linux. The only weak area is some proprietary creative apps (Adobe) and some games.
- **"You need to be a hacker to use it."** No. You can run Ubuntu and never touch a terminal — but if you are reading this, you *want* to touch the terminal because that is where the power lives.
- **"Linux is just for nerds."** It is also for nerds. But it is also what every senior backend engineer uses every day.

## TL;DR

- **Linux = the kernel** Linus Torvalds wrote in 1991.
- **A Linux distribution** = kernel + tools + installer, packaged as a usable OS (Ubuntu, Fedora, Debian, etc.).
- **It is free, open-source, and runs the internet** — servers, cloud, mobile, embedded.
- Learning it is mandatory if you want a serious career in software.

---

## Practice questions

1. In your own words, what is the difference between **Linux the kernel** and **Linux the operating system**?
2. Name three places Linux is running right now that you use without thinking about it.
3. Why is Linux free? Who pays the developers?
4. What is the role of an OS — what would happen without one?
5. List one thing Linux can do that Windows cannot, and vice versa.

➡️ Next: [Linux Architecture](02-linux-architecture.md)
