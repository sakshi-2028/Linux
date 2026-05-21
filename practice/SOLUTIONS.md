# Solutions

These are **one** working answer per problem. There are usually many. The goal isn't memorizing one syntax; it's understanding the tool well enough to construct an answer.

---

## 01 — Basics & Files

1. `echo "user=$USER host=$HOSTNAME pwd=$PWD kernel=$(uname -r)"`
2. `echo $SHELL; ls -lh $(which $SHELL | head -1)`
3. `env | grep -i path` or `compgen -v | grep -i PATH`
4. `dpkg -S /usr/bin/ssh` (Debian/Ubuntu) or `rpm -qf /usr/bin/ssh` (RHEL/Fedora)
5. `cd /var/log` (from anywhere) is shortest; from home: `cd ../../var/log`. The trick is `~` and `-` work from anywhere too. Most often: `cd /var/log` is just the shortest.
6. `ls /etc/nginx`
7. `ls -d ~/.[!.]*` (or `ls -A ~`)
8. `ls -lhS /usr/bin | head -6`
9. `find /etc -type f -mtime -1`
10. The first character is the file TYPE: `-` regular, `d` directory, `l` symlink, etc.
11. `mkdir -p lab/{2024,2025,2026}/{q1,q2,q3,q4}/notes`
12. `touch {a,b,c,d,e}.txt`
13. `cp ~/.bashrc ~/.bashrc.$(date +%Y-%m-%d-%H-%M)`
14. ``mkdir -p ~/trash && find ~ -name '*.tmp' -type f -print && find ~ -name '*.tmp' -type f -exec mv {} ~/trash/ \;``
15. `sudo find /etc -name "*.conf" -type f -size +10k`
16. `sudo find /var -type d -empty 2>/dev/null`
17. List: `find /tmp -name "*.log.gz" -mtime +7 -type f -print` → delete: same but with `-delete`
18. `ln a b; ls -li a b` — same inode number.
19. Modify via one name: `echo X >> a`; read via `cat b`. Same content because same inode.
20. Yes. Removing one name decrements link count. While count > 0, data lives. `rm a` then `cat b` still works.

---

## 02 — Text Processing

1. `ls -la /etc > /tmp/etc-listing.txt && wc -l /tmp/etc-listing.txt`
2. `ls /nope 2> err.log`
3. The `>>` runs in your shell, which doesn't have root. Fix: `echo "127.0.0.1 my.host" | sudo tee -a /etc/hosts`
4. Pipeline A: `awk -F: '$7 == "/bin/bash" {print $1}' /etc/passwd`
   Pipeline B: `grep '/bin/bash' /etc/passwd | cut -d: -f1`
5. `(head -5 /etc/services && tail -5 /etc/services)` or `sed -n '1,5p;$-5,$p' /etc/services`
6. `tail -F /var/log/syslog | grep -i error`
7. `cut -d: -f3 /etc/passwd | sort -rn | head`
8. `awk -F: '{print $7}' /etc/passwd | sort | uniq -c | sort -rn | head -5`
9. `grep -rF "192.168.1.1" /etc/`
10. `grep -B2 "Failed" /var/log/syslog`
11. `grep -rc --include='*.py' --exclude-dir={node_modules,.git,dist} TODO . | awk -F: '{sum+=$2} END {print sum}'` (or use `rg "TODO"`)
12. `journalctl -u ssh -p info --since today | grep -c "Failed password"`
13. `sed 's/localhost/LOCAL/g' /etc/hosts`
14. `grep -vE "^\s*(#|$)" file`
15. `cp /etc/ssh/sshd_config /tmp/x && sed -i 's|^Port 22|Port 2222|' /tmp/x`
16. `sed -n '50,60p' /etc/services`
17. `ls -l | awk '/^-/ {print $9, $5}'`
18. `awk -F: '$3 < 1000 {print $1":"$3}' /etc/passwd`
19. `find /var/log -type f -printf '%s\n' 2>/dev/null | awk '{s+=$1} END {print s}'`
20. `df -h | awk 'NR>1 && $5+0 > 70 {print $6, $5}'`
21. Already shown; type it manually as a memorization exercise.
22. `ps aux --sort=-%mem | head -6 | awk '{print $2, $1, $11}'`
23. `last | awk '{print $1}' | sort | uniq -c | sort -rn | head`
24. `grep -rl "secret" *.log; sed -i.bak 's/secret/***REDACTED***/g' *.log` — for dry-run: `grep -rn "secret" *.log` first.

---

## 03 — Users & Permissions

1. `sudo useradd -m -s /bin/bash -G sudo tester && sudo passwd tester`
2. `id tester`
3. `sudo passwd tester; sudo passwd -e tester`
4. `sudo passwd -l tester; sudo passwd -u tester`
5. `sudo groupadd devs; sudo usermod -aG devs tester`
6. `awk -F: '$6 ~ "^/home" {print $1}' /etc/passwd`
7. `sudo userdel -r tester`
8. `750` and `644`.
9. `mkdir -p ~/playground; touch ~/playground/secret.txt; chmod 600 ~/playground/secret.txt`
10. `chmod 750 ~/playground/share.sh`
11. `chmod -R 750 dir/`
12. `umask 027` (666 & ~027 = 640).
13. `sudo chown tester:devs file`
14. `sudo chown -R www-data:www-data /srv/web`
15. `sudo mkdir /srv/team; sudo chgrp devs /srv/team; sudo chmod 2775 /srv/team`
16. `sudo mkdir /srv/scratch; sudo chmod 1777 /srv/scratch`
17. `sudo find / -perm -4000 -type f 2>/dev/null`
18. `sudo find /etc -type f -perm -o+w 2>/dev/null`
19. `sudo -l`
20. The `>>` runs as your user. `echo "x" | sudo tee -a /etc/foo`.
21. In `/etc/sudoers.d/devs-nginx`:
   ```
   %devs ALL=(ALL) NOPASSWD: /bin/systemctl restart nginx
   ```
22. `sudo -i` simulates a full login as root (clean env, root's HOME). `sudo su` reuses your env. `sudo -i` is more predictable and recommended.
23. `ssh-keygen -t ed25519; ls -la ~/.ssh/`
24. ssh refuses with "Permissions XYZ for 'id_ed25519' are too open." Fix: `chmod 600 ~/.ssh/id_ed25519`.

---

## 04 — Processes & Services

1. `ps -eo pid,user,%cpu,comm --sort=-%cpu | head -6`
2. `ps -eo pid,user,%mem,rss,comm --sort=-%mem | head -6`
3. `pstree -p -u $USER`
4. `pgrep -lf bash`; then `cat /proc/<PID>/cmdline | tr '\0' ' '; readlink /proc/<PID>/cwd`
5. `sudo lsof /var/log/syslog`
6. `sudo ss -tulpn | grep ':22 '`
7. Start: `sleep 600 &`. Ctrl+Z to suspend. `ps T -p PID` shows `T`. `bg %1` resumes.
8. `sleep 1000 & sleep 1000 &; pkill -u "$USER" -f "^sleep "`
9. `sudo systemctl reload nginx` (or `kill -HUP $(pidof nginx | tr ' ' '\n' | head -1)`)
10. Because the program can't clean up. Demo:
    ```bash
    #!/usr/bin/env bash
    TMP=$(mktemp)
    trap "rm -f $TMP; echo cleaned" EXIT TERM
    sleep 1000
    ```
11. Start: `sleep 1000`. Ctrl+Z → `bg` → `fg`.
12. `nohup sleep 3000 &`. Log out. Log back. `pgrep sleep` confirms.
13. `tmux` → run `htop` → Ctrl+B D → `tmux attach`.
14. Self-guided; observe `Active:` line at each step.
15. `disable` un-symlinks from `multi-user.target.wants`. `mask` makes it impossible to start (symlinks to `/dev/null`).
16. `systemctl --failed`
17. Use two terminals: `journalctl -fu nginx` in one; trigger requests in another.
18. `systemctl cat cron`
19. See [16-devops-essentials/04](../16-devops-essentials/04-deploy-real-app.md) for full template.
20. Timer triggers `Type=oneshot` service via `OnCalendar=*/2 * * * *` style. Verify with `systemctl list-timers`.
21. `sudo journalctl -p err --since "24 hours ago" | grep -i "auth"`
22. `journalctl -b -1 -p err`
23. `journalctl -u nginx --since "1 hour ago" -o json --no-pager | jq -r 'select((.PRIORITY|tonumber) <= 3) | .MESSAGE'`

---

## 05 — Networking

1. `ip -o -4 a | awk '{print $4}'`
2. `ip route show default`
3. `echo '127.0.0.1 myapp.local' | sudo tee -a /etc/hosts; ping -c 1 myapp.local`
4. `dig +short MX gmail.com`
5. `curl ifconfig.me`
6. `nc -zv google.com 443`
7. `sudo ss -tulpn`
8. Terminal 1: `python3 -m http.server 8000`. Terminal 2: `ss -tulpn | grep :8000`
9. `ss -tn state close-wait`. Indicates the local side hasn't closed (often app bug).
10. `sudo tcpdump -i any -A -nn port 8000 -c 30`
11. `ssh-keygen -t ed25519; ssh-copy-id user@host`
12. In `~/.ssh/config`:
    ```
    Host myserver
        HostName 1.2.3.4
        User sakshi
    ```
13. `ssh -L 8080:localhost:80 user@host`
14. `ssh -fND 1080 user@host; curl --socks5 localhost:1080 https://ifconfig.me`
15. `sshfs user@host:/var/www ~/mnt/web`
16. `scp file.txt user@host:~/`
17. `rsync -avz --progress --exclude={.git,node_modules} src/ user@host:~/dest/`
18. Add `--dry-run` to the above.
19. `rsync -av --link-dest=/backup/yesterday/ /data/ /backup/today/`
20. `curl -s -o /dev/null -w '%{http_code}\n' https://example.com`
21. `curl -s -X POST -H "Content-Type: application/json" -d '{"x":1}' https://httpbin.org/post | jq`
22. `wget -c https://example.com/big.iso`
23. Always `curl -fsSL ... | tee /tmp/install.sh; less /tmp/install.sh` first, then `bash /tmp/install.sh`.
24. `sudo ufw allow ssh && sudo ufw allow 80,443/tcp && sudo ufw default deny incoming && sudo ufw enable`
25. `sudo ufw delete allow ssh; sudo ufw allow from 203.0.113.0/24 to any port 22`
26. `sudo ufw status numbered; sudo ufw delete 2`

---

## 06 — Shell Scripting

Sketches — full scripts are short, type them yourself.

1. ```bash
   #!/usr/bin/env bash
   echo "user: $USER"
   echo "host: $HOSTNAME"
   echo "pwd: $PWD"
   echo "uptime: $(uptime -p)"
   ```

3. ```bash
   [[ "$EUID" -eq 0 ]] && { echo "Don't run as root" >&2; exit 1; }
   ```

4. ```bash
   is_running() { pgrep -f "$1" >/dev/null; }
   ```

5. ```bash
   for f in /var/log/*.log; do
       [[ -e "$f" ]] || continue
       printf '%s %s\n' "$(wc -l <"$f")" "$f"
   done
   ```

11. ```bash
    while IFS= read -r url; do
        [[ -z "$url" || "$url" =~ ^# ]] && continue
        code=$(curl -s -o /dev/null -w '%{http_code}' "$url")
        printf '%s  %s\n' "$url" "$code"
    done < urls.txt
    ```

13. ```bash
    TMP=$(mktemp)
    trap 'rm -f "$TMP"' EXIT INT TERM
    ```

14. ```bash
    LOCK=/tmp/$(basename "$0").lock
    exec 200>"$LOCK"
    flock -n 200 || { echo "already running"; exit 1; }
    ```

16. See [16-devops-essentials/04](../16-devops-essentials/04-deploy-real-app.md) deployment script for a real template.

19. ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    printf 'uptime: %s\n' "$(uptime -p)"
    printf 'load:   %s\n' "$(cut -d' ' -f1-3 /proc/loadavg)"
    free -h | awk '/^Mem:/ {printf "mem:    %s used / %s total\n", $3, $2}'
    df -h / | awk 'NR==2 {printf "root:   %s used (%s)\n", $3, $5}'
    printf 'failed services: %s\n' "$(systemctl --failed --no-legend | wc -l)"
    ```

---

## 07 — Scenarios

Outlines.

### Scenario 1 — Disk full
```bash
df -h
sudo du -hx --max-depth=1 / 2>/dev/null | sort -h | tail
sudo ncdu /var
sudo lsof | grep deleted     # → if you find one, restart the holding process
```

### Scenario 2 — Service won't start
```bash
systemctl status myapp -l
journalctl -xeu myapp
sudo systemd-analyze verify /etc/systemd/system/myapp.service
sudo systemctl daemon-reload && sudo systemctl restart myapp
```
Common causes: port already in use, wrong path in `ExecStart`, file perm issue, missing env file, dependency not running.

### Scenario 3 — Slow website
```bash
uptime; free -h; df -h
vmstat 1 5
iostat -xz 1 3
top
ss -s
journalctl -p err --since "10 min ago"
```

### Scenario 4 — Brute force
```bash
sudo grep "Failed password" /var/log/auth.log | awk '{for(i=1;i<=NF;i++) if ($i=="from") print $(i+1)}' | sort | uniq -c | sort -rn | head
# fail2ban: /etc/fail2ban/jail.local enabling [sshd] + [recidive]
# /etc/ssh/sshd_config: PermitRootLogin no, PasswordAuthentication no, MaxAuthTries 3
```

### Scenarios 5–10 — see corresponding chapter sections; they are practical builds.
