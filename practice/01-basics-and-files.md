# Practice — Basics & Files

## Orientation

1. Print your username, hostname, current working directory, and kernel version in **one** command line.
2. What's your default shell? How big is its binary?
3. Show every environment variable whose name contains `PATH`.
4. From scratch, identify which package owns the file `/usr/bin/ssh`.

## Navigation

5. Without typing the path, get from your home directory into `/var/log/` using only `cd` shortcuts (`~`, `..`, `-`). What's the shortest sequence?
6. From any directory, list the contents of `/etc/nginx` (if it exists) without `cd`-ing into it.
7. Show all hidden files in your home directory but exclude `.` and `..`.

## Listing and sorting

8. List the 5 largest files in `/usr/bin` along with their sizes in human-readable form.
9. List all files in `/etc` modified in the last 24 hours.
10. From `ls -la /`, what does the first character of each line tell you?

## Create and manipulate

11. In one command, create the directory tree `lab/{2024,2025,2026}/{q1,q2,q3,q4}/notes`.
12. In your home, create 5 empty files named `a.txt` through `e.txt` using brace expansion.
13. Copy your `~/.bashrc` to a backup with a timestamp suffix like `~/.bashrc.2026-05-21-14-30`.
14. Move every `.tmp` file in your home directory tree into `~/trash/` (create it first). List them before moving.

## Find

15. Find all `.conf` files anywhere under `/etc` larger than 10 KB.
16. Find every empty directory under `/var` (read-only, suppress permission errors).
17. Delete every `*.log.gz` in `/tmp` older than 7 days — but list them first to verify.

## Links

18. Make a hard link to a file. Confirm both names share the same inode using `ls -i`.
19. Modify the file via one name; verify the change shows up via the other.
20. Delete the original. Does the data still exist? Explain.

➡️ Next: [02-text-processing.md](02-text-processing.md)
