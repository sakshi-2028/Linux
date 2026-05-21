# Cheatsheet — Docker & Nginx

## Docker — daily commands

```bash
docker pull nginx:1.25
docker images
docker rmi nginx:1.25
docker image prune -a

docker run -d --name web -p 8080:80 nginx
docker ps
docker ps -a
docker logs -f web
docker exec -it web bash
docker stop web && docker rm web
docker stats
docker inspect web
```

## Build

```bash
docker build -t myapp:latest .
docker build -t myapp:v1 -f Dockerfile.prod .
```

## Volumes & networks

```bash
docker volume ls
docker volume create pgdata
docker run -v pgdata:/var/lib/postgresql/data postgres:16
docker run -v /host/path:/container/path image
docker volume prune

docker network ls
docker network create mynet
docker run --network mynet --name app image
```

## Compose

```bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose exec web bash
docker compose restart web
docker compose down
docker compose down -v        # also remove volumes
```

## Cleanup

```bash
docker system df
docker system prune -a              # all unused
docker system prune -a --volumes    # also unused volumes (CAREFUL)
```

## Dockerfile best practices

```dockerfile
FROM python:3.12-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
USER nobody
EXPOSE 8000
CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]
```

- Pin base image versions.
- COPY deps before code (layer caching).
- Use a non-root USER.
- `.dockerignore` for `.git`, `node_modules`, secrets.
- Multi-stage builds for compiled languages.

## Nginx

```bash
sudo systemctl reload nginx        # AFTER `nginx -t`
sudo nginx -t                       # always test first
sudo systemctl status nginx
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
```

## Sample static site

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/example.com;
    index index.html;
    location / { try_files $uri $uri/ =404; }
}
```

## Reverse proxy template

```nginx
upstream backend {
    server 127.0.0.1:8000;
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
    }
}
```

## Useful

```nginx
# Redirect HTTP → HTTPS
server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}

# Static cache headers
location ~* \.(jpg|css|js|woff2?)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

# Rate-limit
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
location /api/ {
    limit_req zone=api burst=20 nodelay;
    proxy_pass http://backend;
}

# WebSockets
location /ws/ {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

## Enable + certbot

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx

sudo certbot --nginx -d example.com -d www.example.com
sudo certbot renew --dry-run
```
