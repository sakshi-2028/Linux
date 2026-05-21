# Nginx — Web Server & Reverse Proxy

Nginx is the most popular web server on Linux. You'll use it for two things:

1. Serving static files (HTML, CSS, JS, images).
2. Reverse-proxying to a backend (Node, Python, Go) and adding TLS, caching, gzip.

## Install

```bash
$ sudo apt install nginx       # Debian/Ubuntu
$ sudo dnf install nginx       # RHEL/Fedora
$ sudo systemctl enable --now nginx
$ curl http://localhost
# "Welcome to nginx!"
```

## Files & directories you should know

| Path | What |
|---|---|
| `/etc/nginx/nginx.conf` | main config (loads everything else) |
| `/etc/nginx/sites-available/` | per-site config templates (Debian convention) |
| `/etc/nginx/sites-enabled/` | symlinks to active configs (Debian convention) |
| `/etc/nginx/conf.d/*.conf` | per-site configs (RHEL / default convention) |
| `/var/log/nginx/access.log` | request log |
| `/var/log/nginx/error.log` | error log (first place to look on issues) |
| `/var/www/html/` | default static site root |

## Basic static site

`/etc/nginx/sites-available/example.com`:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    root /var/www/example.com;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/example.com.access.log;
    error_log  /var/log/nginx/example.com.error.log;
}
```

Enable & reload:

```bash
$ sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
$ sudo nginx -t                # ALWAYS test config before reload
$ sudo systemctl reload nginx
```

> **Rule:** `nginx -t` before every reload. Bad syntax → reload fails → reverts to old config, but if you skip the test you might not notice for hours.

## Reverse proxy to a backend

`/etc/nginx/sites-available/api.example.com`:

```nginx
upstream backend {
    server 127.0.0.1:8000;
    # add more servers for load balancing:
    # server 127.0.0.1:8001;
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
```

This pattern is how virtually every modern production app gets exposed: app on `localhost:8000`, nginx fronting it on port 80/443.

## TLS / HTTPS with Let's Encrypt

The free, automatic way:

```bash
$ sudo apt install certbot python3-certbot-nginx
$ sudo certbot --nginx -d example.com -d www.example.com
```

certbot edits your nginx config, fetches a cert, sets up auto-renewal (a systemd timer). After:

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    # ...
}

server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;       # redirect HTTP → HTTPS
}
```

Test renewal:

```bash
$ sudo certbot renew --dry-run
```

## Useful pieces

### Gzip / compression

```nginx
gzip on;
gzip_vary on;
gzip_comp_level 6;
gzip_min_length 1024;
gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
```

### Static caching headers

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff2?)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

### Rate limit

```nginx
limit_req_zone $binary_remote_addr zone=api_zone:10m rate=10r/s;

server {
    location /api/ {
        limit_req zone=api_zone burst=20 nodelay;
        proxy_pass http://backend;
    }
}
```

### WebSockets

```nginx
location /ws/ {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 1d;
}
```

### Basic auth

```bash
$ sudo apt install apache2-utils
$ sudo htpasswd -c /etc/nginx/.htpasswd admin
```

```nginx
location /admin/ {
    auth_basic           "Restricted";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

## Reloads vs restarts

```bash
$ sudo nginx -t              # syntax test
$ sudo systemctl reload nginx       # graceful reload (no dropped connections)
$ sudo systemctl restart nginx       # full restart (drops connections briefly)
```

Always prefer `reload`.

## Troubleshooting

```bash
$ sudo nginx -t                                # config syntax check
$ sudo systemctl status nginx
$ sudo journalctl -u nginx -n 100
$ sudo tail -f /var/log/nginx/error.log
$ sudo tail -f /var/log/nginx/access.log
$ sudo ss -tulpn | grep nginx                   # is it listening?
```

If nginx won't start:
- 9 out of 10 times it's a syntax error or "port already in use." `nginx -t` and `ss -tulpn | grep :80` will tell you.

## TL;DR

- Configs in `/etc/nginx/sites-available/` (or `/conf.d/`), enabled via symlinks (Debian).
- `nginx -t` + `systemctl reload nginx` after every change.
- Reverse proxy with `proxy_pass http://backend;` and forwarded headers.
- TLS with `certbot --nginx`. Renewal is automatic.
- Logs in `/var/log/nginx/{access,error}.log`.

---

## Practice tasks

1. Install nginx and serve a simple HTML file from `/var/www/test`.
2. Add a server block that responds on a custom domain (use `/etc/hosts` for testing locally).
3. Set up a reverse proxy from nginx to `python3 -m http.server 8000`.
4. Add gzip and a 1-year cache header for static assets.
5. Get an HTTPS cert via certbot on a real domain (or learn the `--standalone` flow if you don't have a domain).
6. Rate-limit `/api/` to 10 req/s.

➡️ Next: [Production Server Setup Checklist](03-server-setup.md)
