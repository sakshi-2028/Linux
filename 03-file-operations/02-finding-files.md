# Finding Files

You will spend a lot of time hunting for files: where is that config? Which logs were modified today? Where is the binary for this command? Linux gives you several tools — each shines at a different job.

| Tool | Use for |
|---|---|
| `find` | Search the *live* filesystem with any criteria. Most powerful. |
| `locate` | Instant search by name using an indexed DB. Fast but can be stale. |
| `which` | Where is the binary for this command in `$PATH`? |
| `whereis` | Binary + man page + sources for a command. |
| `type` | Is this a builtin, alias, function, or external binary? |
| `grep -r` | Search file *contents* (covered in [04-text-processing](../04-text-processing/)). |

## `find` — the swiss army chainsaw

Generic syntax:

```
find <where>  <criteria>  <action>
```

- `<where>` — one or more starting paths. `.` for current dir.
- `<criteria>` — name pattern, size, age, type, owner, permissions…
- `<action>` — what to do with each match. Default action is `-print`.

### Basic name searches

```bash
$ find . -name "notes.md"            # exact name in current tree
$ find . -name "*.md"                # all markdown files
$ find . -iname "*.md"               # case-insensitive
$ find / -name "nginx.conf" 2>/dev/null   # whole disk, suppress permission errors
```

> **Quote your patterns.** `find . -name *.md` would let the shell expand `*.md` *before* find sees it — wrong. Use `"*.md"`.

### Filter by type

```bash
$ find . -type f                     # only regular files
$ find . -type d                     # only directories
$ find . -type l                     # only symlinks
$ find . -type f -name "*.log"       # files matching pattern
```

### Filter by size

```bash
$ find . -size +100M                 # bigger than 100 MB
$ find . -size -1k                   # smaller than 1 KB
$ find . -size +1G -type f           # large files (good for finding disk hogs)
$ find / -size +500M -type f 2>/dev/null | head
```

Units: `c` = bytes, `k` = KB, `M` = MB, `G` = GB. `+` = greater than, `-` = less than.

### Filter by time

```bash
$ find . -mtime -1                   # modified in last 24 hours
$ find . -mtime +7                   # modified more than 7 days ago
$ find . -mmin -10                   # modified in last 10 minutes
$ find . -atime -1                   # accessed in last day
$ find . -ctime -7                   # inode-changed in last week
$ find . -newer ref.txt              # newer than ref.txt
```

### Filter by owner / permissions

```bash
$ find /home -user sakshi            # files owned by user
$ find /home -group devs             # files owned by group
$ find / -perm 777 -type f 2>/dev/null    # world-writable files (security check)
$ find / -perm /u=s 2>/dev/null      # setuid binaries (security audit)
```

### Combining criteria

```bash
$ find . -name "*.log" -size +10M           # implicit AND
$ find . -name "*.tmp" -o -name "*.bak"     # OR
$ find . -type f -not -name "*.txt"         # NOT
$ find . \( -name "*.log" -o -name "*.tmp" \) -mtime +30
```

### Actions — `-print`, `-delete`, `-exec`

```bash
$ find . -name "*.tmp" -print               # default — just print
$ find . -name "*.tmp" -delete              # delete each match
$ find . -name "*.log" -exec ls -lh {} \;   # run ls on each match
$ find . -type f -exec chmod 644 {} \;      # chmod every file
$ find . -name "*.log" -exec rm {} +        # `+` batches — much faster than `\;`
```

`{}` is replaced by each matching file. The action ends with `\;` (one file per call) or `+` (batch).

### Common real-world finds

```bash
# Top 10 biggest files in /var
$ find /var -type f -exec du -h {} + | sort -rh | head

# All files modified in the last hour
$ find . -mmin -60 -type f

# Delete log files older than 30 days
$ find /var/log -name "*.log" -mtime +30 -delete

# Find empty files / directories
$ find . -empty

# Files larger than 100MB that haven't been accessed in 6 months
$ find / -type f -size +100M -atime +180 2>/dev/null

# All world-writable files (potential security issue)
$ find / -type f -perm -o+w 2>/dev/null
```

### Speed tips

- Use `-prune` to skip directories like `/proc`, `/sys`, `node_modules`:
  ```bash
  $ find / -path /proc -prune -o -name "*.conf" -print 2>/dev/null
  ```
- Use `-xdev` to stay on one filesystem (skip mounted drives).
- For massive trees, **`fd`** (`brew install fd` / `apt install fd-find`) is much faster and saner syntax:
  ```bash
  $ fd "\.log$"            # regex, not glob
  $ fd -t f -e log         # files with .log extension
  ```

## `locate` — instant name search

`locate` reads a pre-built database (rebuilt nightly by `updatedb`). Insanely fast, but can miss new files.

```bash
$ sudo apt install plocate            # modern Debian/Ubuntu
$ sudo apt install mlocate            # older

$ locate nginx.conf                   # finds matches in indexed paths
$ locate -i README                    # case-insensitive
$ locate -c "*.log"                   # count only
$ sudo updatedb                       # manually rebuild the index
```

Use `locate` for "where is that file again?" and `find` when you need precision.

## `which`, `whereis`, `type` — finding commands

```bash
$ which python3                       # path to executable in $PATH
/usr/bin/python3

$ whereis python3                     # binary + man + source
python3: /usr/bin/python3 /usr/bin/python3.10 /etc/python3 /usr/share/man/man1/python3.1.gz

$ type ls                             # what kind of thing is `ls`?
ls is aliased to `ls --color=auto`

$ type cd
cd is a shell builtin

$ type python3
python3 is /usr/bin/python3
```

`type` is the best of the three — it understands aliases, functions, builtins, and binaries.

## `grep -r` — searching inside files (preview)

Find files by their contents:

```bash
$ grep -r "DATABASE_URL" /etc/
$ grep -rn "TODO" .                  # recursive, with line numbers
$ grep -ri "password" .              # case-insensitive
$ grep -rl "needle" .                # only filenames that match
```

Detailed grep is in [04 — Text Processing](../04-text-processing/).

## TL;DR

- `find` is precise but slower; use it for any criteria-based search.
- `locate` is fast (indexed) but can be stale.
- `which`/`whereis`/`type` for finding *commands*.
- For finding text *inside* files: `grep -r` (or `ripgrep` / `rg`).

---

## Practice tasks

1. Find every `.conf` file under `/etc` modified in the last 7 days.
2. Find the 5 biggest files in your home directory.
3. List all empty directories under `/tmp`.
4. Find all `.log` files in `/var/log` and print their sizes in human-readable form.
5. Find every world-writable file in your home dir — should there be any?
6. Where is the `bash` binary?
7. Is `ll` a builtin, alias, or external command on your system?
8. Find every file under `/var/log` that contains the word "error" (use `grep -rl`).

➡️ Section complete! Next: [04 — Text Processing](../04-text-processing/)
