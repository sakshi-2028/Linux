# Cheatsheet — Security

## Firewall (ufw)

```bash
sudo ufw status verbose
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 80,443/tcp
sudo ufw allow from 10.0.0.0/24 to any port 22
sudo ufw limit ssh                       # rate-limit (anti-brute)
sudo ufw enable                           # ALWAYS allow ssh first!
sudo ufw disable
sudo ufw status numbered && sudo ufw delete 3
sudo ufw logging on
```

## firewalld (RHEL/Fedora)

```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --zone=public --add-service=http --permanent
sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
```

## fail2ban

```bash
sudo systemctl enable --now fail2ban

# /etc/fail2ban/jail.local
[sshd]
enabled  = true
maxretry = 5
findtime = 10m
bantime  = 1h

sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo fail2ban-client set sshd unbanip 1.2.3.4
sudo fail2ban-client set sshd banip 1.2.3.4
```

## SSH hardening (`/etc/ssh/sshd_config`)

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
AllowUsers sakshi
ClientAliveInterval 300
```

```bash
sudo sshd -t                              # test
sudo systemctl reload ssh
```

## Keys

```bash
ssh-keygen -t ed25519 -C "me@laptop"
ssh-copy-id user@host
ssh-add ~/.ssh/id_ed25519                # cache passphrase
ssh-add -l

# Permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519 ~/.ssh/authorized_keys ~/.ssh/config
```

## Security audit

```bash
# Setuid binaries (potential attack surface)
sudo find / -perm -4000 -type f 2>/dev/null

# World-writable files
sudo find / -perm -o+w -type f 2>/dev/null

# Recent failed logins
sudo lastb | head
sudo tail -50 /var/log/auth.log
sudo journalctl -u ssh -p info --since "1 day ago" | grep -i fail

# Currently listening
sudo ss -tulpn

# Lynis audit
sudo apt install lynis && sudo lynis audit system
```

## SELinux quick

```bash
sestatus
sudo setenforce 0      # permissive (debug)
sudo setenforce 1      # enforcing

ls -Z /etc/nginx/nginx.conf            # show context
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/web(/.*)?"
sudo restorecon -Rv /srv/web

sudo semanage port -a -t http_port_t -p tcp 8888

sudo ausearch -m AVC -ts recent         # recent denials
sudo audit2allow -a -M mypol            # generate policy
sudo semodule -i mypol.pp
```

## AppArmor quick

```bash
sudo apparmor_status
sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx
sudo aa-complain /etc/apparmor.d/usr.sbin.nginx
sudo aa-disable /etc/apparmor.d/usr.sbin.nginx
sudo aa-genprof /path/to/program
```

## TLS / certbot

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d example.com -d www.example.com
sudo certbot renew --dry-run
```

## Unattended security updates

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure --priority=low unattended-upgrades
```
