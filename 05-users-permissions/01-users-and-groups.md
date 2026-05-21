# Users & Groups

## The user model in 30 seconds

- Every Linux user has a **numeric UID** (User ID). The name is just a label.
- UID **0** is special — it is **root**. Root can do anything.
- UIDs **1–999** are reserved for **system users** (daemons like `www-data`, `mysql`).
- UIDs **1000+** are **regular human users**.
- Every user belongs to one **primary group** and zero or more **supplementary groups**.
- Groups also have a numeric **GID**.

## The four key files

| File | Holds | Readable by |
|---|---|---|
| `/etc/passwd` | account info (no passwords here despite the name) | everyone |
| `/etc/shadow` | encrypted password hashes + aging policy | root only |
| `/etc/group` | group definitions | everyone |
| `/etc/gshadow` | group passwords (rarely used) | root only |

### `/etc/passwd` format

```
sakshi:x:1000:1000:Sakshi Upadhyay,,,:/home/sakshi:/bin/bash
^^^^^^ ^ ^^^^ ^^^^ ^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^ ^^^^^^^^^
│      │ │    │    │                 │             └ login shell
│      │ │    │    │                 └ home directory
│      │ │    │    └ GECOS (full name, etc.) — comma-separated
│      │ │    └ primary GID
│      │ └ UID
│      └ password placeholder ('x' = hash is in /etc/shadow)
└ username
```

### `/etc/shadow` format (root only)

```
sakshi:$y$j9T$...long.hash...:19858:0:99999:7:::
       ^^^^^^^^^^^^^^^^^^^^ ^^^^^ ^ ^^^^^ ^
       │                    │     │ │     └ warn N days before expiry
       │                    │     │ └ max age in days
       │                    │     └ min days between changes
       │                    └ days since 1970 of last change
       └ password hash (yescrypt / sha512crypt / blank if disabled)
```

### `/etc/group`

```
devs:x:1010:sakshi,raj,priya
^^^^ ^ ^^^^ ^^^^^^^^^^^^^^^^
│    │ │    └ comma-separated list of MEMBERS (supplementary)
│    │ └ GID
│    └ group password ('x' = none)
└ group name
```

## Useful commands to inspect identity

```bash
$ whoami                   # current username
$ id                       # full identity: UID, primary GID, all groups
uid=1000(sakshi) gid=1000(sakshi) groups=1000(sakshi),27(sudo),100(users)

$ id raj                   # someone else's info
$ groups                   # which groups am I in?
$ groups raj               # which groups is raj in?
$ getent passwd sakshi     # account row (works with LDAP too)
$ getent group sudo
```

## Creating users

Two tools — `useradd` (low-level, scripts) and `adduser` (Debian/Ubuntu interactive wrapper).

### `useradd` (Debian/Ubuntu, RHEL — universal)

```bash
$ sudo useradd -m -s /bin/bash raj            # -m create home, -s set shell
$ sudo passwd raj                              # set password (interactive)
$ sudo useradd -m -s /bin/bash -G sudo,devs raj  # add to extra groups
$ sudo useradd -u 1500 -m raj                  # specific UID
```

Common flags:

| Flag | Effect |
|---|---|
| `-m` | create the home directory |
| `-s shell` | login shell (`/bin/bash`, `/usr/sbin/nologin`) |
| `-G g1,g2` | supplementary groups (comma-separated) |
| `-g group` | primary group |
| `-d /path` | custom home path |
| `-r` | system user (UID < 1000) |
| `-c "Full Name"` | GECOS comment |

### `adduser` (Debian/Ubuntu interactive)

```bash
$ sudo adduser raj
# Walks you through: password, full name, etc.
```

> **Tip:** On Debian/Ubuntu, `adduser` is what humans use; `useradd` is what scripts use.

## Modifying / deleting users

```bash
$ sudo usermod -aG docker sakshi          # ADD to a group (must include -a!)
$ sudo usermod -l newname oldname         # rename
$ sudo usermod -s /bin/zsh raj            # change shell
$ sudo usermod -L raj                      # lock account
$ sudo usermod -U raj                      # unlock
$ sudo chsh -s /bin/zsh                    # user changes own shell

$ sudo userdel raj                         # delete user (keeps home)
$ sudo userdel -r raj                      # delete user + home + mail
```

> **CRITICAL gotcha:** `usermod -G` **replaces** the group list. `usermod -aG` **appends**. Forgetting the `-a` will remove the user from every other group. Always use `-aG`.

## Groups

```bash
$ sudo groupadd devs                       # create group
$ sudo groupadd -g 1500 devs              # specific GID
$ sudo groupmod -n newname oldname        # rename
$ sudo groupdel devs                       # delete
```

Add a user to a group:

```bash
$ sudo usermod -aG devs raj                # the modern way
$ sudo gpasswd -a raj devs                 # alternative
$ sudo gpasswd -d raj devs                 # remove from group
```

> **Gotcha:** Group membership is applied at login. After `usermod -aG`, the user must **log out and back in** for `groups` to show the new group. Or run a new login shell: `su - $USER`.

## Passwords

```bash
$ passwd                                   # change your own password
$ sudo passwd raj                          # change someone else's
$ sudo passwd -l raj                       # lock (sets ! in shadow)
$ sudo passwd -u raj                       # unlock
$ sudo passwd -e raj                       # expire — force change at next login
$ chage -l raj                             # show aging info
$ sudo chage -M 90 raj                     # max 90 days between password changes
```

## Switching identity — `su` and `sudo -u`

```bash
$ su                                       # become root (asks ROOT password)
$ su -                                     # become root + full login shell
$ su - raj                                 # become raj (asks raj's password)
$ sudo -u raj whoami                       # run one command as raj
$ sudo -i                                  # interactive root shell (use sparingly)
$ sudo -s                                  # root shell, keep current env
```

> **Modern convention:** Disable root login (`passwd -l root`), give admins sudo. Less attack surface, full audit trail.

## Special users to know

| User | UID | Purpose |
|---|---|---|
| `root` | 0 | The administrator. Owns everything by default. |
| `nobody` | 65534 | Unprivileged user for services that should have no rights. |
| `www-data` (Debian) / `apache` / `nginx` | varies | The web server runs as this user. |
| `systemd-*` | varies | systemd's internal users. |
| `daemon`, `bin`, `sys` | low | Legacy system users. |

`cat /etc/passwd | awk -F: '$3 < 1000 {print}'` shows you the system users on your box.

## Home directory & dotfiles

When you create a user with `-m`, the system copies the skeleton from `/etc/skel` into the new home:

```bash
$ ls -la /etc/skel/
.bashrc
.profile
.bash_logout
```

Editing files in `/etc/skel` changes what *future* users get. Existing users are untouched.

## `nologin` shell — disable interactive login

For service accounts you don't want a human logging into:

```bash
$ sudo useradd -r -s /usr/sbin/nologin myservice
```

Trying to `su - myservice` will print "This account is currently not available."

## TL;DR

- Users = UIDs. Root = UID 0. Humans start at 1000.
- `/etc/passwd` (accounts), `/etc/shadow` (hashes, root only), `/etc/group` (groups).
- `useradd -m -s /bin/bash NAME` to create; `passwd NAME` to set password.
- **Always** `usermod -aG` (with `-a`!) when adding to a group.
- `id`, `groups`, `whoami`, `getent` to introspect.

---

## Practice tasks

1. Create a user `tester` with home directory, bash shell, and add them to the `sudo` group.
2. Show `tester`'s UID, GID, and group membership using `id`.
3. Lock the account, then unlock it.
4. Add `tester` to a new group `lab` (create the group first).
5. Look in `/etc/passwd` and find every user that has `/bin/bash` as their login shell.
6. From `/etc/passwd`, list all system users (UID < 1000).
7. Delete the `tester` user along with their home directory.

➡️ Next: [Permissions Deep Dive](02-permissions.md)
