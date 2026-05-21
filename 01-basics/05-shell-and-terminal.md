# Shell & Terminal

Before you type a single command, you need to clearly understand three words that beginners constantly confuse: **terminal**, **shell**, and **command line**.

## Terminal vs Shell vs Command Line

### Terminal (a.k.a. terminal emulator)
The **window** on your screen where text appears. It is just a program that draws characters. Examples:
- **GNOME Terminal** (Ubuntu default)
- **Konsole** (KDE)
- **iTerm2** (macOS)
- **Windows Terminal** (Windows)
- **Alacritty**, **Kitty**, **WezTerm** (modern, fast)

The terminal does not understand commands. It only displays text and forwards your keystrokes to a **shell**.

### Shell
The **program** that reads your typed commands, figures out what you mean, runs them, and prints the output. Most common shells:

| Shell | Why people use it |
|---|---|
| **bash** (Bourne Again Shell) | The default on most Linux. The shell you must know. |
| **zsh** (Z Shell) | Default on macOS. Bash-compatible with more features. Use with **oh-my-zsh** for prettiness. |
| **fish** | Beginner-friendly, lots of suggestions and colors out of the box. Not POSIX-compatible. |
| **dash** | Minimal POSIX shell. Default `/bin/sh` on Ubuntu. Faster for scripts. |
| **sh** | The original Bourne shell from UNIX. Today usually a symlink to `dash` or `bash`. |

### Command Line / CLI
A general phrase meaning "interacting with a computer by typing commands" — the result of using a terminal + shell together.

```
+----------------------------------------+
|  TERMINAL (the window)                 |
|  +----------------------------------+  |
|  |   SHELL (e.g. bash)              |  |
|  |   reads what you type,           |  |
|  |   runs commands,                 |  |
|  |   shows output                   |  |
|  +----------------------------------+  |
+----------------------------------------+
```

## Anatomy of a shell prompt

When you open a terminal, you see something like:

```
sakshi@ubuntu:~/projects$
```

Break it down:

- `sakshi` — your **username**
- `@` — separator
- `ubuntu` — the **hostname** (name of this machine)
- `:` — separator
- `~/projects` — your **current working directory**. `~` is shorthand for your home folder (`/home/sakshi`).
- `$` — you are a **regular user**. (If you see `#`, you are root / privileged.)

After the `$` is where your cursor sits, waiting for you to type a command.

You can customize this prompt by editing the `PS1` variable in `~/.bashrc`. We will see that later.

## Your first commands — orientation

Open a terminal and try these. They are read-only — they cannot break anything.

```bash
$ whoami
sakshi

$ hostname
ubuntu

$ pwd                  # print working directory
/home/sakshi

$ date
Wed May 21 13:42:11 IST 2026

$ uname -a             # info about the kernel and machine
Linux ubuntu 6.5.0-21-generic #21-Ubuntu SMP x86_64 GNU/Linux

$ echo "Hello, Linux"
Hello, Linux

$ which bash           # show the path of the bash program
/usr/bin/bash

$ echo $SHELL          # which shell are you running
/bin/bash
```

Already you have asked the system **who you are, where you are, what time it is, what kernel you are on, and what shell you are using**. These are the first questions any Linux engineer asks when they log into a new server.

## How a command runs — under the hood

When you type `ls -la /etc` and hit Enter:

1. **Bash parses** your line. It splits it into the command (`ls`) and arguments (`-la /etc`).
2. **Bash looks up `ls`** in your `$PATH` (a list of directories to search). It finds `/usr/bin/ls`.
3. **Bash forks** itself (`fork()` syscall) — creates a child process.
4. The child **execs** `/usr/bin/ls` (`execve()` syscall) — replaces itself with the `ls` program.
5. `ls` runs, reads the `/etc` directory, prints to **stdout**.
6. The terminal displays the output.
7. `ls` exits. Bash takes back control and prints the prompt again.

This fork-exec pattern is how every shell runs every command. Memorize it — it explains a lot.

## $PATH — how the shell finds commands

`PATH` is an environment variable that lists directories to search for executables:

```bash
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

When you type `ls`, the shell checks each directory in order until it finds an executable file named `ls`. If `PATH` did not include `/usr/bin`, typing `ls` would give "command not found" — even though the program exists.

```bash
$ which ls
/usr/bin/ls

$ type ls           # similar but works for builtins too
ls is /usr/bin/ls
```

To run a program **not** in `PATH`, give the full path or a relative path:

```bash
$ /home/sakshi/myscript.sh
$ ./myscript.sh        # current directory, only works if PATH does not contain `.`
```

> **Gotcha:** Linux does NOT include `.` (current directory) in `PATH` by default — for **security** reasons. On Windows it does, and that is why malware in your downloads folder can trick you into running it.

## Environment variables

Variables that are visible to programs you launch. Some you will meet often:

```bash
$ echo $HOME           # /home/sakshi  — your home directory
$ echo $USER           # sakshi
$ echo $PWD            # current directory
$ echo $LANG           # language/locale, e.g. en_US.UTF-8
$ echo $EDITOR         # your preferred editor (nano, vim, etc.)
$ env                  # list ALL environment variables
```

Setting one:

```bash
$ export MY_VAR="hello"
$ echo $MY_VAR
hello
```

`export` makes it visible to child processes. Without `export`, the variable only lives in the current shell.

## Built-in keyboard shortcuts (memorize these)

These shortcuts are bash-wide and will save you hours over your career.

| Shortcut | Effect |
|---|---|
| `Tab` | Auto-complete commands, file names, paths. *Use it constantly.* |
| `Tab Tab` | Show all possible completions if there are multiple. |
| `Ctrl+C` | Cancel the currently running command. |
| `Ctrl+D` | Send EOF — exits the shell if line is empty. Also closes inputs. |
| `Ctrl+L` | Clear the screen (same as typing `clear`). |
| `Ctrl+A` | Move cursor to start of line. |
| `Ctrl+E` | Move cursor to end of line. |
| `Ctrl+U` | Delete from cursor to start of line. |
| `Ctrl+K` | Delete from cursor to end of line. |
| `Ctrl+W` | Delete the word before the cursor. |
| `Ctrl+R` | Reverse-search through your command history. *Powerful.* |
| `↑ / ↓` | Cycle through previous commands. |
| `Ctrl+Z` | Suspend the current process (resume with `fg`). |

> Try this right now: type `Ctrl+R`, then start typing any command you have used recently. It will jump to it. Press `Ctrl+R` again to keep searching back.

## Getting help — built-in documentation

Linux is famously self-documenting. You almost never need to Google.

```bash
$ man ls                  # the full manual page for ls
$ ls --help               # quick summary
$ help cd                 # for shell built-ins
$ info coreutils 'ls invocation'   # GNU info pages, more detailed
$ tldr ls                 # community quick-reference (install with: apt install tldr)
```

A man page is divided into sections (NAME, SYNOPSIS, DESCRIPTION, OPTIONS, EXAMPLES, SEE ALSO). Navigate with `↑ ↓` arrows, `Space` for next page, `/word` to search, `q` to quit.

> **Try it:** Run `man man`. The manual page for the manual command. Beautifully recursive.

## Command history

Bash remembers every command you run in `~/.bash_history`.

```bash
$ history              # show all recent commands
$ history | tail -20   # last 20
$ !!                   # run the previous command again
$ !ls                  # run the most recent command starting with "ls"
$ !$                   # the last argument of the previous command
```

`!!` and `!$` are gems for daily use:

```bash
$ apt install nginx
E: Could not open... (need root)
$ sudo !!              # repeats with sudo prepended
```

## TL;DR

- **Terminal** is the window. **Shell** is the program inside it that runs commands. The most common shell is **bash**.
- Your **prompt** tells you who you are, where you are, and whether you are root.
- The shell finds commands by searching `$PATH`.
- Master **Tab completion**, **Ctrl+R**, `history`, and `man` — these are the productivity multipliers.

---

## Practice questions

1. What is the difference between a terminal and a shell?
2. What does the symbol `$` mean in a prompt? What about `#`?
3. What does `$PATH` do? What happens if you remove a directory from it?
4. What is the difference between `Ctrl+C` and `Ctrl+Z`?
5. How do you find out which version of bash you are running?
6. How do you read the manual for the `find` command?
7. What does `!!` do? When would you use it?

➡️ Next: [Installing Linux](06-installing-linux.md)
