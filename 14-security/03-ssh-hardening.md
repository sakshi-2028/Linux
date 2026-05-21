# SSH Hardening

SSH is the door to your server. Defaults are okay, but a few tweaks dramatically reduce risk.

## The single most important changes

Edit `/etc/ssh/sshd_config`:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

After this:
- Nobody can SSH in as root.
- Nobody can SSH in with a password.
- Only keys work — meaning attackers can't brute-force.

That alone eliminates 99% of SSH attacks.

> **Don't apply blindly.** Make sure you have key-based access set up FIRST (`ssh-copy-id`). Test in a SECOND terminal before logging out of the first.

## Full hardening template

```
# /etc/ssh/sshd_config

# Protocol & ports
Port 22                          # consider a non-standard port (mild defence in depth)
Protocol 2
AddressFamily inet               # or any/inet/inet6 — restrict if you don't use IPv6

# Authentication
PermitRootLogin no
PasswordAuthentication no
ChallengeResponseAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
UsePAM yes

# Limits / timeouts
MaxAuthTries 3
MaxSessions 5
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2

# Allow-list users (very effective if you can)
AllowUsers sakshi raj
# AllowGroups admins

# Disable agent forwarding & X11 unless needed
AllowAgentForwarding no
AllowTcpForwarding no             # set "yes" if you legit need port forwarding
X11Forwarding no
PermitTunnel no

# SFTP (often still useful)
Subsystem sftp internal-sftp

# Strong crypto only
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com

# Logging
LogLevel VERBOSE
```

Apply:

```bash
$ sudo sshd -t                       # syntax check
$ sudo systemctl reload ssh          # apply
```

Verify the server is still reachable BEFORE closing your current session:

```bash
# In a NEW terminal on your laptop:
$ ssh user@server "echo OK"
OK
```

## Key best practices

- **Use Ed25519 keys.** `ssh-keygen -t ed25519`. Smaller, safer than RSA. RSA 2048 is also fine; 1024 is not.
- **Always use a passphrase.** Use `ssh-agent` so you only type it once per session.
- **One key per device.** Don't ship the same `id_ed25519` to your laptop, work machine, and CI server. If one is compromised, all are.
- **Audit `~/.ssh/authorized_keys`** periodically — remove keys you no longer recognize.
- **Use `ssh-keygen -p -f keyfile`** to add/change a passphrase on an existing key.

## Limiting SSH access by IP

You can also lock SSH down to specific source networks. With ufw:

```bash
$ sudo ufw delete allow ssh
$ sudo ufw allow from 203.0.113.0/24 to any port 22
```

Or in `/etc/ssh/sshd_config`:

```
Match Address 203.0.113.0/24
    PasswordAuthentication yes        # only this network can use password (for break-glass)
```

## Use a bastion host for production

Don't expose every prod server to the internet on port 22. Have a single **bastion** (jump box) which is the only SSH-reachable host; everything else only accepts SSH from the bastion's IP.

```
laptop ── SSH ──> bastion ── SSH ──> internal-server
```

In `~/.ssh/config`:

```
Host bastion
    HostName bastion.example.com
    User ops

Host internal-*
    ProxyJump bastion
```

## 2FA on SSH

Optional but powerful: require a second factor (TOTP code from Authy / Google Authenticator) in addition to your key.

```bash
$ sudo apt install libpam-google-authenticator
$ google-authenticator                    # as the user — generates QR
```

Edit `/etc/pam.d/sshd` and `/etc/ssh/sshd_config`:

```
# sshd_config
ChallengeResponseAuthentication yes
AuthenticationMethods publickey,keyboard-interactive
```

```
# /etc/pam.d/sshd  — append:
auth required pam_google_authenticator.so
```

Reload sshd. Now login requires key + TOTP code.

## Monitoring SSH

```bash
$ sudo tail -f /var/log/auth.log          # Debian/Ubuntu
$ sudo journalctl -fu ssh -p info          # systemd
$ sudo lastb -a | head                     # recent failed logins
$ sudo last -a | head                       # recent successful logins
```

## TL;DR

Minimum: `PermitRootLogin no`, `PasswordAuthentication no`, keys only.
Better: AllowUsers, fail2ban for brute-force, ssh-only-via-bastion for prod.
Test before you reload, keep a second session open while testing.

---

## Practice tasks

1. Disable password authentication on a test server. Confirm key-only works.
2. Move SSH off port 22 to 2222 (adjust your firewall too).
3. Configure `AllowUsers` to allow only your user.
4. Set up `ProxyJump` in `~/.ssh/config` to reach a host through a bastion.
5. Audit your `authorized_keys` and remove unknown keys.
6. (Optional) Enable Google Authenticator 2FA on a test box.

➡️ Next: [SELinux & AppArmor](04-selinux-apparmor.md)
