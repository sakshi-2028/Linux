# Linux Architecture

To use Linux well, you need a mental model of how it is put together. The whole system is built in **layers**, where each layer only talks to the layer directly above and below it. This is one of the most elegant ideas in computer science — and it is why Linux is so flexible.

## The five-layer mental model

```
+-------------------------------------------------+
|  5. USER                  (you, sitting at the screen)
+-------------------------------------------------+
|  4. APPLICATIONS          (Firefox, VS Code, your scripts)
+-------------------------------------------------+
|  3. SHELL & UTILITIES     (bash, ls, grep, systemctl)
+-------------------------------------------------+
|  2. KERNEL                (the Linux kernel — the brain)
+-------------------------------------------------+
|  1. HARDWARE              (CPU, RAM, disk, NIC, keyboard)
+-------------------------------------------------+
```

Information flows up and down. When you type `ls` in a terminal:

1. Keyboard hardware sends key codes up to the kernel.
2. Kernel hands them to the shell.
3. Shell parses `ls`, asks the kernel to execute the `ls` program.
4. Kernel loads the program, asks the disk for the file listing.
5. Disk returns data → kernel → `ls` → shell → printed back to your screen.

All this happens in milliseconds.

## Layer 1 — Hardware

The physical computer: CPU, RAM, storage (SSD/HDD), GPU, network card (NIC), keyboard, mouse, monitor. Linux does not care if the CPU is Intel, AMD, or ARM, or if the disk is NVMe or spinning rust — the **kernel** abstracts those differences away.

## Layer 2 — The Kernel (the heart of Linux)

The kernel is a single program that boots first and stays running the whole time the computer is on. It has five main jobs:

### 1. **Process management**
Decides which program runs on which CPU core, for how many milliseconds, and when to switch (this is called **scheduling**). It is why you can have 200 Chrome tabs, Spotify, and VS Code all "running at the same time" on a 4-core CPU.

### 2. **Memory management**
Gives each program its own private slice of RAM, prevents one program from reading another's memory, swaps unused memory to disk when RAM is full (**swap**).

### 3. **Filesystem management**
Provides a uniform "files and folders" view on top of wildly different storage (SSD, USB, network drive, RAM disk). Whether you read from `/home/me/photo.jpg` or `/proc/cpuinfo`, the API is the same: `open()`, `read()`, `close()`.

### 4. **Device drivers**
Tiny modules that know how to talk to specific hardware (this Wi-Fi card, that printer). Drivers are loaded into the kernel as **modules** (`.ko` files), often automatically when you plug something in.

### 5. **Networking**
Implements TCP/IP, routing, firewalling — everything needed for the machine to talk to other machines.

### Kernel space vs User space

This is the most important distinction in Linux:

- **Kernel space** — Privileged. Can talk directly to hardware. Code here can crash the entire machine. Only the kernel itself runs here.
- **User space** — Restricted. Cannot touch hardware directly. If a program crashes here, only that program dies. Everything you run as a user (browser, terminal, scripts) runs here.

```
        USER SPACE                          KERNEL SPACE
+------------------------+         +--------------------------+
| Firefox, bash, python  | <-----> |  Linux Kernel            |
| Your apps              |  syscalls|  (drivers, scheduler,    |
| (restricted, isolated) |         |   memory mgr, fs, net)   |
+------------------------+         +--------------------------+
                                              |
                                              v
                                          HARDWARE
```

User-space programs cannot directly touch hardware. To do anything useful (read a file, send a network packet, allocate memory) they must ask the kernel via a **system call** ("syscall"). This is the security boundary that keeps Linux stable.

## Layer 3 — Shell & Utilities

The **shell** is a program that reads what you type, interprets it, and runs commands. The default shell on most Linux is **bash** ("Bourne Again SHell"). Other shells: **zsh** (popular on macOS), **fish** (user-friendly), **dash** (minimal, used in scripts).

The shell is "just" another user-space program — but it is the program you spend most of your time talking to.

Around the shell sit hundreds of small **utilities** — `ls`, `cp`, `grep`, `find`, `ps`, `top`, `awk`, `sed`. Most of these come from the **GNU project** and follow the **UNIX philosophy**:

> "Do one thing, do it well. Write programs that work together. Write programs that handle text streams, because that is a universal interface."
> — Doug McIlroy, 1978

That is why you can pipe (`|`) one command's output into another and build powerful workflows from small pieces.

## Layer 4 — Applications

Everything else: web browsers, code editors, databases (PostgreSQL, MySQL), web servers (Nginx, Apache), runtimes (Python, Node, Java), containers (Docker), your own programs. All of these are just user-space programs talking to the kernel through syscalls.

## Layer 5 — The User

That is you. You interact with applications via:

- **CLI (Command Line Interface)** — typing in a terminal. Powerful, scriptable, what servers run.
- **GUI (Graphical User Interface)** — desktop environments like GNOME or KDE. Built on top of a windowing system (X11 or Wayland).

A Linux server typically has **no GUI** — just a shell over SSH. A Linux desktop has both.

## How a command travels through the layers — worked example

You type `cat /etc/hostname` and hit Enter. Here is what happens:

1. **Keyboard → Kernel.** Key presses become input events.
2. **Kernel → Terminal emulator → Shell.** The shell (bash) receives the text `cat /etc/hostname`.
3. **Shell parses.** It splits the line into command (`cat`) and argument (`/etc/hostname`).
4. **Shell asks kernel: "run the program `/usr/bin/cat`".** This is the `execve` syscall.
5. **Kernel loads `cat`** from disk into RAM and gives it a slice of CPU time.
6. **`cat` asks kernel: "open `/etc/hostname` for reading".** This is the `open` syscall.
7. **Kernel finds the file**, checks permissions (do you have read access?), returns a file descriptor.
8. **`cat` calls `read`** → kernel reads the bytes off disk → returns them.
9. **`cat` calls `write` to stdout** → kernel sends bytes to the terminal.
10. **Terminal renders text** on your screen.

All ten steps happen in under a millisecond.

## Important kernel concepts you will keep meeting

- **PID** — Process ID. Every running program gets a number. PID 1 is special: it is `init` / `systemd`, the first program the kernel runs.
- **File descriptor** — A small integer that represents an open file (or socket, or pipe). 0 = stdin, 1 = stdout, 2 = stderr. *(More in [04-text-processing](../04-text-processing/).)*
- **Syscall** — Programs ask the kernel for help via syscalls. `strace ls` shows you every one your `ls` makes.
- **Module** — A piece of code that can be loaded into the kernel at runtime (usually a driver). `lsmod` lists them.

## TL;DR

- Linux is built in layers: **Hardware → Kernel → Shell/Utils → Apps → User**.
- The **kernel** is the only thing that talks to hardware. Everything else asks the kernel via **system calls**.
- The boundary between **kernel space** (privileged) and **user space** (restricted) is what keeps Linux stable.
- The **shell** is your interface to the kernel via small composable **UNIX utilities**.

---

## Practice questions

1. Draw the 5-layer Linux architecture from memory and label each layer.
2. What is the difference between kernel space and user space? Why does it matter?
3. What is a system call? Give an example of a program making one.
4. If your terminal application crashes, does Linux itself crash? Why or why not?
5. What is the role of a device driver?
6. Why is the shell considered "just another program" but also fundamental?

➡️ Next: [History of Linux](03-history-of-linux.md)
