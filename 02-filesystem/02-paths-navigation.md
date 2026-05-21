# Paths & Navigation

You will spend a huge fraction of your terminal time moving around the filesystem. The four commands you must master are `pwd`, `cd`, `ls`, and `tree`. The concepts you must master are **absolute vs relative paths**.

## Absolute paths

An absolute path starts at the root `/` and lists every directory down to the target. It is **unambiguous**: it means the same thing from anywhere.

```
/home/sakshi/projects/notes.md
/etc/nginx/nginx.conf
/var/log/syslog
```

If a path begins with `/`, it is absolute.

## Relative paths

A relative path starts from your **current working directory**. It does NOT begin with `/`.

If your current directory is `/home/sakshi`, then:
- `projects/notes.md` resolves to `/home/sakshi/projects/notes.md`
- `../raj` resolves to `/home/raj`

### Special path symbols

| Symbol | Meaning |
|---|---|
| `.` | current directory |
| `..` | parent directory (one level up) |
| `~` | your home directory (= `$HOME`) |
| `~user` | another user's home directory |
| `-` | the **previous** directory you were in (used with `cd`) |
| `/` | root of filesystem |

Examples:

```bash
$ pwd
/home/sakshi/projects

$ cd ..               # go up one level → /home/sakshi
$ cd ~                # jump to home
$ cd /etc/nginx       # absolute path
$ cd -                # go back to where you were (/home/sakshi)
$ cd ../..            # up two levels
```

## `pwd` — Print Working Directory

Tells you where you are. Always your first move on a strange machine.

```bash
$ pwd
/home/sakshi
```

Flags worth knowing:

| Flag | Effect |
|---|---|
| `-P` | resolve symlinks and show physical path |
| `-L` | (default) show logical path including symlinks |

## `cd` — Change Directory

```bash
$ cd /etc                    # go to /etc
$ cd                          # no args → go to home
$ cd ~                        # same as `cd`
$ cd ~/projects               # home / projects
$ cd ..                       # up one
$ cd ../../var/log            # up two then down
$ cd -                        # go back to previous dir
```

`cd` is a **shell builtin** (not an external program) because it has to change the shell's own current directory — an external program could not do that.

## `ls` — List directory contents

Possibly the most-used Linux command. Master its flags.

```bash
$ ls                          # files & folders in current dir
$ ls /etc                     # contents of /etc
$ ls -l                       # LONG format with details
$ ls -a                       # show hidden files (start with .)
$ ls -la                      # long + hidden = the most useful combo
$ ls -lh                      # human-readable file sizes (KB, MB, GB)
$ ls -lhS                     # sort by size (largest first)
$ ls -lht                     # sort by modification time (newest first)
$ ls -ltr                     # sort by time, REVERSE (oldest first) — handy
$ ls -R                       # recursive — list all subdirs too
$ ls -d */                    # list only directories
$ ls -i                       # show inode numbers
$ ls --color=auto             # colorize (already default on most distros)
```

### Reading `ls -la` output line by line

```
$ ls -la
total 24
drwxr-xr-x  3 sakshi sakshi 4096 May 21 13:00 .
drwxr-xr-x 25 sakshi sakshi 4096 May 21 12:55 ..
-rw-r--r--  1 sakshi sakshi  234 May 21 13:00 notes.md
-rwxr-xr-x  1 sakshi sakshi 1432 May 21 13:00 deploy.sh
lrwxrwxrwx  1 sakshi sakshi    7 May 21 13:00 latest -> notes.md
drwxr-xr-x  2 sakshi sakshi 4096 May 21 13:00 archive
```

Let's dissect one row:

```
-rwxr-xr-x  1 sakshi sakshi  1432 May 21 13:00 deploy.sh
^^^^^^^^^^  ^ ^^^^^^ ^^^^^^  ^^^^ ^^^^^^^^^^^^ ^^^^^^^^^
│           │ │      │       │    │            │
│           │ │      │       │    │            └─ file name
│           │ │      │       │    └─ modified date/time
│           │ │      │       └─ size in bytes
│           │ │      └─ group owner
│           │ └─ user owner
│           └─ number of hard links to this file
└─ type + permissions
```

The first character tells you the **file type**:

| Char | Type |
|---|---|
| `-` | regular file |
| `d` | directory |
| `l` | symbolic link |
| `b` | block device (`/dev/sda`) |
| `c` | character device (`/dev/tty`) |
| `p` | named pipe (FIFO) |
| `s` | socket |

The next 9 characters are permissions in three triplets: **owner / group / others**. Each triplet is `r` (read), `w` (write), `x` (execute), or `-` if absent. Permissions get their own deep dive in [05-users-permissions](../05-users-permissions/).

### Hidden files

Files and folders starting with `.` are hidden by `ls`. Examples in your home:

```
.bashrc       → bash config
.bash_history → command history
.gitconfig    → git config
.ssh/         → SSH keys
.config/      → app configs (XDG standard)
```

Show them with `ls -a`. Note `.` and `..` always appear too — they are the current and parent directory references that exist in every directory.

## `tree` — visualize a directory

`tree` is not installed by default but it is amazing for getting your bearings.

```bash
$ sudo apt install tree            # Debian/Ubuntu
$ sudo dnf install tree            # Fedora/RHEL

$ tree -L 2                        # depth 2
.
├── projects
│   ├── notes
│   └── linux-notes
├── Documents
└── Downloads

$ tree -L 1 /                      # top-level of root
$ tree -d                          # only directories
$ tree -a                          # include hidden
$ tree -I 'node_modules|.git'      # ignore specific dirs
```

## Useful navigation tricks

### Tab completion (your best friend)

Half-type a name then hit `Tab`:

```bash
$ cd /etc/ng<Tab>          # completes to /etc/nginx/
$ cd /etc/<Tab><Tab>       # shows all entries in /etc
```

### Brace expansion

The shell expands `{a,b,c}` before running the command:

```bash
$ mkdir -p project/{src,tests,docs}
# creates project/src, project/tests, project/docs in one shot

$ cp file.txt{,.bak}
# expands to: cp file.txt file.txt.bak
```

### Glob patterns (wildcards)

| Pattern | Matches |
|---|---|
| `*` | any sequence of characters (except `/`) |
| `?` | exactly one character |
| `[abc]` | one of `a`, `b`, `c` |
| `[a-z]` | any lowercase letter |
| `**` | recursive (if `globstar` is enabled in bash) |

```bash
$ ls *.txt              # all .txt files
$ ls file?.txt          # file1.txt, fileA.txt, but not file12.txt
$ ls [Aa]*              # files starting with A or a
$ ls /var/log/*.log     # all .log files in /var/log
```

> **Gotcha:** Globs are expanded by the **shell**, not the command. By the time `ls` sees them, they are already a list of files.

### `pushd` / `popd` — directory stack

For when you want to "remember" a directory and come back:

```bash
$ pwd
/home/sakshi
$ pushd /var/log         # change to /var/log, push old onto stack
/var/log /home/sakshi
$ # ... work in /var/log ...
$ popd                   # pop the stack, return to /home/sakshi
/home/sakshi
```

### `CDPATH` — search path for `cd`

You can configure `cd` to search additional directories:

```bash
$ export CDPATH=:~:~/projects
$ cd notes               # looks in ., ~, ~/projects
```

## Common navigation patterns

```bash
# "Where am I?"
$ pwd

# "What's here?"
$ ls -la

# "Take me home."
$ cd

# "Take me back to where I just was."
$ cd -

# "Up one."
$ cd ..

# "Up to root."
$ cd /

# "Visit somewhere, come back."
$ pushd /etc/nginx && nginx -t && popd
```

## TL;DR

- **Absolute path** starts with `/`, **relative path** doesn't.
- Special: `.` (here), `..` (up), `~` (home), `-` (previous dir).
- `pwd` tells you where, `cd` moves, `ls` shows, `tree` visualizes.
- `ls -la` and reading its output is a daily skill.
- Tab completion, brace expansion, globs — make you 5x faster.

---

## Practice questions / tasks

1. From your home directory, `cd` to `/etc/nginx` using only relative paths (assuming you'd done it via going up first).
2. What does `cd -` do? Show the difference between `cd ~` and `cd -` after running both.
3. List all hidden files in your home directory.
4. List all `.conf` files in `/etc/` (top level only).
5. Sort the files in `/usr/bin` by size, largest first.
6. Decode this line by hand: `-rwxr-xr--  2 raj    devs   8123  May 21 14:00 build.sh`
7. Create a directory tree `project/{src,tests,docs}/{2024,2025}` in one command.

➡️ Next: [Inodes & Links](03-inodes-and-links.md)
