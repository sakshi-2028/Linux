# Create, Copy, Move, Delete

## Creating files

### `touch` — create empty files or update timestamps

```bash
$ touch hello.txt                    # create empty file
$ touch a.txt b.txt c.txt            # multiple at once
$ touch {jan,feb,mar}.log            # brace expansion → 3 files
$ touch file{1..10}.txt              # → file1.txt through file10.txt
$ touch -t 202001011200 old.txt      # set timestamp to Jan 1 2020, 12:00
```

If the file already exists, `touch` just updates its access/modify timestamps to "now" — useful for triggering build systems and forcing re-runs.

### `mkdir` — make directories

```bash
$ mkdir mydir                        # one directory
$ mkdir a b c                        # three at once
$ mkdir -p path/to/nested/dir        # CREATE PARENTS — most important flag
$ mkdir -p project/{src,tests,docs}  # brace expansion + parents
$ mkdir -m 700 secret                # create with specific permissions
```

> **Gotcha:** Without `-p`, `mkdir a/b/c` fails if `a/b` does not exist. Always use `-p` when you're not 100% sure parents exist.

### Creating files via redirection

```bash
$ echo "Hello" > greeting.txt        # > creates / overwrites
$ echo "More" >> greeting.txt        # >> appends
$ printf "Line1\nLine2\n" > multi.txt
$ cat > note.txt                     # type lines, then Ctrl+D to save
This is a quick note.
Ctrl+D
$ cat > /dev/null                    # discard input — useful with curl pipes
```

Redirection (`>`, `>>`, `<`, `|`) gets its own deep section in [04 — Text Processing](../04-text-processing/).

## Copying files — `cp`

```bash
$ cp source.txt dest.txt             # copy file
$ cp source.txt /tmp/                # copy to a directory
$ cp file1.txt file2.txt /tmp/       # multiple files → directory
$ cp -r src/ dest/                   # RECURSIVE — for directories (must have!)
$ cp -i source.txt dest.txt          # interactive — confirm before overwrite
$ cp -u source.txt dest.txt          # update — only copy if source is newer
$ cp -p source.txt dest.txt          # preserve mode, ownership, timestamps
$ cp -a src/ dest/                   # archive: -r + -p + preserve symlinks
$ cp -v src/ dest/                   # verbose — show what's being copied
```

The big two flags to remember:
- **`-r`** (or `-R`): recursive. Without it, `cp` won't copy directories.
- **`-a`**: archive. Best when you want a true copy that preserves everything.

```bash
$ cp -av /home/sakshi/project /backup/
'/home/sakshi/project' -> '/backup/project'
'/home/sakshi/project/src' -> '/backup/project/src'
...
```

> **Gotcha:** Trailing slash on the source matters with some tools (notably `rsync`), but for `cp` it's mostly fine. Beware that `cp dir/ dest/` copies *into* `dest/` if `dest` exists.

## Moving / renaming — `mv`

`mv` does double duty: moving and renaming.

```bash
$ mv oldname.txt newname.txt         # rename
$ mv file.txt /tmp/                  # move to a directory
$ mv *.log /var/log/archive/         # move all .log files
$ mv -i a.txt b.txt                  # interactive (prompt before overwrite)
$ mv -n a.txt b.txt                  # no-clobber — don't overwrite existing
$ mv -v a.txt b.txt                  # verbose
$ mv -b a.txt b.txt                  # back up b.txt as b.txt~ if it exists
```

> **Gotcha:** `mv` within the same filesystem is instant (just a directory entry change — see [inodes](../02-filesystem/03-inodes-and-links.md)). `mv` across filesystems is a copy + delete, which can be slow and partially fail.

## Deleting — `rm` and `rmdir`

This is where you can hurt yourself. Pay attention.

### `rm` — remove files

```bash
$ rm file.txt                        # delete a file
$ rm a.txt b.txt c.txt               # delete several
$ rm -i file.txt                     # ask before each delete
$ rm -f file.txt                     # FORCE — no errors if missing, no prompts
$ rm -r dir/                         # RECURSIVE — delete dir + contents
$ rm -rf dir/                        # recursive + force — the nuclear option
$ rm -v *.tmp                        # verbose
```

There is **no Recycle Bin / Trash** in the shell. `rm` is permanent.

### The famous `rm -rf` warning

```bash
$ rm -rf /             # NEVER. Deletes everything.
$ rm -rf $VAR/         # If $VAR is unset/empty, this becomes `rm -rf /`
$ rm -rf .*            # the .* glob includes .., which deletes the parent
```

**Safer habits:**

1. Use absolute paths when running destructive commands.
2. Use `ls` first to verify the glob matches what you think:
   ```bash
   $ ls *.log           # check what would be matched
   $ rm *.log           # only delete if the ls looked right
   ```
3. Use `rm -i` for important directories.
4. Add `--preserve-root` is the default — but be sure: `rm --no-preserve-root /` is suicide.
5. Quote variables: `rm -rf "$DIR/file"` instead of `rm -rf $DIR/file` (in case it's empty).
6. Consider `trash-cli` (`apt install trash-cli`) which moves files to a real trash directory instead of obliterating them.

### `rmdir` — remove empty directories

```bash
$ rmdir empty_dir                    # ok
$ rmdir not_empty_dir
rmdir: failed to remove 'not_empty_dir': Directory not empty

$ rmdir -p a/b/c                     # remove a/b/c and a/b and a if all empty
```

`rmdir` only deletes EMPTY directories. For non-empty, use `rm -r`.

## Wildcards / globs (recap)

The shell expands these before the command runs:

```bash
$ ls *.txt                           # all .txt
$ ls file?.txt                       # file1.txt etc.
$ ls [Aa]*                           # starting A or a
$ ls *.{txt,md}                      # txt or md
$ rm -- *.tmp                        # -- = end of options, safer for files like -foo.tmp
```

Be very careful with destructive globs. ALWAYS `ls` first.

## Hidden files in glob expansion

By default `*` does NOT match files starting with `.`:

```bash
$ ls *                  # excludes .bashrc, .gitconfig, etc.
$ ls .*                 # only hidden — but also includes . and ..
$ ls -d .[!.]*          # hidden but excluding . and ..
$ shopt -s dotglob      # enable: now * includes hidden too (per-shell)
```

## `ln` — make a link (covered in section 02 but recap)

```bash
$ ln target.txt hardlink.txt         # hard link
$ ln -s /opt/myapp/current symlink   # symbolic link
$ ln -sf newfile symlink             # -f to overwrite existing link
```

## Practical "real life" patterns

### Backup before risky operations

```bash
$ cp -a important.conf important.conf.$(date +%Y%m%d-%H%M%S)
```

### Move every file matching a pattern into a subfolder

```bash
$ mkdir archive
$ mv *.log archive/
```

### Delete files older than 30 days (with `find`)

```bash
$ find /var/log -name "*.log" -type f -mtime +30 -delete
```

### Copy directory but skip hidden / git / build artifacts

```bash
$ rsync -av --exclude='.git' --exclude='node_modules' src/ dest/
```

`rsync` is `cp` on steroids. Worth learning later — covered in [08 — Networking](../08-networking/) (since it's also used over SSH).

## TL;DR

- `touch` creates / updates timestamp. `mkdir -p` creates nested dirs.
- `cp -r` to copy dirs, `cp -a` to copy *everything* including ownership.
- `mv` renames or moves; instant inside one filesystem.
- `rm -rf` is permanent. Quote variables. `ls` first. Watch glob patterns.
- Always think twice before deleting.

---

## Practice tasks

1. Create the structure: `lab/{a,b,c}/{notes,scripts}` in one command.
2. Create 5 empty files named `log1.txt … log5.txt` using brace expansion.
3. Copy the whole `lab/` to `lab-backup/` preserving everything.
4. Rename `lab-backup` to `archive`.
5. Delete every `.tmp` file in your home directory tree — but list them first.
6. Make a hard link to a file. Confirm both names share the same inode.
7. Build a one-liner that backs up a file with a timestamp suffix.

➡️ Next: [Finding Files](02-finding-files.md)
