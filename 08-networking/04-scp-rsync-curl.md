# Transferring Files — scp, rsync, curl, wget

## `scp` — secure copy

Built on SSH. Quick for one-shot transfers.

```bash
$ scp file.txt user@host:/tmp/                       # local → remote
$ scp user@host:/var/log/syslog ./                   # remote → local
$ scp -r dir/ user@host:/tmp/                        # recursive (for directories)
$ scp -P 2222 file.txt user@host:/tmp/               # custom port (capital -P!)
$ scp user1@h1:/path/file user2@h2:/dest/            # remote → remote (transits via you)
```

> **Modern note:** `scp` is being deprecated in favor of `sftp`. For new scripts, prefer `rsync` (better in every way for repeated transfers) or `sftp` (interactive).

## `rsync` — the king of file sync

Smarter than scp: only transfers **deltas**, can resume, preserves metadata, can delete to mirror.

### Basic syntax

```bash
$ rsync -av source/ destination/
```

- `-a` archive = `-rlptgoD` (recursive, links, perms, times, group, owner, devices)
- `-v` verbose

### Common variants

```bash
$ rsync -av src/ user@host:/dest/                # local → remote
$ rsync -av user@host:/src/ /dest/                # remote → local
$ rsync -avz src/ user@host:/dest/                # -z = compress on the wire
$ rsync -avh src/ dest/                           # human-readable sizes
$ rsync -av --progress src/ dest/                 # show progress
$ rsync -av --delete src/ dest/                   # mirror — delete things in dest not in src
$ rsync -av --exclude='.git' --exclude='node_modules' src/ dest/
$ rsync -av --dry-run src/ dest/                  # SHOW what would happen, don't do it
```

### The trailing slash matters!

```bash
$ rsync -av src/ dest/         # copy contents OF src INTO dest
$ rsync -av src dest/          # copy the src directory itself into dest (creates dest/src/)
```

This trips up everyone the first time. **Memorize:** trailing slash on source = "contents of".

### Over SSH with non-default port

```bash
$ rsync -av -e "ssh -p 2222" src/ user@host:/dest/
```

### Resume an interrupted transfer

`rsync` does this automatically with `-a`. Just re-run.

### Useful exclude file

```bash
$ cat > .rsyncignore <<EOF
.git
node_modules
*.log
.DS_Store
EOF

$ rsync -av --exclude-from=.rsyncignore src/ user@host:/dest/
```

### Backup pattern (with hardlinks)

```bash
$ rsync -av --link-dest=/backup/yesterday/ /data/ /backup/today/
```

Files unchanged from yesterday are hardlinked (no extra disk). Changed files are stored fresh. Cheap incremental backups.

## `curl` — fetch (almost) anything

`curl` ships almost everywhere. Speaks HTTP, FTP, SMTP, MQTT, more.

### Basic GET

```bash
$ curl https://example.com                       # print body to stdout
$ curl -o file.html https://example.com          # save with given name
$ curl -O https://example.com/file.zip           # save with original name
$ curl -L https://example.com                    # follow redirects
$ curl -I https://example.com                    # HEAD only (just headers)
$ curl -i https://example.com                    # include response headers in output
$ curl -v https://example.com                    # verbose (see request and response)
```

### Sending POST / JSON

```bash
$ curl -X POST https://api.example.com/login \
       -H "Content-Type: application/json" \
       -d '{"user":"sakshi","pass":"x"}'

$ curl -X POST https://api.example.com/upload \
       -F "file=@./photo.jpg"                    # multipart upload

$ curl -X PUT -H "Authorization: Bearer $TOKEN" \
       -d "@payload.json" https://api/example.com/resource
```

### Useful flags

| Flag | Effect |
|---|---|
| `-s` | silent (no progress bar) |
| `-S` | show errors even with `-s` |
| `-f` | fail on HTTP error codes (returns non-zero) |
| `-L` | follow redirects |
| `-k` | accept self-signed/invalid TLS (be cautious) |
| `--max-time N` | abort after N seconds |
| `-u user:pass` | basic auth |
| `-A "agent"` | custom User-Agent |
| `-b cookies.txt -c cookies.txt` | use/save cookies |
| `--resolve host:port:ip` | override DNS for this request |
| `-w '%{http_code}'` | format output (custom write-out) |

### Scripting with curl

```bash
$ curl -fsSL https://get.docker.com | sudo bash    # the classic "install script" pattern
$ HTTP=$(curl -s -o /dev/null -w '%{http_code}' https://example.com)
$ echo "HTTP code: $HTTP"
```

## `wget` — download mirror tool

```bash
$ wget https://example.com/file.zip
$ wget -O myname.zip https://example.com/file.zip   # rename
$ wget -c https://example.com/big.iso                # continue interrupted
$ wget -q https://example.com/file                   # quiet
$ wget --tries=10 --retry-connrefused https://...    # robust retries
$ wget -r -l 3 https://example.com                   # mirror, depth 3
$ wget -m -k -p https://example.com                  # full offline mirror
```

`wget` is to "download a file/site" what `curl` is to "send an HTTP request." Both work; pick what fits.

## Quick guide: which tool when?

| Task | Tool |
|---|---|
| One-shot copy of one file | `scp` |
| Sync a folder over and over | `rsync` |
| Mirror a folder (with deletes) | `rsync --delete` |
| Backup with snapshots | `rsync --link-dest` |
| Download a file from URL | `wget` (or `curl -O`) |
| Hit an HTTP API | `curl` |
| Resume / mirror a website | `wget -m` |
| Anything you'll automate | `rsync` and `curl` |

## TL;DR

- `scp` for casual copies; consider `rsync` for everything else.
- `rsync -avz --progress` is your go-to incantation. Watch the trailing slash.
- `curl` for HTTP/APIs; `wget` for downloads.
- Pipe `curl ... | bash` is convenient but a security trade-off. Inspect the script first when in doubt.

---

## Practice tasks

1. `scp` a local file to a server.
2. `rsync -av --delete` a local folder to a server, dry-run first.
3. Download a file with `wget`, then a different file with `curl -O`.
4. POST a JSON body to `https://httpbin.org/post` with `curl` and inspect the echo.
5. Set up an rsync with `--link-dest` to do an incremental backup pattern.
6. Use `curl` to check just the HTTP status of a URL without downloading the body.

➡️ Section complete! Next: [09 — Shell Scripting](../09-shell-scripting/)
