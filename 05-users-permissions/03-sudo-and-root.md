# sudo & root

Root (UID 0) can do anything — read, write, delete, kill any process. Modern Linux best practice is to **NEVER log in as root**. Instead, regular users get **sudo** rights to run individual commands with root privilege.

## Why not just use root?

- **Audit trail.** `sudo` logs every command in `/var/log/auth.log` (or `journalctl`). `su -` then a hundred commands later — no record of who did what.
- **Mistakes are blast-radius-limited.** A typo in a root shell can kill the system; a typo before `sudo` just gives "command not found."
- **Multi-admin teams.** If two people share the root password, you can't tell who broke production.
- **Compliance.** Most security frameworks require named, auditable admin accounts.

## Basic sudo

```bash
$ sudo apt update                       # run as root
$ sudo -u www-data ls /var/www          # run as another user
$ sudo -i                               # interactive root shell (use sparingly)
$ sudo -s                               # root shell, your env preserved
$ sudo -k                               # forget cached credentials (logout sudo)
$ sudo !!                               # re-run previous command with sudo
```

By default sudo caches your credentials for **5–15 minutes** — you don't have to retype your password for every command.

## /etc/sudoers — who can do what

The file `/etc/sudoers` controls sudo. **Never edit it directly** — use `visudo`, which validates syntax before saving (a broken sudoers file means nobody can sudo, including you).

```bash
$ sudo visudo
```

Common entries:

```
# Format:
# USER  HOST=(RUNAS:RUNAS_GROUP) NOPASSWD: COMMANDS

root    ALL=(ALL:ALL) ALL                # root can do anything
%sudo   ALL=(ALL:ALL) ALL                # members of the `sudo` group → full sudo
%admin  ALL=(ALL) NOPASSWD: /usr/bin/apt # admins can run apt without password
deploy  ALL=(www-data) NOPASSWD: /usr/local/bin/restart-app
```

Lines starting with `%` are group rules.

### NOPASSWD — proceed with caution

`NOPASSWD` skips the password prompt. Useful for CI / scripts / cron jobs, dangerous for interactive users — a malicious site of typing can do real damage.

```
deploy ALL=(ALL) NOPASSWD: /usr/local/bin/deploy.sh
```

Only the listed binary path is passwordless; other sudo commands still need password.

## Drop-in files in `/etc/sudoers.d/`

Best practice: don't edit `/etc/sudoers` directly. Add files in `/etc/sudoers.d/`:

```bash
$ sudo visudo -f /etc/sudoers.d/devs

# Inside:
%devs ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart myapp
```

Use names without dots/tildes (matched by `sudo` rules). Permissions: `0440`, owned root:root.

## Who is in the sudo / wheel group?

The default "admin" group varies by distro:

| Distro | Admin group |
|---|---|
| Ubuntu / Debian | `sudo` |
| RHEL / Fedora / CentOS | `wheel` |
| openSUSE | `wheel` |

```bash
$ getent group sudo            # Ubuntu/Debian
$ getent group wheel           # RHEL
```

Add a user to it:

```bash
$ sudo usermod -aG sudo raj           # Debian/Ubuntu
$ sudo usermod -aG wheel raj          # RHEL/Fedora
```

User must log out and back in for membership to apply.

## Inspecting your own sudo rights

```bash
$ sudo -l                  # what can I run with sudo?
User sakshi may run the following commands on host:
    (ALL : ALL) ALL
```

Useful when you log into a new server and want to know your reach.

## Logs — what sudo recorded

```bash
$ sudo grep sudo /var/log/auth.log | tail        # Debian/Ubuntu
$ sudo journalctl _COMM=sudo                      # systemd-based
```

Every command, who ran it, when, from which terminal.

## Common sudo gotchas

### Redirection happens in your shell, not under sudo

```bash
$ sudo echo "x" > /etc/foo           # FAILS — > runs in your unprivileged shell
bash: /etc/foo: Permission denied

# Fix 1: tee
$ echo "x" | sudo tee /etc/foo
$ echo "x" | sudo tee -a /etc/foo    # append

# Fix 2: explicit shell
$ sudo sh -c 'echo "x" > /etc/foo'
```

### Aliases don't survive sudo by default

```bash
$ alias ll='ls -la'
$ sudo ll
sudo: ll: command not found
```

Either type the full command, or in your `~/.bashrc`:

```bash
alias sudo='sudo '            # the trailing space lets sudo respect aliases
```

### Environment variables are stripped

For security, sudo wipes most environment variables. To pass one through:

```bash
$ MY_VAR=x sudo -E mycommand           # -E preserves env
$ sudo env MY_VAR=x mycommand          # explicit
```

### sudo asks for the user's password, su asks for root's

- `sudo` → type **your** password. Authentication confirms it's still you.
- `su` → type the **target user's** password (default: root's).

That's why modern systems disable root login and require admins to use sudo — there is no root password to share.

### "user not in sudoers" — locked out?

If your only admin user is removed from sudoers and root login is disabled, you're locked out. Recovery:
- Boot to single-user mode (GRUB → edit kernel line → add `init=/bin/bash`) → remount root rw → fix.

## Best practices

1. **Disable root login:** `sudo passwd -l root` (locks root password).
2. **Add admins to `sudo` (or `wheel`) group**, don't rewrite sudoers per-user.
3. **Use `visudo` or `visudo -f /etc/sudoers.d/x`** — never edit live.
4. **Be conservative with NOPASSWD.** Only specific commands, ideally scripts you control.
5. **Audit `sudo -l` and `auth.log`** periodically.
6. **`sudo -i` for long admin sessions** — better than `su` because of the audit trail.

## TL;DR

- Don't use root directly — use sudo.
- `sudo CMD` runs CMD as root after authenticating with **your** password.
- `/etc/sudoers` edited via `visudo`; better still use `/etc/sudoers.d/`.
- Watch out for redirection (`>` runs in your shell, not sudo).
- Check your rights with `sudo -l`; check logs in `auth.log` / journal.

---

## Practice tasks

1. Run `sudo -l` and read what you're allowed to do.
2. Create a sudoers drop-in file allowing the `devs` group to restart `nginx` without a password.
3. Why does `sudo echo "x" > /root/file` fail? Fix it two different ways.
4. Add a user `ops` and grant them passwordless `apt update` and `apt upgrade -y` only.
5. Find every sudo invocation by user `sakshi` in the past day from the auth log.
6. What's the difference between `sudo -i` and `sudo su`?

➡️ Section complete! Next: [06 — Processes](../06-processes/)
