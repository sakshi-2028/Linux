# 02 — Linux Filesystem

In Linux, **everything is a file** — including hardware (`/dev/sda`), processes (`/proc/1234`), and configuration (`/etc/hostname`). That makes the filesystem the single most important structure in the OS.

## Lessons in this section

1. [Filesystem Hierarchy Standard (FHS)](01-filesystem-hierarchy.md) — what every top-level directory is for.
2. [Paths & Navigation](02-paths-navigation.md) — absolute vs relative paths, `pwd`, `cd`, `ls` in depth.
3. [Inodes, Hard Links & Symbolic Links](03-inodes-and-links.md) — how Linux actually stores files.

## After this section you can

- Walk into an unfamiliar Linux box and instantly know where logs, configs, and user data live.
- Move around the filesystem from memory using shortcuts (`~`, `-`, `..`).
- Read `ls -la` output character by character and explain what each field means.
- Explain the difference between a symlink and a hard link.
