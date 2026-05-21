<div align="center">

# 🐧 Linux — From Scratch to Advanced

### A complete, hands-on Linux curriculum

*From "what is an operating system" to deploying production servers.*
*Zero gaps. No fluff. Every command runnable.*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/sakshi-2028/Linux?color=green)](https://github.com/sakshi-2028/Linux/commits/main)
[![Stars](https://img.shields.io/github/stars/sakshi-2028/Linux?style=social)](https://github.com/sakshi-2028/Linux/stargazers)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Made with Markdown](https://img.shields.io/badge/Made_with-Markdown-1f425f.svg)](https://daringfireball.net/projects/markdown/)
[![Topics](https://img.shields.io/badge/topics-linux%20%7C%20devops%20%7C%20bash%20%7C%20sysadmin-orange)](#)

**[ Get Started ](#-getting-started)** ·
**[ Curriculum ](#-curriculum)** ·
**[ Cheatsheets ](cheatsheets/)** ·
**[ Practice ](practice/)** ·
**[ Contribute ](CONTRIBUTING.md)**

</div>

---

## 📖 About

This repository is the Linux curriculum I wish existed when I started — built end‑to‑end, with every command you can copy-paste, every gotcha called out, and practice problems after each chapter.

If your goal is **backend, DevOps, cloud, SRE, or cybersecurity** — Linux is not optional. This is your textbook.

> **Don't read passively.** Type every command. Linux rewards muscle memory.

### What's inside

- 📚 **16 deep chapters** — kernel architecture to deploying a real app
- 📋 **11 cheatsheets** — one-page references for revision
- 🧪 **80+ practice problems** — with full solutions
- ⚙️ **Production-ready snippets** — systemd units, nginx configs, deployment scripts
- 🎯 **Curated learning paths** — sysadmin, DevOps, interview prep, security

---

## ⚡ Getting Started

1. **Set up a Linux environment** — guide in [01-basics/06-installing-linux.md](01-basics/06-installing-linux.md)

   | OS | Recommended |
   |---|---|
   | Windows | WSL2 + Ubuntu 22.04 LTS |
   | macOS | Multipass / UTM + Ubuntu |
   | Linux | You're already set ✓ |
   | Real server practice | $5/mo DigitalOcean droplet |

2. **Open the first chapter** — [01-basics/](01-basics/)

3. **Open a terminal next to your notes** and run each command.

4. **After every section**, attempt the [practice/](practice/) problems before peeking at [SOLUTIONS.md](practice/SOLUTIONS.md).

---

## 📚 Curriculum

<table>
<thead>
<tr><th align="left">Tier</th><th align="left">Chapter</th><th align="left">Topics</th></tr>
</thead>
<tbody>

<tr><td rowspan="2"><b>🟢 Foundation</b></td>
    <td><a href="01-basics/">01 — Basics</a></td>
    <td>What is Linux • kernel vs userland • architecture • history • distros • shell</td></tr>
<tr><td><a href="02-filesystem/">02 — Filesystem</a></td>
    <td>FHS • paths • navigation • inodes • hard / symbolic links</td></tr>

<tr><td rowspan="3"><b>🔵 Daily Driver</b></td>
    <td><a href="03-file-operations/">03 — File Operations</a></td>
    <td><code>cp</code> • <code>mv</code> • <code>rm</code> • <code>find</code> • <code>locate</code> • wildcards</td></tr>
<tr><td><a href="04-text-processing/">04 — Text Processing</a></td>
    <td>pipes • redirects • <code>grep</code> • <code>sed</code> • <code>awk</code> • <code>cut</code> • <code>sort</code></td></tr>
<tr><td><a href="05-users-permissions/">05 — Users &amp; Permissions</a></td>
    <td><code>chmod</code> • <code>chown</code> • <code>sudo</code> • setuid / setgid / sticky bit</td></tr>

<tr><td rowspan="3"><b>🟣 System</b></td>
    <td><a href="06-processes/">06 — Processes</a></td>
    <td><code>ps</code> • <code>top</code> • <code>htop</code> • signals • jobs • <code>tmux</code></td></tr>
<tr><td><a href="07-package-management/">07 — Packages</a></td>
    <td><code>apt</code> • <code>dnf</code> / <code>yum</code> • <code>dpkg</code> • <code>rpm</code> • snap • flatpak</td></tr>
<tr><td><a href="08-networking/">08 — Networking</a></td>
    <td><code>ip</code> • <code>ss</code> • <code>ssh</code> • <code>scp</code> • <code>rsync</code> • <code>curl</code> • <code>dig</code></td></tr>

<tr><td rowspan="3"><b>🟡 Automation</b></td>
    <td><a href="09-shell-scripting/">09 — Shell Scripting</a></td>
    <td>bash from zero to robust scripts • <code>set -euo pipefail</code> • <code>trap</code></td></tr>
<tr><td><a href="10-disk-storage/">10 — Disk &amp; Storage</a></td>
    <td><code>df</code> • <code>du</code> • partitions • <code>mount</code> • <code>fstab</code> • LVM</td></tr>
<tr><td><a href="11-services-systemd/">11 — systemd</a></td>
    <td><code>systemctl</code> • unit files • <code>journalctl</code> • targets</td></tr>

<tr><td rowspan="2"><b>🟠 Operations</b></td>
    <td><a href="12-cron-scheduling/">12 — Cron &amp; Timers</a></td>
    <td><code>cron</code> • systemd timers • <code>at</code></td></tr>
<tr><td><a href="13-logs-monitoring/">13 — Logs &amp; Monitoring</a></td>
    <td><code>/var/log</code> • <code>logrotate</code> • <code>sar</code> • monitoring stacks</td></tr>

<tr><td rowspan="3"><b>🔴 Advanced</b></td>
    <td><a href="14-security/">14 — Security</a></td>
    <td><code>ufw</code> • <code>fail2ban</code> • SSH hardening • SELinux • AppArmor</td></tr>
<tr><td><a href="15-advanced/">15 — Internals</a></td>
    <td>kernel • modules • namespaces • cgroups • <code>strace</code> • <code>perf</code></td></tr>
<tr><td><a href="16-devops-essentials/">16 — DevOps</a></td>
    <td>Docker • Nginx • TLS • server setup • deploy a real app</td></tr>

</tbody>
</table>

### 📋 Reference

- **[Cheatsheets](cheatsheets/)** — 11 one-page quick references for revision before interviews.
- **[Practice exercises](practice/)** — drills grouped by topic, plus [SOLUTIONS.md](practice/SOLUTIONS.md).

---

## 🗺️ Learning Paths

Pick the path that matches your goal:

| Goal | Time | Path |
|---|---|---|
| 🧑‍💻 **Total beginner** | 4–6 weeks | `01 → 02 → 03 → 04 → 05 → 06 → 09` + daily practice |
| 🛠️ **Sysadmin** | 8–10 weeks | All chapters — focus on `05, 07, 09, 11, 14` |
| 🚀 **DevOps / Cloud** | 8–12 weeks | All chapters — go deep on `09, 11, 14, 16` |
| 🎯 **Interview prep** | 2 weeks | Skim `01–04`, drill cheatsheets, solve [practice](practice/) |
| 🔐 **Cybersecurity** | 6 weeks | `01–06, 08, 13, 14` |

---

## 🧠 How to use this repo

✅  **Type commands, don't copy.** Muscle memory is the goal.
✅  **One section at a time.** Don't speedrun.
✅  **Keep a disposable VM** — break it freely.
✅  **Attempt problems before reading solutions.**
✅  **Re-read cheatsheets weekly** — spaced repetition makes it stick.
✅  **Teach what you learn.** Blog, tweet, explain to a friend.

---

## 📊 Repo at a Glance

| Metric | Value |
|---|---|
| Chapters | **16** |
| Markdown files | **80+** |
| Lines of content | **12,900+** |
| Cheatsheets | **11** |
| Practice problems | **80+** |
| License | **MIT** |
| Time to first useful skill | **Day 1** |

---

## 🤝 Contributing

Found a typo, broken command, or want to add an example? PRs are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

- 🐛 [Report a bug](https://github.com/sakshi-2028/Linux/issues/new?template=bug-report.md)
- 💡 [Request a topic](https://github.com/sakshi-2028/Linux/issues/new?template=topic-request.md)
- 📝 [Open a Pull Request](https://github.com/sakshi-2028/Linux/pulls)

---

## 👤 Author

**sakshi-2028** — [github.com/sakshi-2028](https://github.com/sakshi-2028)

If these notes help you, please **leave a ⭐** — it keeps me writing.

---

## 📄 License

Released under the [**MIT License**](LICENSE) — free to copy, fork, study, and adapt.

---

<div align="center">

*Built with markdown, coffee, and stubbornness.*

[⬆ Back to top](#-linux--from-scratch-to-advanced)

</div>
