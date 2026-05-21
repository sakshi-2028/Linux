# Production Server Setup Checklist

A fresh cloud VM out of the box is NOT production-ready. Here's the baseline I run on every new Ubuntu LTS server before deploying anything.

## 1. Provision

- Pick a small instance (e.g., DigitalOcean $6/month, t3.micro, e2-small).
- Use **Ubuntu 22.04 LTS** unless your team standardizes on something else.
- Set a strong root password during provisioning, even though we're about to disable root login.
- Add **your SSH key** in the provider console — so first login is key-based, no password.

## 2. First login & system update

```bash
$ ssh root@<server-ip>

# Update everything
# apt update && apt upgrade -y
# apt install -y vim htop tmux curl wget git ufw fail2ban unattended-upgrades
# timedatectl set-timezone UTC
```

## 3. Create a non-root user

```bash
# adduser sakshi                # interactive: set password
# usermod -aG sudo sakshi        # add to sudoers
# rsync -av --chown=sakshi:sakshi /root/.ssh /home/sakshi/
                                  # copy your SSH key to new user
# chmod 700 /home/sakshi/.ssh
# chmod 600 /home/sakshi/.ssh/authorized_keys
```

Test from your laptop in a **new** terminal:

```bash
$ ssh sakshi@<server-ip>
$ sudo whoami
root           # good — sudo works
```

Don't close the original root session yet — it's your fallback if something breaks.

## 4. Lock down SSH

Edit `/etc/ssh/sshd_config`:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
AllowUsers sakshi
```

Test and reload:

```bash
$ sudo sshd -t
$ sudo systemctl reload ssh
```

In a **new** terminal verify you can still log in. **Now** close the root session.

## 5. Firewall

```bash
$ sudo ufw default deny incoming
$ sudo ufw default allow outgoing
$ sudo ufw allow ssh
$ sudo ufw allow 80/tcp
$ sudo ufw allow 443/tcp
$ sudo ufw enable
$ sudo ufw status verbose
```

If you moved SSH to port 2222: `sudo ufw allow 2222/tcp` BEFORE enabling.

## 6. fail2ban

```bash
$ sudo cp /etc/fail2ban/jail.{conf,local}
$ sudo nano /etc/fail2ban/jail.local
# Set bantime=1h, maxretry=5 for [sshd]
$ sudo systemctl restart fail2ban
$ sudo fail2ban-client status sshd
```

## 7. Automatic security updates

```bash
$ sudo apt install -y unattended-upgrades
$ sudo dpkg-reconfigure --priority=low unattended-upgrades
```

Edit `/etc/apt/apt.conf.d/50unattended-upgrades` if you want to widen what auto-updates. Default is security updates only — that's the right setting for most.

## 8. Time sync

```bash
$ timedatectl
# Confirm "System clock synchronized: yes"
# Use UTC unless you have a specific reason not to:
$ sudo timedatectl set-timezone UTC
```

NTP daemon is usually pre-installed (`systemd-timesyncd` or `chronyd`).

## 9. Hostname & /etc/hosts

```bash
$ sudo hostnamectl set-hostname web1.example.com
$ sudo nano /etc/hosts
# 127.0.0.1 localhost
# 127.0.1.1 web1.example.com web1
```

## 10. Resource limits & sysctl tweaks (for high-traffic servers)

`/etc/sysctl.d/99-tuning.conf`:

```
fs.file-max = 2097152
net.core.somaxconn = 4096
net.ipv4.tcp_tw_reuse = 1
vm.swappiness = 10
```

```bash
$ sudo sysctl --system
```

`/etc/security/limits.d/99-nofile.conf`:

```
* soft nofile 65535
* hard nofile 65535
```

For systemd services, add `LimitNOFILE=65535` to the unit instead.

## 11. Swap (if low RAM)

If RAM < 4 GB, add a swap file (covered in [10-disk-storage](../10-disk-storage/02-partitions-and-mounts.md)):

```bash
$ sudo fallocate -l 2G /swapfile
$ sudo chmod 600 /swapfile
$ sudo mkswap /swapfile
$ sudo swapon /swapfile
$ echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## 12. Backup something — anything

Even before deploying, set up *some* form of backup:

- Provider snapshots (DigitalOcean, AWS EBS) — easy.
- `restic` or `borgbackup` to S3 / B2 / a remote box.
- Daily `rsync --link-dest` to a separate disk/host.

A server without backups is a server waiting to lose data.

## 13. Monitoring & logs

Install `node_exporter` to feed Prometheus, OR install **Netdata** for an instant dashboard:

```bash
$ bash <(curl -Ss https://my-netdata.io/kickstart.sh)
```

Set up log shipping if part of a fleet — Loki, ELK, Datadog, etc.

## 14. Deploy the actual app

After all the above:

- Install runtime (`apt install python3 python3-pip` or install Node via nvm, Go binary, etc.)
- Create an app user: `sudo useradd -r -m -s /usr/sbin/nologin myapp`
- Clone repo into `/srv/myapp` or `/opt/myapp`.
- Write a systemd unit (see [11-services-systemd](../11-services-systemd/)).
- Install + configure nginx (see [02-nginx](02-nginx.md)).
- Get TLS via certbot.

## Sanity checklist before exposing to the world

- [ ] `whoami` → not root
- [ ] `sudo -l` works
- [ ] `ufw status` → active, only expected ports
- [ ] `fail2ban-client status sshd` → enabled
- [ ] `systemctl status unattended-upgrades` → active
- [ ] No surprise listeners: `sudo ss -tulpn`
- [ ] `df -h` → not 80%+ on `/`
- [ ] Time is in sync: `timedatectl`
- [ ] Backup is configured & tested
- [ ] DNS points to this server, TLS works
- [ ] `ssh -p <port> user@host` works from your laptop's `~/.ssh/config`

## TL;DR

Order: update → non-root user → SSH lockdown → firewall → fail2ban → unattended-upgrades → swap → backup → app.

---

## Practice tasks

1. Spin up a $5 DigitalOcean droplet (or AWS free-tier EC2). Go through the entire checklist on it.
2. Once it's locked down, verify with `nmap` from outside that only 22, 80, 443 are open.
3. Set up a fresh backup pattern with restic to a B2/S3 bucket.
4. Run `lynis audit system` and address the top recommendations.
5. Tear it down. Repeat from scratch. The second time, time yourself.

➡️ Next: [Deploying a Real App](04-deploy-real-app.md)
