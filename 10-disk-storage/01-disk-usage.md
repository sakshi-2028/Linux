# Disk Usage — df, du, ncdu

## `df` — filesystem free space

```bash
$ df -h                          # human-readable, all mounted filesystems
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p2  234G  187G   47G  80% /
/dev/nvme0n1p1  511M  6.3M  505M   2% /boot/efi
tmpfs           3.8G  120M  3.7G   4% /run
overlay         234G  187G   47G  80% /var/lib/docker/...

$ df -hT                         # also show filesystem type (ext4, xfs, …)
$ df -h /var                     # just the filesystem containing /var
$ df -i                          # INODE usage (separate from byte usage!)
$ df -h --total                  # add a TOTAL row
```

### `df -i` — out of inodes?

A filesystem can be "100% full" by inode count even with bytes free, if you have lots of tiny files (mail spools, npm `node_modules` builds, cache directories):

```bash
$ df -i
Filesystem      Inodes  IUsed  IFree IUse% Mounted on
/dev/nvme0n1p2 15M     12M    3M    78%   /
```

If IUse% is at 100% you can't create files even with disk space left. Find the offender with `find / -xdev -type f | wc -l` per subdir.

## `du` — directory usage

`du` walks a tree and sums file sizes.

```bash
$ du -h file.txt                 # size of one file
$ du -h dir/                     # all entries recursively (verbose)
$ du -sh dir/                    # SUMMARY for the dir only (-s)
$ du -sh /var/*                  # one summary per top-level entry under /var
$ du -sh /var/* 2>/dev/null | sort -h
$ du -sh ~/* | sort -hr | head   # biggest things in your home, sorted

$ du -h --max-depth=2 /var       # limit depth
$ du -ch *.log                   # total at the end
$ du -h --apparent-size file     # logical size (vs disk-allocated blocks)
$ du -hx /                       # don't cross mount points
```

> **Gotcha:** `du` measures the **allocated** blocks (which can be larger than the apparent size due to block alignment, or smaller due to sparse files). Use `--apparent-size` for file content size.

## "Where is my disk going?" — recipe

```bash
# Step 1: which filesystem is full?
$ df -h

# Step 2: which top-level dir is the offender?
$ sudo du -hx --max-depth=1 / 2>/dev/null | sort -h

# Step 3: drill down
$ sudo du -hx --max-depth=1 /var 2>/dev/null | sort -h
$ sudo du -hx --max-depth=1 /var/log 2>/dev/null | sort -h
# ... keep drilling
```

`-x` keeps `du` from descending into other mounted filesystems (e.g., `/proc`, `/sys`, USBs).

## `ncdu` — disk analyzer with a UI

By far the friendliest tool for "what's eating my disk."

```bash
$ sudo apt install ncdu

$ sudo ncdu /                    # interactive TUI
```

Arrow keys to navigate; `d` to delete; `q` to quit. You'll see a sortable tree with sizes. Try it on `/var` and `/home`.

## Common "disk full" culprits

- `/var/log/` — log files. Old log rotations, journald journals.
- `/var/cache/apt/archives` — `.deb` cache. `sudo apt clean` to flush.
- `/var/lib/docker/` — old images, volumes, containers. `docker system prune -a`.
- `/var/lib/journal/` — journald binary logs. Cap with `journalctl --vacuum-size=500M`.
- `/tmp/` — temp files (should clear on reboot, but some apps misuse).
- `~/.cache/` — user caches (browsers, package managers).
- **Open-but-deleted files** — `lsof | grep deleted` for huge unreleased files.

### The deleted-but-open file problem

```bash
$ df -h /var
... 100% used ...
$ du -sh /var
50G            # but df says 80G used!

$ sudo lsof | grep deleted | grep -i "/var"
# Aha — a process is holding an old log file open after it was rotated/deleted
```

Restart that process and the space is freed.

## `find` for disk hunting

```bash
# Files bigger than 100MB on /
$ sudo find / -xdev -type f -size +100M 2>/dev/null

# Top 10 biggest files anywhere
$ sudo find / -xdev -type f -printf "%s\t%p\n" 2>/dev/null | sort -rn | head

# Files modified today, larger than 50MB
$ sudo find / -xdev -type f -size +50M -mtime -1 2>/dev/null
```

## Block-level vs filesystem-level views

`df` measures the filesystem; `lsblk` lists the underlying block devices. They sometimes disagree (LVM/encryption layers, sparse files, etc.). When confused, look at both:

```bash
$ lsblk
$ df -hT
```

## Compressing / archiving for space

Once you find what's eating disk, you may want to archive it:

```bash
$ tar -czf archive.tar.gz dir/                    # gzip
$ tar -cJf archive.tar.xz dir/                    # xz — smaller, slower
$ tar -czf - dir/ | ssh server "cat > backup.tgz" # stream to remote
$ tar -xzf archive.tar.gz                          # extract
```

Or just delete the old log files. `find /var/log -name "*.log.*" -mtime +30 -delete`.

## TL;DR

- `df -h` for filesystem-level free space, `df -i` for inodes.
- `du -sh /var/*` then drill down to find the culprit.
- `ncdu` is the friendliest disk-usage tool — install it.
- Open-but-deleted files (`lsof | grep deleted`) explain "df says full but du can't find it."

---

## Practice tasks

1. Identify the most-used filesystem on your machine with `df -h`.
2. Find the top 10 largest files on `/` larger than 100 MB.
3. Find the largest 5 directories under your home.
4. Install and run `ncdu` on `/var`. Identify the biggest subtree.
5. Check inode usage with `df -i`.
6. Why does `du -sh /` differ from `df -h /`? (Multiple plausible reasons.)

➡️ Next: [Partitions & Mounts](02-partitions-and-mounts.md)
