# History of Linux

Linux did not appear out of nowhere. It is the latest chapter in a 55-year story that starts with UNIX in 1969. Understanding this lineage helps you understand *why* Linux looks the way it does (why is `/usr` called that? why does everything talk in text?). This is one of the few "history" sections worth reading — it is short, and it pays off.

## 1969 — UNIX is born

At **Bell Labs** (AT&T's R&D arm), two researchers — **Ken Thompson** and **Dennis Ritchie** — built a new OS on a spare PDP-7 computer. They called it **UNIX**. Their goals:

- Simple, small, written in a high-level language so it could be portable across machines.
- Multi-user, multi-tasking — many people could use one computer at the same time.
- Everything is a file. Hardware? File. Process? File. Network? File.

In **1972** Ritchie invented the **C programming language** specifically so they could rewrite UNIX in C. This was revolutionary: now UNIX could be **ported** to other hardware just by writing a new C compiler.

UNIX spread across universities and labs throughout the 1970s.

## 1980s — UNIX splits, and politics begin

AT&T started commercializing UNIX. At the same time, **Berkeley** (UC) had been adding features to it — networking, the **BSD** (Berkeley Software Distribution) line of UNIX. Soon there were many UNIXes:

- AT&T's **System V**
- Berkeley's **BSD**
- Sun's **Solaris**
- IBM's **AIX**
- HP's **HP-UX**
- SGI's **IRIX**

They all looked similar but had subtle incompatibilities, and most were expensive and proprietary.

## 1983 — Richard Stallman starts GNU

**Richard Stallman**, an MIT hacker, was furious that software was becoming locked-down and proprietary. He announced the **GNU Project** (recursive acronym: "**G**NU's **N**ot **U**nix") — a project to build a complete UNIX-compatible operating system that was **completely free software** (free as in freedom, not just price).

Stallman founded the **Free Software Foundation (FSF)** and wrote the **GPL (GNU General Public License)** — a license that guarantees users the right to use, study, modify, and share the software.

Throughout the 1980s, GNU developers wrote free replacements for every UNIX tool:

- `gcc` — the GNU C Compiler
- `bash` — the GNU shell
- `coreutils` — ls, cp, mv, rm, etc.
- `emacs` — a text editor
- `make`, `grep`, `awk`, `sed`, and many more

By the late 1980s, the GNU project had built **everything** needed for a UNIX-like OS — **except** the kernel. Their kernel project (**GNU Hurd**) was famously slow.

## 1991 — Linus Torvalds

A 21-year-old Finnish university student named **Linus Torvalds** was learning OS design on a tiny educational UNIX clone called **Minix**. Frustrated with Minix's limitations, he started writing his own kernel as a hobby.

On **25 August 1991**, he posted to the `comp.os.minix` newsgroup:

> "Hello everybody out there using minix — I'm doing a (free) operating system (just a hobby, won't be big and professional like gnu) for 386(486) AT clones."

He released the kernel under the **GPL**. He called it Linux.

This was the missing piece. Combine:

> **Linux kernel + GNU userland = a complete free UNIX-like operating system.**

This is why purists still say **"GNU/Linux"**. Most people just say "Linux".

## 1992–2000 — Linux grows up

- **1993** — Debian is started by Ian Murdock — the first community-driven distribution.
- **1994** — Linux 1.0 released. Red Hat is founded as a commercial Linux company.
- **1996** — Tux the penguin becomes Linux's mascot.
- **1998** — Major companies (Oracle, IBM, Compaq) announce Linux support. Netscape open-sources its browser, sparking the "open source" movement.
- **1999** — IBM commits $1 billion to Linux. Mainstream attention.

## 2000s — The age of distributions

The 2000s saw an explosion of distributions:

- **Ubuntu** (2004) — Mark Shuttleworth's project to make Linux friendly for normal humans.
- **Fedora** (2003) — community version of Red Hat Enterprise Linux.
- **Arch Linux** (2002) — for hackers who want everything from scratch.
- **CentOS** (2004) — a free, binary-compatible RHEL clone.
- **Android** (2008) — Google launches a mobile OS using the Linux kernel.

## 2010s — Linux quietly wins

- **Cloud computing** explodes. AWS, Google Cloud, Azure — all run on Linux.
- **Docker** (2013) and **Kubernetes** (2014) — both rely on Linux-specific kernel features (namespaces, cgroups).
- **Microsoft**, once Linux's biggest enemy ("Linux is a cancer" — Steve Ballmer, 2001), embraces Linux. Releases **WSL** (Windows Subsystem for Linux), open-sources .NET, runs Linux on Azure, joins the Linux Foundation.
- **Top 500 supercomputers** — by 2017, all 500 of the world's fastest computers run Linux.

## 2020s — Where we are now

- Linux is the default for **everything serious**: cloud, AI training (PyTorch / CUDA / GPUs), containers, edge devices.
- The kernel has **30+ million lines of code**, contributed by thousands of developers from hundreds of companies.
- The **Linux Foundation** also stewards Kubernetes, Node.js, Hyperledger, and dozens of other critical open-source projects.
- Linus Torvalds still leads kernel development.

## Why the history matters for you

Knowing this background explains many "why is it like that?" questions:

- **Why is everything a text file?** UNIX philosophy from 1969.
- **Why is the shell so powerful?** Designed in the 1970s when the terminal was the *only* interface.
- **Why are command names so cryptic (`ls`, `cp`, `awk`)?** They date from an era of slow teletypes — short names mattered.
- **Why does Linux have so many distributions?** Because GPL guarantees the right to fork, and different communities had different goals.
- **Why is "open source" such a big deal?** Because Stallman fought a hard ideological battle to make it normal.

## Key people to remember

| Person | Role |
|---|---|
| **Ken Thompson** | Co-creator of UNIX (1969) |
| **Dennis Ritchie** | Co-creator of UNIX and inventor of C |
| **Richard Stallman** | Founder of GNU project and the FSF; wrote the GPL |
| **Linus Torvalds** | Creator of the Linux kernel (1991); still maintains it |
| **Ian Murdock** | Creator of Debian |
| **Mark Shuttleworth** | Founder of Ubuntu / Canonical |

## TL;DR

- 1969: UNIX at Bell Labs. 1972: C language.
- 1983: GNU project — free tools, but no kernel.
- 1991: Linus writes the kernel. GNU + Linux = a complete free OS.
- 1990s–2000s: distributions multiply, companies adopt Linux.
- Today: Linux runs the internet, the cloud, mobile, and supercomputers.

---

## Practice questions

1. Who created UNIX, and what year?
2. What did the GNU project produce, and what was it missing until 1991?
3. Why is the term "GNU/Linux" technically more accurate than "Linux"?
4. Name three companies that depend on Linux for their core business today.
5. What is the GPL and why is it important?

➡️ Next: [Linux Distributions](04-linux-distributions.md)
