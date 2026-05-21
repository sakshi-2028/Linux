# SSH

**SSH** (Secure Shell) is how you log into Linux servers. It's also how you copy files (`scp`, `rsync`), tunnel ports, mount remote filesystems, push to GitHub, and run remote commands non-interactively. Master it.

## The basics

```bash
$ ssh user@host                       # login with password (if enabled)
$ ssh user@host -p 2222               # non-default port
$ ssh -i ~/.ssh/specific_key user@host
$ ssh user@host "ls /etc"             # run one command and exit
$ ssh -A user@host                    # forward your SSH agent (use carefully)
$ ssh -t user@host "sudo nano /etc/hosts"   # -t allocates a TTY (needed for interactive sudo)
$ ssh -v user@host                    # verbose (debug) — use -vv or -vvv for more
```

## SSH keys (better than passwords, always)

Passwords get brute-forced. Keys don't.

### Generate a key pair

```bash
$ ssh-keygen -t ed25519 -C "sakshi@laptop"
# Or for compatibility with old systems:
$ ssh-keygen -t rsa -b 4096 -C "sakshi@laptop"
```

This creates two files in `~/.ssh/`:
- **`id_ed25519`** — your **private key**. NEVER share. Protected by an optional passphrase.
- **`id_ed25519.pub`** — your **public key**. Goes on every server you want to log into.

### Send your public key to a server

```bash
$ ssh-copy-id user@host                       # the easy way
$ ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host
```

Or manually:

```bash
$ ssh user@host "mkdir -p ~/.ssh && chmod 700 ~/.ssh"
$ cat ~/.ssh/id_ed25519.pub | ssh user@host "cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

After this, `ssh user@host` should log in without a password (or only with your **passphrase**, locally — never the server's password).

### Permission requirements (will fail if wrong!)

```
~/.ssh/                      700
~/.ssh/authorized_keys       600
~/.ssh/id_ed25519            600
~/.ssh/id_ed25519.pub        644
~/.ssh/config                600
```

If your private key is too open (e.g., 644), ssh will refuse to use it.

## SSH agent — passphrase memory

If your private key has a passphrase, the agent unlocks it once and caches it.

```bash
$ eval "$(ssh-agent -s)"
Agent pid 12345

$ ssh-add ~/.ssh/id_ed25519             # type passphrase ONCE
Enter passphrase: ...
Identity added.

$ ssh-add -l                             # list loaded keys
$ ssh-add -D                             # remove all
```

On macOS, integrate with the Keychain: `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`.

## `~/.ssh/config` — shortcut everything

```ssh-config
# ~/.ssh/config

Host prod
    HostName prod.example.com
    User sakshi
    Port 2222
    IdentityFile ~/.ssh/prod_key

Host github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github

Host bastion
    HostName 203.0.113.5
    User ops

Host internal-*
    ProxyJump bastion
    User sakshi
```

Now `ssh prod` does all that. `ssh internal-db1` jumps through the bastion automatically.

## Port forwarding (tunnels)

### Local forward — `-L`

"Map a port on my machine to a remote port reachable from the server."

```bash
$ ssh -L 5432:localhost:5432 user@dbserver
```

After connecting, `localhost:5432` on **your laptop** connects to `localhost:5432` on the server — useful when the DB is bound to localhost on the server and you can't reach it directly.

### Remote forward — `-R`

"Map a port on the remote to my machine."

```bash
$ ssh -R 8080:localhost:3000 user@server
```

Anyone on the server hitting `localhost:8080` reaches your laptop's port 3000. Used for exposing local dev servers to remote networks.

### Dynamic SOCKS proxy — `-D`

```bash
$ ssh -D 1080 user@server
# Configure your browser to use SOCKS5 localhost:1080 → traffic exits the server.
```

### Run tunnel without opening a shell — `-N -f`

```bash
$ ssh -fN -L 5432:localhost:5432 user@db   # backgrounded, no shell
```

### `ssh -J` ProxyJump — bastion hop

```bash
$ ssh -J bastion-host private-host
```

Equivalent to setting up an SSH connection through `bastion-host` to reach `private-host` (a server with no public IP).

## Running a remote command and capturing output

```bash
$ ssh server "uptime"
$ ssh server "uname -a" > kernel.txt

$ for h in web1 web2 web3; do
    echo "=== $h ==="
    ssh $h "df -h /"
  done
```

For more than a handful of hosts, use **Ansible** instead.

## `sshfs` — mount a remote filesystem over SSH

```bash
$ sudo apt install sshfs
$ mkdir ~/mnt/server
$ sshfs user@server:/var/www ~/mnt/server
$ fusermount -u ~/mnt/server                # unmount
```

Now `~/mnt/server` is the server's `/var/www`. Slower than NFS but auth is free.

## Server-side: configure `sshd` securely

`/etc/ssh/sshd_config`. Common hardening:

```
Port 2222                                # non-default port (mild defence)
PermitRootLogin no                       # never login as root over ssh
PasswordAuthentication no                # keys only
PubkeyAuthentication yes
PermitEmptyPasswords no
ChallengeResponseAuthentication no
AllowUsers sakshi raj                    # explicit allowlist
ClientAliveInterval 300                  # keepalive
LoginGraceTime 30
MaxAuthTries 3
```

After edits:

```bash
$ sudo sshd -t                            # validate config
$ sudo systemctl reload ssh               # apply
```

> **CRITICAL:** Keep your existing SSH session open while testing changes. If your reload locks you out, you'll need console access.

## Diagnosing "I can't ssh in"

Checklist (work through in order):

1. **Network reachable?** `ping host`. `nc -zv host 22`.
2. **Daemon listening?** On the server: `sudo ss -tulpn | grep :22`.
3. **Firewall?** `sudo ufw status` (Ubuntu) or `sudo iptables -L -n`.
4. **fail2ban or providers' security group blocking your IP?**
5. **Key permissions correct?** `ls -la ~/.ssh/`.
6. **Server logs:** `sudo journalctl -u ssh -n 50` or `/var/log/auth.log`.
7. **Verbose client:** `ssh -vvv user@host` — almost always reveals the issue.

## TL;DR

- Generate keys with `ssh-keygen -t ed25519`. Put `*.pub` on servers (`ssh-copy-id`).
- Use `~/.ssh/config` for aliases — saves typing.
- `-L` forward local, `-R` remote, `-D` SOCKS, `-J` bastion jump.
- Disable password auth on production servers. Disable root login.
- `ssh -vvv` shows you exactly what's happening when login fails.

---

## Practice tasks

1. Generate an Ed25519 key pair.
2. Copy your public key to a server with `ssh-copy-id`.
3. Add a `Host` block to `~/.ssh/config` so you can do `ssh prod`.
4. Set up a local port forward: forward your local 8080 to the server's 80.
5. Mount a remote directory locally with `sshfs`.
6. Disable password authentication and root login on a test server.
7. Look at `/var/log/auth.log` and count failed login attempts in the past hour.

➡️ Next: [Transferring Files](04-scp-rsync-curl.md)
