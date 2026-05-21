# Docker on Linux

Docker packages an app + its dependencies into a single **image** that runs identically anywhere Docker runs. Under the hood, it's namespaces + cgroups + overlay filesystem (covered in [15-advanced](../15-advanced/02-namespaces-cgroups.md)).

## Install Docker on Ubuntu

```bash
$ sudo install -m 0755 -d /etc/apt/keyrings
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
$ sudo chmod a+r /etc/apt/keyrings/docker.gpg

$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list

$ sudo apt update
$ sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Let your user use docker without sudo:
$ sudo usermod -aG docker $USER
# Log out + back in for group to take effect.

$ docker version
$ docker run hello-world
```

## Core commands

### Images

```bash
$ docker pull nginx:1.25                  # download an image
$ docker images                            # list local
$ docker rmi nginx:1.25                    # remove
$ docker image prune                        # delete dangling
$ docker image prune -a                     # delete unused
```

### Containers

```bash
$ docker run -d --name web -p 8080:80 nginx
                # -d = detached, --name = friendly name
                # -p host:container = publish ports

$ docker ps                                 # running containers
$ docker ps -a                              # all including stopped
$ docker logs web                            # logs
$ docker logs -f web                         # follow
$ docker exec -it web bash                   # shell into a container
$ docker stop web && docker rm web           # stop and remove
$ docker stats                                # live resource usage per container
```

### Volumes — persistent data

By default, container filesystems are ephemeral. Use **volumes** to persist:

```bash
$ docker run -d --name db \
    -v pgdata:/var/lib/postgresql/data \    # named volume
    -e POSTGRES_PASSWORD=secret \
    postgres:16

$ docker volume ls
$ docker volume inspect pgdata
$ docker volume rm pgdata                    # delete (when no container uses it)
```

Or bind-mount a host path (`-v /host/path:/container/path`).

### Networks

```bash
$ docker network ls
$ docker network create mynet
$ docker run -d --name app --network mynet myapp
$ docker run -d --name db --network mynet postgres
# app can reach db by name: hostname "db"
```

Containers on the same custom network can resolve each other by container name. Magic.

## Writing a Dockerfile

A Dockerfile is the recipe for an image:

```dockerfile
# Dockerfile
FROM python:3.12-slim

WORKDIR /app

# Layer caching: copy requirements first, install, THEN copy code
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]
```

Build & run:

```bash
$ docker build -t myapp:latest .
$ docker run -d --name myapp -p 8000:8000 myapp:latest
```

### Best-practice Dockerfile checklist

- Pin the base image version (`python:3.12-slim` not `python`).
- Use `-slim` or `-alpine` for smaller images.
- Put rarely-changing layers (deps) before frequently-changing layers (code) for cache efficiency.
- Use a non-root user (`USER appuser`).
- Use `.dockerignore` to exclude `.git`, `node_modules`, secrets.
- Use multi-stage builds for compiled languages:

```dockerfile
# Multi-stage: build stage + tiny runtime stage
FROM golang:1.22 AS builder
WORKDIR /src
COPY . .
RUN go build -o /app .

FROM gcr.io/distroless/static
COPY --from=builder /app /app
ENTRYPOINT ["/app"]
```

Final image is just the binary + a tiny runtime — sometimes ~10MB.

## docker compose — multiple containers

For dev environments / single-host deployments, **compose** orchestrates multiple containers in one config file.

`docker-compose.yml`:

```yaml
services:
  web:
    build: .
    ports: ["8000:8000"]
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
    depends_on: [db]
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  pgdata:
```

```bash
$ docker compose up -d
$ docker compose ps
$ docker compose logs -f web
$ docker compose exec web bash
$ docker compose down                  # stop + remove containers + network
$ docker compose down -v                # also delete named volumes
```

`compose` is fantastic for local dev. For production on multiple hosts, you graduate to Kubernetes (or Nomad, or a managed PaaS).

## Inspecting / debugging containers

```bash
$ docker inspect myapp                        # huge JSON: every detail
$ docker inspect myapp --format='{{.NetworkSettings.IPAddress}}'
$ docker top myapp                             # processes inside
$ docker diff myapp                            # what files changed since image
$ docker cp myapp:/etc/config /tmp/             # copy file out
$ docker cp /local/file myapp:/data            # copy file in
$ docker exec -it myapp sh                     # interactive shell
```

## Cleaning up

Docker can eat disk fast. Periodically:

```bash
$ docker system df                              # usage breakdown
$ docker system prune -a                        # remove all unused images, containers, networks
$ docker system prune -a --volumes              # also unused volumes (CAREFUL)
```

## Security tips

- Never expose the docker socket to a container (`-v /var/run/docker.sock:/...`) unless absolutely required — it's root-equivalent.
- Run containers as non-root (`USER` in Dockerfile, `--user`).
- Use read-only filesystems (`--read-only`) where possible.
- Don't bake secrets into images. Use env vars, mounted files, or secret managers.
- Scan images with `trivy` or `grype`.

## TL;DR

- Install Docker → add yourself to `docker` group.
- `docker run`, `docker ps`, `docker logs`, `docker exec` are 80% of usage.
- Use volumes for state, custom networks for multi-container apps.
- Pin base images, multi-stage builds, non-root user, `.dockerignore`.
- `docker compose` for local dev with multiple services.

---

## Practice tasks

1. Install Docker, add your user to the docker group, run `hello-world`.
2. Run nginx exposing port 8080. Curl `localhost:8080`.
3. Write a Dockerfile for a tiny Python "Hello, World" Flask app.
4. Build the image; run two containers from it on different ports.
5. Write a `docker-compose.yml` with web + Postgres. Bring it up; connect web to DB.
6. Run `docker stats` and observe per-container resource usage.

➡️ Next: [Nginx](02-nginx.md)
