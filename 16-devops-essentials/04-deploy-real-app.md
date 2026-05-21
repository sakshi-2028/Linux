# Deploying a Real App

Putting it all together — go from "Python Flask app on your laptop" to "live HTTPS site at https://example.com" on a fresh Ubuntu server.

We'll use:

- **gunicorn** as the WSGI app server (binds to localhost:8000)
- **nginx** as the reverse proxy (binds to 80/443, terminates TLS, serves static files)
- **systemd** to manage the gunicorn process
- **certbot** for free Let's Encrypt TLS

This pattern works for almost any web app stack — swap gunicorn for `node`, `uvicorn`, a Go binary, whatever.

## Step 1 — sample app

`/opt/myapp/app.py`:

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Linux!\n"
```

`/opt/myapp/requirements.txt`:

```
flask==3.0.0
gunicorn==21.2.0
```

## Step 2 — system user

```bash
$ sudo useradd -r -s /usr/sbin/nologin myapp
$ sudo mkdir -p /opt/myapp
$ sudo chown -R myapp:myapp /opt/myapp
```

A dedicated unprivileged user with no shell. If the app gets compromised, the attacker is sandboxed.

## Step 3 — clone code and install deps

```bash
# As your admin user:
$ sudo -u myapp -H bash <<'EOF'
cd /opt/myapp
python3 -m venv venv
. venv/bin/activate
pip install -r requirements.txt
EOF
```

Test the app manually:

```bash
$ sudo -u myapp /opt/myapp/venv/bin/gunicorn -b 127.0.0.1:8000 app:app &
$ curl http://127.0.0.1:8000
Hello from Linux!
$ sudo pkill gunicorn
```

## Step 4 — systemd unit

`/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My Flask app
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/venv/bin/gunicorn -b 127.0.0.1:8000 -w 3 app:app
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal

# Sandboxing
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/opt/myapp

[Install]
WantedBy=multi-user.target
```

Enable & start:

```bash
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now myapp.service
$ systemctl status myapp.service
$ journalctl -fu myapp
```

## Step 5 — nginx reverse proxy

`/etc/nginx/sites-available/myapp`:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    access_log /var/log/nginx/myapp.access.log;
    error_log  /var/log/nginx/myapp.error.log;
}
```

Enable:

```bash
$ sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
$ sudo rm /etc/nginx/sites-enabled/default      # optional
$ sudo nginx -t && sudo systemctl reload nginx

$ curl http://example.com
Hello from Linux!
```

(DNS must point to your server first.)

## Step 6 — TLS with Let's Encrypt

```bash
$ sudo apt install certbot python3-certbot-nginx
$ sudo certbot --nginx -d example.com -d www.example.com
```

certbot rewrites the nginx config for HTTPS and sets up a `certbot.timer` for renewal.

```bash
$ sudo systemctl list-timers | grep certbot
$ sudo certbot renew --dry-run
```

## Step 7 — deployment workflow

How do you ship a new version?

```bash
$ ssh deploy@server
$ cd /opt/myapp
$ sudo -u myapp git pull
$ sudo -u myapp /opt/myapp/venv/bin/pip install -r requirements.txt
$ sudo systemctl restart myapp.service
```

Wrap that in a script. Or use a CI/CD pipeline (GitHub Actions, GitLab CI) that SSHes in and runs it on every merge to main.

### Zero-downtime restarts

gunicorn handles SIGHUP to gracefully reload:

```bash
$ sudo systemctl reload myapp        # if your service supports it
# OR
$ sudo kill -HUP $(systemctl show -p MainPID --value myapp)
```

For nginx itself, `systemctl reload nginx` is already zero-downtime.

## Step 8 — observability

Logs:

```bash
$ sudo journalctl -fu myapp                 # app logs
$ sudo tail -f /var/log/nginx/myapp.access.log
$ sudo tail -f /var/log/nginx/myapp.error.log
```

Health endpoint: add `@app.route("/healthz")` returning 200 and have an external monitor hit it every minute.

## Step 9 — backup the app + data

If your app has data (DB), back THAT up. The code is in git; the data is the irreplaceable part.

```bash
# Daily Postgres dump example
0 3 * * * pg_dump -U app app | gzip > /backup/$(date +%F).sql.gz
```

Plus offsite copies (S3 / B2 / remote rsync).

## Common deployment problems

| Symptom | Likely cause |
|---|---|
| 502 Bad Gateway | gunicorn is down or bound to wrong port |
| Permission denied (write) | SELinux/AppArmor blocking; or `User=` lacks permission |
| `connect() failed (111: Connection refused)` in nginx error log | app not listening; check `ss -tulpn` |
| Site times out from outside but works on localhost | firewall blocking 80/443 |
| TLS cert "doesn't match" | wrong server_name; certbot fetched wrong domain |
| New code doesn't take effect | forgot to `systemctl restart myapp` |

## TL;DR

- Dedicated user → systemd unit → gunicorn on localhost → nginx proxy on 80/443 → certbot for TLS.
- Restart: `systemctl restart myapp; systemctl reload nginx`.
- Logs: `journalctl -fu myapp` + `/var/log/nginx/`.
- Always back up the data.

---

## Practice tasks

1. Deploy the example Flask app on a real server, end to end.
2. Push an update and verify it's live (touch a string in `app.py`, restart).
3. Break gunicorn intentionally (typo in requirements). Watch journalctl. Fix.
4. Set up a healthcheck via UptimeRobot / healthchecks.io.
5. Replace Flask with a tiny Express.js app and adapt the systemd unit.
6. Containerize the same app (Dockerfile + compose) and compare ops.

➡️ Section complete!  Final step: [cheatsheets](../cheatsheets/) and [practice](../practice/).
