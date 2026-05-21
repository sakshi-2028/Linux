# Cheatsheet — Networking

## Interfaces & routing

```bash
ip a                          # all IPs (short for `ip addr`)
ip -br a                       # brief
ip link                        # interfaces up/down + MAC
ip route                       # routing table
ip route get 8.8.8.8           # which route+source for this destination?
hostname -I                    # all my IPs
```

## Connectivity

```bash
ping -c 4 host
traceroute host
mtr host                       # combined ping + traceroute (interactive)
nc -zv host 443                # TCP port reachable?
nc -zvu host 53                # UDP
nc -l 9999                     # listen on 9999
```

## DNS

```bash
dig +short example.com
dig MX gmail.com
dig AAAA google.com
dig @8.8.8.8 example.com       # query specific server
dig -x 8.8.8.8                 # reverse lookup
host example.com               # simpler
getent hosts example.com       # uses /etc/nsswitch order
```

## Sockets / listening ports

```bash
ss -tulpn                     # listening TCP/UDP with PIDs
ss -tan state established     # established TCP only
ss -s                          # summary

sudo lsof -i :443             # who has port 443
sudo lsof -i TCP -sTCP:LISTEN # all TCP listeners

sudo fuser 80/tcp             # who's using port 80
```

## Public IP / external view

```bash
curl ifconfig.me
curl -4 ifconfig.co            # IPv4 only
```

## Firewall (ufw)

```bash
sudo ufw status verbose
sudo ufw default deny incoming
sudo ufw allow ssh
sudo ufw allow 80,443/tcp
sudo ufw allow from 10.0.0.0/24 to any port 22
sudo ufw limit ssh             # rate-limit (anti-brute force)
sudo ufw enable                # ALWAYS allow ssh first on remote box!
```

## SSH

```bash
ssh user@host
ssh -p 2222 user@host
ssh -i ~/.ssh/key user@host
ssh user@host "remote command"
ssh -A user@host                # agent forwarding (careful)
ssh -vvv user@host              # debug

# keys
ssh-keygen -t ed25519 -C "me@laptop"
ssh-copy-id user@host           # install your pubkey on remote

# port forwarding
ssh -L 5432:localhost:5432 user@db        # local → remote
ssh -R 8080:localhost:3000 user@server    # remote → local
ssh -D 1080 user@server                   # SOCKS proxy
ssh -J bastion private-host               # jump through bastion

# multiplexing in ~/.ssh/config
Host *
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 10m
```

## Copy files

```bash
scp file.txt user@host:/tmp/
scp -r dir/ user@host:/tmp/
scp -P 2222 file user@host:/path     # capital -P for port

rsync -av src/ user@host:/dest/
rsync -avz src/ user@host:/dest/      # compress
rsync -av --progress src/ dest/
rsync -av --delete src/ dest/          # mirror (delete extras in dest)
rsync -av --exclude='.git' src/ dest/
rsync -av -e "ssh -p 2222" src/ user@host:/dest/
# Trailing slash matters! src/ = contents of src
```

## HTTP / curl

```bash
curl url                     # body
curl -O url                  # save with original name
curl -L url                  # follow redirects
curl -I url                  # HEAD only
curl -i url                  # include response headers
curl -v url                  # verbose (debug)
curl -s url                  # silent (no progress)
curl -fsSL url               # the "install script" pattern
curl -X POST -H "Content-Type: application/json" -d '{"x":1}' url
curl -u user:pass url        # basic auth
curl -w '%{http_code}\n' -o /dev/null -s url    # just the status
```

## Packet capture

```bash
sudo tcpdump -i any -nn port 80
sudo tcpdump -i any -nn -w cap.pcap port 80   # save to open in Wireshark
sudo tcpdump -i any -nn host 1.2.3.4
```
