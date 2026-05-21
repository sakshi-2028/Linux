# Permissions Deep Dive

Every Linux file has:
- One **owner** (user)
- One **group**
- Three permission triplets: **owner / group / others**

Each triplet has three bits: **r** (read), **w** (write), **x** (execute).

```
-rwxr-xr--  1 sakshi devs  4096 May 21 13:00 deploy.sh
^ ^^^ ^^^ ^^^
│ │   │   └ others: r--   (read only)
│ │   └ group:    r-x   (read + execute)
│ └ owner:        rwx   (read + write + execute)
└ file type (- = regular, d = dir, l = link)
```

## What r / w / x mean — for files vs directories

| Bit | On a file | On a directory |
|---|---|---|
| **r** | read the contents | list entries (run `ls`) |
| **w** | modify the contents | create / delete / rename entries inside |
| **x** | execute the file | enter the directory (`cd`) and access entries by name |

> **Most counterintuitive thing:** on a directory, `x` is needed to `cd` in. Without `x`, you can't even access a file inside, even if you know its name. Without `r`, you can't `ls` it but you can still access files by exact name if you have `x`.

## chmod — change mode (permissions)

Two syntaxes. Learn **both** but use whichever fits the moment.

### Symbolic mode (human-friendly)

```bash
$ chmod u+x file.sh       # add execute for owner (USER)
$ chmod g+w file.txt      # add write for group
$ chmod o-r file.txt      # remove read for OTHERS
$ chmod a+r file.txt      # ALL (owner+group+others)
$ chmod u=rw,go=r file    # set explicitly (= replaces, no add)
$ chmod -R g+w dir/       # recursive
```

| Who | Letter |
|---|---|
| owner | `u` (user) |
| group | `g` |
| others | `o` |
| all | `a` |

| Op | Effect |
|---|---|
| `+` | add bits |
| `-` | remove bits |
| `=` | set exactly |

### Octal (numeric) mode

Each triplet is a 3-bit number:

| r | w | x | Total |
|---|---|---|---|
| 4 | 2 | 1 | sum |

So:
- `rwx` = 4+2+1 = **7**
- `rw-` = 4+2 = **6**
- `r-x` = 4+1 = **5**
- `r--` = 4
- `---` = 0

Three digits = owner / group / others:

| Octal | Meaning |
|---|---|
| `644` | `rw-r--r--` — typical for regular files |
| `755` | `rwxr-xr-x` — typical for executables and directories |
| `600` | `rw-------` — private file (SSH keys!) |
| `700` | `rwx------` — private directory (~/.ssh) |
| `777` | `rwxrwxrwx` — danger; everyone can do anything |
| `750` | `rwxr-x---` — only owner + group can use |

```bash
$ chmod 644 file.txt
$ chmod 755 script.sh
$ chmod 600 ~/.ssh/id_ed25519       # private SSH key MUST be 600
$ chmod 700 ~/.ssh                  # SSH dir MUST be 700
$ chmod -R 755 dir/                 # recursive
```

> **SSH gotcha:** If `~/.ssh` or any key file inside is not `700`/`600`, ssh refuses to use them. Fix: `chmod 700 ~/.ssh && chmod 600 ~/.ssh/*`.

## chown — change ownership

Only **root** can change a file's owner. The owner can change the group (to any group they belong to).

```bash
$ sudo chown raj file.txt              # change owner
$ sudo chown raj:devs file.txt         # change owner AND group
$ sudo chown :devs file.txt            # only group (leading colon)
$ sudo chown -R www-data:www-data /var/www/    # recursive
$ sudo chown --reference=ref.txt file.txt      # match another file
```

## chgrp — change group only

```bash
$ chgrp devs file.txt                  # if you own and belong to devs
$ sudo chgrp -R devs project/
```

## Default permissions — `umask`

When you create a new file, the OS starts with `666` (`rw-rw-rw-`), then **subtracts** your umask. New directories start with `777`.

```bash
$ umask                  # 0022 by default on most systems
$ touch newfile && ls -l newfile
-rw-r--r-- ...           # 666 & ~022 = 644

$ umask 077              # very private from now on in this shell
$ touch private && ls -l private
-rw------- ...           # 666 & ~077 = 600
```

Set persistently in `~/.bashrc` if you want.

## Special permission bits

Beyond `rwx` there are three special bits, shown in special positions.

### setuid (s) on a file

When set on an executable, the program runs with **the owner's privileges**, not the caller's.

Example: `/usr/bin/passwd` is owned by `root` and has setuid. That's how a normal user can change their password (which requires writing to `/etc/shadow`, a root-only file).

```bash
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root ... /usr/bin/passwd
   ^
   s in user-execute position = setuid

$ sudo chmod u+s ./myprog            # add setuid
$ sudo chmod 4755 ./myprog           # octal (4 = setuid)
```

> **DANGER:** setuid-root binaries are an attack vector. Audit them: `find / -perm -u+s -type f 2>/dev/null`.

### setgid (s) on a directory

Files created in this directory inherit the directory's **group**, not the creator's primary group. Used for shared team folders.

```bash
$ sudo mkdir /srv/devs && sudo chgrp devs /srv/devs
$ sudo chmod 2775 /srv/devs           # 2 = setgid
$ ls -ld /srv/devs
drwxrwsr-x 2 root devs ... /srv/devs
       ^
       s in group-execute position = setgid
```

Now any file created in `/srv/devs` belongs to group `devs` automatically.

### Sticky bit (t) on a directory

When set on a world-writable directory, **only the file's owner (or root) can delete it** — even though anyone can write to the directory. Used on `/tmp`.

```bash
$ ls -ld /tmp
drwxrwxrwt 19 root root 4096 May 21 13:00 /tmp
         ^
         t = sticky

$ sudo chmod +t mydir
$ sudo chmod 1777 mydir       # 1 = sticky
```

### Octal summary for special bits

| Value | Bit |
|---|---|
| 4 | setuid |
| 2 | setgid |
| 1 | sticky |

You prepend this as a 4th octal digit: `chmod 4755 file`, `chmod 2775 dir`, `chmod 1777 dir`.

## ACLs — extended permissions (advanced)

Sometimes 3 triplets are not enough — say you want user `raj` to have write access to a file but not the whole `devs` group. **ACL (Access Control Lists)** to the rescue.

```bash
$ sudo apt install acl
$ setfacl -m u:raj:rw file.txt          # give raj rw
$ getfacl file.txt
# file: file.txt
# owner: sakshi
# group: devs
user::rw-
user:raj:rw-          ← extra entry
group::r--
other::r--

$ ls -l file.txt
-rw-rw-r--+ ...      ← the `+` indicates an ACL is present
$ setfacl -x u:raj file.txt              # remove raj
$ setfacl -b file.txt                    # remove all ACLs
```

Use only when classic perms can't express your need.

## umask, sgid, ACLs — when to use what?

- **umask** — change default for new files in your shell.
- **chmod / chown** — set permissions on specific files.
- **setgid on dir** — team folder: any new file belongs to the team group.
- **setuid on binary** — let a non-root user run something privileged (rare; security risk).
- **sticky on dir** — public scratch folder where users can write but not delete each other's stuff.
- **ACLs** — fine-grained: per-user permissions beyond the owner/group/others triad.

## Reading `ls -l` output — full grammar

```
-rwxr-sr-T  2 sakshi devs  4096 May 21 13:00 deploy.sh
```

- char 1: type (`-`, `d`, `l`, `b`, `c`, `p`, `s`)
- chars 2–4: owner rwx — `s` replaces `x` when setuid; `S` if setuid + no x
- chars 5–7: group rwx — `s` replaces `x` when setgid; `S` if setgid + no x
- chars 8–10: others rwx — `t` replaces `x` when sticky; `T` if sticky + no x

## TL;DR

- Three triplets (owner/group/others) × three bits (rwx).
- `chmod`: symbolic (`u+x`) or octal (`755`).
- `chown user:group` to change ownership (root only for user).
- Special bits: **setuid** (run as owner), **setgid** (inherit group on dirs), **sticky** (only owner can delete in shared dir).
- Default new-file perms = `666 & ~umask`. Default `umask` is `022`.

---

## Practice tasks

1. Create `~/playground/file.txt` and change its mode so only you can read and write it. Verify with `ls -l`.
2. Make a script `hello.sh` executable for the owner and group, read-only for others.
3. Create a directory `/srv/share` group-owned by `devs` with setgid, so any new file inside belongs to `devs`.
4. Find every world-writable file in `/etc` (security audit).
5. Find every setuid binary on the system (`find / -perm -4000 -type f 2>/dev/null`).
6. Why does `~/.ssh` need to be `700` and `id_ed25519` need to be `600`?
7. What umask gives you `750` by default for new directories?

➡️ Next: [sudo & root](03-sudo-and-root.md)
