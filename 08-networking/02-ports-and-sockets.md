# Sockets, Ports & Services

## TCP/UDP ports — 30 seconds

Every TCP or UDP connection is a 4-tuple: `(src_ip, src_port, dst_ip, dst_port)`.

- **Ports 0–1023** = "well-known" (HTTP 80, HTTPS 443, SSH 22, DNS 53). Binding requires root (or `CAP_NET_BIND_SERVICE`).
- **Ports 1024–49151** = "registered" (e.g., 3306 MySQL, 5432 Postgres, 6379 Redis).
- **Ports 49152–65535** = ephemeral (used by clients for outgoing connections).

`/etc/services` maps names to port numbers.

## `ss` — socket statistics (modern, fast)

Replaces `netstat`. Same flags, ~10x faster.

```bash
$ ss -tulpn                # the most useful single command
```

Decode:
- `-t` TCP
- `-u` UDP
- `-l` LISTENING
- `-p` show process (root for full info)
- `-n` numeric (don't resolve names — much faster)

```bash
State    Local Address:Port       Peer Address:Port    Process
LISTEN   0.0.0.0:22                0.0.0.0:*            users:(("sshd",pid=820,fd=3))
LISTEN   127.0.0.1:5432            0.0.0.0:*            users:(("postgres",pid=901,fd=5))
LISTEN   *:80                      *:*                  users:(("nginx",pid=1023,fd=6))
```

### Common variants

```bash
$ ss -tulpn                     # listening TCP/UDP, with PIDs
$ ss -tan                        # all TCP sockets (listening + established)
$ ss -tn state established       # only ESTABLISHED TCP
$ ss -s                          # summary
$ ss -tn dst :443                # connections going to port 443
$ ss -tn src 10.0.0.5            # sockets sourced from 10.0.0.5
```

## Old `netstat` (still works on legacy systems)

```bash
$ netstat -tulpn        # same idea as ss -tulpn
$ netstat -rn           # routing table (numeric)
$ netstat -i            # interface stats
```

> If `netstat` isn't installed, you may need `apt install net-tools`. Modern distros prefer `ss` and `ip`.

## `lsof -i` — sockets via the file API

```bash
$ sudo lsof -i :443             # what's bound to 443?
$ sudo lsof -i TCP -sTCP:LISTEN # all TCP listeners
$ sudo lsof -i -u sakshi        # what is sakshi's stuff listening on?
$ sudo lsof -i @10.0.0.5        # connections to/from a specific IP
```

`lsof` joins multiple worlds — it knows about file descriptors, so it can tell you which **process** holds a socket. Often the most readable view.

## `nmap` — port scanner (use on hosts you own)

```bash
$ sudo apt install nmap

$ nmap localhost                       # default TCP scan
$ nmap -p- target.host                  # all 65535 ports (slow)
$ nmap -sV target.host                  # detect service versions
$ nmap -O target.host                   # OS fingerprint (needs root)
$ nmap -sU target.host                  # UDP scan
```

> **Legal:** Only scan hosts you own or have explicit permission for. Random port scans are illegal in many jurisdictions and will trigger your provider's abuse team.

## What's actually listening, and why

```bash
$ sudo ss -tulpn | sort
```

You want to see only what you intend to be listening. If unfamiliar processes appear, investigate. Surprise listeners = often malware on compromised servers.

## Mapping a process → port → service

```bash
$ ss -tulpn | grep nginx
LISTEN  0.0.0.0:80  ...  users:(("nginx",pid=1023,fd=6))

$ sudo cat /proc/1023/cmdline | tr '\0' ' '
nginx: master process /usr/sbin/nginx ...

$ sudo systemctl status nginx           # find the systemd service
```

## Firewall and "I can't reach the port"

You hit "the port is open but nothing connects." Checklist:

1. Is the service really listening? `ss -tulpn | grep <port>`.
2. Is it bound to `0.0.0.0` (all interfaces) or only `127.0.0.1` (local)? A `localhost`-only socket cannot accept remote connections.
3. Is the host's firewall (ufw/iptables/firewalld) blocking? See [14 — Security](../14-security/).
4. Is the cloud's network security group / VPC firewall blocking?
5. Is your client even reaching the right IP? `dig`, `traceroute`.

```bash
$ ss -tulpn | grep :5432
LISTEN 127.0.0.1:5432 ...               # ← only local; remote clients can't connect
```

To bind to all interfaces, change the service config (e.g., postgres `listen_addresses = '*'`).

## Connection state diagram (TCP)

You'll see these in `ss` and `netstat`:

| State | Meaning |
|---|---|
| `LISTEN` | server is accepting |
| `SYN-SENT` | client just sent SYN |
| `SYN-RECV` | server received SYN, sent SYN-ACK |
| `ESTABLISHED` | connection up |
| `FIN-WAIT-1/2` | closing — sent FIN |
| `CLOSE-WAIT` | other side closed, we haven't |
| `TIME-WAIT` | recently closed, waiting before reuse |
| `CLOSED` | gone |

A pile-up of `TIME_WAIT` is normal under load and not usually a problem. Massive `CLOSE_WAIT` often means your app is leaking sockets (not calling `close()`).

## Throughput & latency tools (quick mention)

```bash
$ iperf3 -s              # one end runs server
$ iperf3 -c <server>     # other end runs client (measures bandwidth)

$ tcpdump -i any -nn port 80    # packet capture (needs root)
$ tcpdump -i any -nn -w cap.pcap port 80   # save to file → open in Wireshark
```

`tcpdump` is the production network microscope. Learn the basics; deep dive is its own skill.

## TL;DR

- Use `ss -tulpn` to see what's listening, with PIDs.
- `lsof -i :PORT` for "who has this port?"
- A service bound to `127.0.0.1` is local-only; bind to `0.0.0.0` to accept remote.
- Firewall and cloud security groups block connectivity even when the port is open.
- `tcpdump` is the ultimate "what's actually happening on the wire" tool.

---

## Practice tasks

1. Show every listening TCP/UDP port on your machine with the owning PID.
2. Find which process is holding port 22.
3. Start a `python3 -m http.server 8000` in one terminal; in another, confirm via `ss` and connect with `curl localhost:8000`.
4. Difference between bind on `0.0.0.0` vs `127.0.0.1` — explain.
5. Use `tcpdump` to capture a single HTTP request to localhost:8000.
6. Find any sockets in `CLOSE_WAIT` state on your system.

➡️ Next: [SSH](03-ssh.md)
