# Inodes, Hard Links & Symbolic Links

Time for the most "click" topic in Linux. Once you understand inodes, half of Linux's behavior suddenly makes sense — including why deleting a file does not always free disk space, why you can't rename across filesystems atomically, and how `ln -s` actually works.

## What is an inode?

When a file is stored on disk, the actual **data bytes** live in one place. Information *about* the file — its size, permissions, owner, timestamps, and **where on disk the data blocks are** — lives somewhere else, in a small struct called an **inode** ("index node").

```
INODE                                      DATA BLOCKS
+-----------------------+                 +----------------------+
| inode #5821           |                 | block 12345 (4 KB)   |
| owner: sakshi         |                 |   "Hello, world..."  |
| size: 234 bytes       |  pointers to →  +----------------------+
| perms: rw-r--r--      |                 | block 12346 (4 KB)   |
| timestamps...         |                 |   "...continuation"  |
| → blocks 12345, 12346 |                 +----------------------+
+-----------------------+
```

The inode does NOT store the file's **name**. The name lives in the directory that points to this inode.

> Think of an inode like a person's full record at a government office. The "name" you call them is just a label — multiple people might call them by different names. The record (inode) is what is real.

## Directories are just inode → name maps

A directory is itself a file. Its content is a table:

```
name           inode
------------   -------
notes.md       5821
deploy.sh      5822
archive        5823
.              5820     ← itself
..             5811     ← parent dir
```

So when you `ls /home/sakshi`, the kernel reads the `/home/sakshi` directory and lists all the names → inode mappings.

When you `cat notes.md`:
1. Shell asks kernel to open `notes.md`.
2. Kernel reads current directory, finds the entry for `notes.md` → inode 5821.
3. Kernel reads inode 5821 → finds the data blocks.
4. Kernel reads those blocks → returns the bytes.

## See inodes with `ls -i` and `stat`

```bash
$ ls -li
1234567 -rw-r--r-- 1 sakshi sakshi 234 May 21 13:00 notes.md
        ^
        inode number

$ stat notes.md
  File: notes.md
  Size: 234       Blocks: 8        IO Block: 4096   regular file
Device: 8,1       Inode: 1234567   Links: 1
Access: (0644/-rw-r--r--)  Uid: ( 1000/ sakshi)   Gid: ( 1000/ sakshi)
Access: 2026-05-21 13:00:00
Modify: 2026-05-21 13:00:00
Change: 2026-05-21 13:00:00
 Birth: 2026-05-21 13:00:00
```

The three timestamps confuse beginners:
- **Access (atime)** — last time the content was read.
- **Modify (mtime)** — last time the content was changed.
- **Change (ctime)** — last time the inode itself changed (rename, chmod, chown).
- **Birth (btime)** — creation time (newer filesystems only).

## Hard links

A **hard link** is an additional directory entry pointing to the **same inode** as another file. Two names, one file.

```bash
$ echo "Hello" > original.txt
$ ls -li original.txt
1234567 -rw-r--r-- 1 sakshi sakshi 6 May 21 13:00 original.txt
                    ^ link count

$ ln original.txt second.txt
$ ls -li
1234567 -rw-r--r-- 2 sakshi sakshi 6 May 21 13:00 original.txt
1234567 -rw-r--r-- 2 sakshi sakshi 6 May 21 13:00 second.txt
^^^^^^^                  ^
same inode               link count is now 2
```

Both names point to the same inode. Editing `second.txt` changes `original.txt`. Their inode number is identical.

### What happens when you delete a hard-linked file?

```bash
$ rm original.txt
$ ls -li second.txt
1234567 -rw-r--r-- 1 sakshi sakshi 6 May 21 13:00 second.txt
                    ^ link count back to 1, file still exists
$ cat second.txt
Hello
```

`rm` does NOT delete the file's data. It removes the name from the directory and decrements the **link count**. The data is only freed when the link count reaches zero AND no process has the file open.

> **Important consequence:** "Disk full" but `df` shows free space? Often a deleted log file is still held open by a process. `lsof | grep deleted` finds it.

### Hard link limitations

- **Cannot cross filesystems.** Hard links share an inode. Inodes are per-filesystem. So you cannot hard-link a file on `/` to a file on a mounted USB drive.
- **Cannot link to directories** (in modern Linux — would create cycles).

## Symbolic links (symlinks / soft links)

A **symbolic link** is a tiny special file whose content is the **path** of another file. It is like a Windows shortcut.

```bash
$ echo "Hello" > original.txt
$ ln -s original.txt link.txt

$ ls -li
1234567 -rw-r--r-- 1 sakshi sakshi  6 May 21 13:00 original.txt
1234568 lrwxrwxrwx 1 sakshi sakshi 12 May 21 13:00 link.txt -> original.txt
^^^^^^^ ^
diff    `l` = symlink
inode

$ cat link.txt
Hello                  # the shell follows the link to original.txt

$ rm original.txt
$ cat link.txt
cat: link.txt: No such file or directory   # link is now broken (dangling)
```

Key differences from hard links:

| Aspect | Hard link | Symlink |
|---|---|---|
| What it is | another name for the same inode | a file containing a path |
| Has its own inode? | No (shares with target) | Yes |
| Crosses filesystems? | No | Yes |
| Can link to directories? | No | Yes |
| If target is deleted | still works (data is alive while link count > 0) | breaks (dangling link) |
| Shown with | `ls -li` (same inode number) | `ls -l` (`->` in output) |

### When to use which?

- **Symlinks** are far more common. Use them for shortcuts, version pins (`/usr/bin/python -> python3.11`), cross-filesystem references.
- **Hard links** are used by backup tools (`rsync --link-dest`), deduplication, and saving space when many "copies" should remain in sync.

### Practical symlink examples

```bash
# Point a versioned binary
$ ln -s /opt/myapp-1.2.3 /opt/myapp/current
# Update later: rm and re-create the symlink, no users need to change paths

# Add a binary to your PATH without copying
$ ln -s ~/scripts/deploy.sh ~/.local/bin/deploy

# Make a "latest log" pointer
$ ln -sf /var/log/myapp-2026-05-21.log /var/log/myapp-latest.log
# -f forces replacement of existing link

# Find broken symlinks
$ find / -xtype l 2>/dev/null
```

> **Gotcha:** A symlink can point to a relative path. `ln -s ../config.yml conf` will break if you move it. Use absolute paths when in doubt.

## Filesystem operations and inodes

Now that inodes make sense, lots of Linux behavior clicks:

- **`mv` within the same filesystem is instant** — it just updates the directory entry; the data does not move.
- **`mv` across filesystems is slow** — it must copy data block by block, then delete the original.
- **`cp` makes a new inode** with copied data. The new file has a new inode number.
- **Deleting an open file** is allowed — the data lives until the last process closes it. (Useful: a daemon can keep writing to a deleted log file. Annoying: that is why "df shows full" sometimes.)
- **Filesystems can run out of inodes** before running out of bytes (lots of tiny files). Check with `df -i`.

## TL;DR

- A **file** = an **inode** (metadata + data block pointers) + one or more **names** in directories.
- **Hard link** = an additional name pointing to the same inode. Same filesystem only.
- **Symbolic link** = a small file containing a path. Can cross filesystems and point to dirs.
- `ls -i` shows inode numbers; `stat` shows everything; `df -i` checks inode usage.

---

## Practice questions / tasks

1. Create a file. Hard-link it. Verify with `ls -li` that both share the same inode and the link count is 2.
2. Modify the file via one name. Read it via the other name. Confirm the change appears.
3. Delete the original. Confirm the hard-linked copy still works.
4. Repeat the experiment with a **symlink** instead. Delete the original. What happens to the symlink?
5. What does `df -i` show, and when would you check it?
6. Why is `mv` within the same filesystem instant, but `mv` across filesystems slow?
7. Find all symlinks in `/etc` that are broken (point to non-existent targets).

➡️ Section complete! Next section: [03 — File Operations](../03-file-operations/)
