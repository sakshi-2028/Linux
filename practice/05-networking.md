# Practice — Networking

## Inspect

1. List every IPv4 address on your machine in one line.
2. What's your default gateway, and which interface does it go through?
3. Add `myapp.local` as an alias for `127.0.0.1` in `/etc/hosts`. Verify with `ping`.
4. Use `dig` to find the MX records of `gmail.com`.
5. Find your public IP from the command line.
6. Use `nc -zv` to test if `google.com:443` is reachable.

## Listening / connections

7. Show every listening TCP/UDP port on your machine along with the PID and process.
8. Start `python3 -m http.server 8000` and confirm it's listening on `0.0.0.0:8000` from another shell.
9. Find any sockets in `CLOSE_WAIT` state. What does that state usually indicate?
10. Use `tcpdump` to capture a single HTTP request to your `python3 -m http.server`.

## SSH

11. Generate an Ed25519 key and copy your public key to a remote server.
12. Add a `Host` block to `~/.ssh/config` to alias a frequently-used server.
13. Forward your local port `8080` to port `80` on the remote server.
14. Set up a SOCKS proxy through a remote server (`ssh -D 1080`). Verify by routing curl through it: `curl --socks5 localhost:1080 https://ifconfig.me`.
15. Mount a remote `/var/www` locally using `sshfs`.

## Transferring files

16. Copy `~/file.txt` to a server using `scp`.
17. Sync a local directory to a remote one with `rsync`, showing progress, compressing on the wire, but excluding `.git` and `node_modules`.
18. Use `rsync --dry-run` to see what would change before actually syncing.
19. Set up an incremental backup pattern using `rsync --link-dest`.

## curl / wget

20. Get the HTTP status code of `https://example.com` without printing the body.
21. POST a JSON body to `https://httpbin.org/post` and pretty-print the response with `jq`.
22. Download a file with `wget`, resume after interruption.
23. Use `curl -fsSL ... | sudo bash` carefully — but first inspect the script you'd be piping into bash. Discuss why this is risky.

## Firewall

24. Configure `ufw` to allow SSH, HTTP, HTTPS, deny everything else. Make sure SSH is allowed BEFORE enabling.
25. Add a rule that allows SSH only from `203.0.113.0/24`.
26. Show all current ufw rules numbered, and delete a specific one.

➡️ Next: [06-shell-scripting.md](06-shell-scripting.md)
