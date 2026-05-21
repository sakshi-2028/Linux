# Network Basics & Tools

## 90-second TCP/IP recap

Every networked Linux box has:

- One or more **network interfaces** (`eth0`, `wlan0`, `ens33`, `lo`, `docker0`, …).
- Each interface has zero or more **IP addresses** (v4 like `192.168.1.10`, v6 like `fe80::1`).
- A **routing table** — "to reach network X, go via gateway Y on interface Z".
- A **DNS** config — how to resolve names like `google.com` to IPs.
- A **firewall** (`iptables` / `nftables` / `ufw` / `firewalld`).

Data travels through layers:

```
Application (HTTP, SSH, SMTP)
        ↕
Transport  (TCP, UDP)        ← ports live here
        ↕
Network    (IP)               ← addresses live here
        ↕
Link       (Ethernet, Wi-Fi)  ← MAC addresses live here
```

## `ip` — the modern swiss army knife

`ip` replaces the old `ifconfig`, `route`, `arp`, etc. Learn this; `ifconfig` is legacy.

```bash
$ ip a                            # show all interfaces with their IPs (short for `ip addr`)
$ ip -4 a                         # IPv4 only
$ ip -6 a                         # IPv6 only
$ ip -br a                        # brief, machine-readable
$ ip link                          # interface status (up/down) and MAC
$ ip route                         # routing table  (short: `ip r`)
$ ip route get 8.8.8.8             # which interface/gateway to reach 8.8.8.8?
$ ip neigh                         # ARP table (Layer-2 neighbors)
```

### Example `ip a` output

```
2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    link/ether aa:bb:cc:11:22:33 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.42/24 brd 192.168.1.255 scope global dynamic enp3s0
       valid_lft 86385sec preferred_lft 86385sec
    inet6 fe80::aabb:ccff:fe11:2233/64 scope link
       valid_lft forever preferred_lft forever
```

- `enp3s0` = interface name
- `link/ether ...` = MAC address
- `inet 192.168.1.42/24` = IPv4 with /24 mask
- `dynamic` = obtained via DHCP

### Bring an interface up/down, assign IP

```bash
$ sudo ip link set eth0 down
$ sudo ip link set eth0 up
$ sudo ip addr add 10.0.0.5/24 dev eth0       # add IP (not persistent across reboot)
$ sudo ip addr del 10.0.0.5/24 dev eth0
$ sudo ip route add default via 10.0.0.1       # add default gateway
```

To make changes persistent, configure your distro's network management:

- Ubuntu Server (modern): `/etc/netplan/*.yaml` → `sudo netplan apply`
- Ubuntu Desktop / RHEL: NetworkManager (`nmcli`, `nmtui`)
- Old RHEL: `/etc/sysconfig/network-scripts/ifcfg-*`

## DNS — name resolution

### `/etc/resolv.conf`

```
nameserver 1.1.1.1
nameserver 8.8.8.8
search example.com
```

On modern distros this is managed by `systemd-resolved` or NetworkManager. Edit cautiously — your changes may be overwritten on reboot.

### `/etc/hosts` — local overrides

```
127.0.0.1   localhost
192.168.1.50  staging.myapp.local
```

`/etc/hosts` is checked **before** DNS. Great for testing.

### `/etc/nsswitch.conf` — resolution order

Controls the order: `hosts: files dns` (the default) means try /etc/hosts then DNS.

### `dig` / `host` / `nslookup`

```bash
$ dig google.com                       # full dig output
$ dig +short google.com                # just the answer
$ dig MX gmail.com                     # mail servers
$ dig AAAA google.com                  # IPv6 record
$ dig @8.8.8.8 example.com             # query a specific server
$ dig -x 8.8.8.8                       # reverse lookup
$ host google.com                      # simpler
```

`dig +trace google.com` shows the recursive lookup root → TLD → authoritative. Educational.

## Reachability

### `ping` — ICMP echo

```bash
$ ping google.com                  # forever — Ctrl+C to stop
$ ping -c 4 google.com             # 4 packets and exit
$ ping -i 0.2 google.com           # 0.2s interval
$ ping -s 1500 google.com          # bigger packets
$ ping -f -c 100 host              # flood (root, careful)
```

> **Note:** Many cloud VMs block ICMP — `ping` failing doesn't always mean the host is down.

### `traceroute` / `tracepath`

Shows every router (hop) between you and a destination:

```bash
$ traceroute google.com
$ tracepath google.com             # no root required, similar
$ mtr google.com                   # interactive combined ping+traceroute (very nice)
```

### `nc` (netcat) — TCP/UDP swiss army knife

```bash
$ nc -zv example.com 443           # test if port 443 is reachable (TCP)
$ nc -zvu host 53                  # UDP
$ nc -l 9999                       # listen on port 9999 (basic server)
$ echo "hello" | nc host 9999      # send a string to a port
$ nc -lvk -p 8080                  # keep listening across connections
```

netcat is the duct tape of network debugging.

## Identifying your public IP / interface

```bash
$ hostname -I                      # all IPs
$ ip route get 1.1.1.1             # what's my default route + source IP
$ curl ifconfig.me                  # what's my public IP from outside
$ curl -4 ifconfig.co              # IPv4 only
```

## TL;DR

- `ip a` / `ip r` are the new `ifconfig` / `route`. Master them.
- DNS lives in `/etc/resolv.conf` (often managed by systemd-resolved). Test with `dig`.
- `/etc/hosts` overrides DNS for quick testing.
- `ping`, `traceroute`, `mtr`, `nc` for reachability.

---

## Practice tasks

1. Show all IPv4 addresses on your machine in one line.
2. What's your default gateway? Which interface goes through it?
3. Add an entry to `/etc/hosts` so `myapp.local` resolves to `127.0.0.1`. Verify with `ping`.
4. Use `dig` to find the MX records for `gmail.com`.
5. Test if `google.com:443` is reachable from your machine using `nc`.
6. Find your public IP without opening a browser.

➡️ Next: [Sockets, Ports & Services](02-ports-and-sockets.md)
