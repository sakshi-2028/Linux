# Firewall — ufw, iptables, nftables

## What a Linux firewall actually is

Inside the kernel, a packet-filtering framework called **netfilter** inspects every packet and decides: accept, drop, or modify. The userspace tools you'll use to write rules are:

- **`iptables`** — classic, ubiquitous, but being phased out.
- **`nftables`** — modern replacement (cleaner syntax, same kernel hooks). Default on RHEL 8+.
- **`ufw`** (Uncomplicated Firewall) — friendly wrapper, default on Ubuntu.
- **`firewalld`** — zone-based wrapper, default on RHEL/Fedora.

For everyday server admin, you'll use `ufw` (Ubuntu) or `firewalld` (RHEL). Drop down to `iptables`/`nftables` only when you need precision.

## `ufw` — Ubuntu's friendly firewall

```bash
$ sudo ufw status                            # current state
Status: inactive

$ sudo ufw default deny incoming             # deny all incoming by default
$ sudo ufw default allow outgoing            # allow our own outbound

$ sudo ufw allow ssh                         # by service name (reads /etc/services)
$ sudo ufw allow 22/tcp                       # by port + protocol
$ sudo ufw allow 80,443/tcp                   # multiple ports
$ sudo ufw allow from 203.0.113.5             # from a specific IP
$ sudo ufw allow from 10.0.0.0/24 to any port 22   # restrict by source CIDR

$ sudo ufw deny 25/tcp                        # block a port
$ sudo ufw limit ssh                          # rate-limit (auto-block brute force)

$ sudo ufw enable                             # activate firewall (asks confirm if via ssh)
$ sudo ufw disable
$ sudo ufw reload

$ sudo ufw status numbered                    # rules with numbers
$ sudo ufw delete 3                            # delete rule 3
$ sudo ufw delete allow 80                    # delete by spec

$ sudo ufw logging on                         # log denied packets to /var/log/ufw.log
```

> **CRITICAL:** Before enabling ufw on a remote server, ALWAYS allow ssh first. Otherwise you lock yourself out. Use `sudo ufw allow ssh && sudo ufw enable`.

### Recommended baseline for a web server

```bash
$ sudo ufw default deny incoming
$ sudo ufw default allow outgoing
$ sudo ufw allow ssh
$ sudo ufw allow 80/tcp
$ sudo ufw allow 443/tcp
$ sudo ufw enable
```

That's it. The rest of the world can only reach SSH, HTTP, HTTPS — nothing else.

## `firewalld` — RHEL/Fedora's zone-based firewall

```bash
$ sudo systemctl enable --now firewalld

$ sudo firewall-cmd --state                     # is it on?
$ sudo firewall-cmd --get-zones                 # zones: public, internal, dmz, ...
$ sudo firewall-cmd --get-default-zone

$ sudo firewall-cmd --zone=public --list-all    # what's allowed in public?
$ sudo firewall-cmd --zone=public --add-service=http --permanent
$ sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent
$ sudo firewall-cmd --reload                    # apply permanent rules

$ sudo firewall-cmd --zone=public --remove-service=http --permanent
$ sudo firewall-cmd --runtime-to-permanent      # save runtime to disk
```

`--permanent` writes the change to disk; runtime (without it) is in-memory only. Use both or remember to save.

## `iptables` — classic

iptables organizes rules in **tables** (filter, nat, mangle), **chains** (INPUT, OUTPUT, FORWARD), and rules within each chain.

```bash
$ sudo iptables -L -n -v                        # list filter table
$ sudo iptables -L INPUT -n -v --line-numbers
$ sudo iptables -t nat -L                       # NAT table

# Allow established + related (the foundation rule):
$ sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Allow SSH:
$ sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow HTTP/HTTPS:
$ sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
$ sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Allow loopback:
$ sudo iptables -A INPUT -i lo -j ACCEPT

# Drop everything else:
$ sudo iptables -P INPUT DROP

# Block a specific IP:
$ sudo iptables -I INPUT -s 198.51.100.5 -j DROP
```

Persisting iptables across reboots:

```bash
$ sudo apt install iptables-persistent
$ sudo netfilter-persistent save
```

> iptables rules are NOT persistent by default. Without iptables-persistent (or equivalent), a reboot wipes them.

## `nftables` — the modern interface

```bash
$ sudo nft list ruleset                          # show everything

$ sudo nft add table inet filter
$ sudo nft add chain inet filter input { type filter hook input priority 0 \; policy drop \; }
$ sudo nft add rule inet filter input ct state established,related accept
$ sudo nft add rule inet filter input iif lo accept
$ sudo nft add rule inet filter input tcp dport 22 accept
$ sudo nft add rule inet filter input tcp dport { 80, 443 } accept
```

Persist via `/etc/nftables.conf` and `systemctl enable --now nftables`.

nftables config is one file with a clean grammar. Once you write a few rules it reads naturally.

## Reading current rules end-to-end

For a quick "what is this server actually filtering?":

```bash
$ sudo iptables -L -n -v
$ sudo nft list ruleset
$ sudo ufw status verbose
$ sudo firewall-cmd --list-all
```

(Use whichever your distro is configured for.)

## Cloud security groups vs host firewall

In cloud environments (AWS, GCP, Azure, DO), there's also a **network-level firewall** (security group / VPC firewall) outside the VM. **Both** filter. If a port is open in the host firewall but blocked at the cloud level, traffic still can't reach. Configure both consistently.

## TL;DR

- Default deny incoming. Allow only the few ports you need (22, 80, 443).
- Ubuntu → `ufw`. RHEL → `firewalld`. Underneath both = netfilter (`iptables` / `nftables`).
- Persist rules across reboots — `iptables-persistent`, `--permanent`, or `nftables.conf`.
- Always allow ssh BEFORE enabling the firewall on remote machines.

---

## Practice tasks (test VM!)

1. On Ubuntu: configure ufw to allow ssh and HTTP/HTTPS, deny everything else.
2. On the same VM, try `nc -zv <vm_ip> 25` from another machine. Should be blocked.
3. Rate-limit ssh with `ufw limit ssh`. Watch `/var/log/ufw.log` after a few rapid connects.
4. List all current iptables rules numerically.
5. (Advanced) Write an nftables config that does the same as your ufw setup, and apply it.
6. What happens if you `ufw enable` on a remote box without allowing ssh first?

➡️ Next: [fail2ban](02-fail2ban.md)
