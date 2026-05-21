# Monitoring Basics

Two levels here:

1. **Live shell tools** — what's going on right now, ad hoc.
2. **Monitoring stacks** — collect metrics over time, alert on anomalies.

## Live shell tools

### `uptime` and `load average`

```bash
$ uptime
 14:00:00 up 5 days,  6:12,  3 users,  load average: 0.42, 0.31, 0.28
```

- "up 5 days" — uptime since boot
- "3 users" — logged-in users
- "load average" — runnable + uninterruptible processes averaged over 1, 5, 15 minutes.

On an N-core machine, sustained load > N means CPU is saturated. A load of 4 on a 4-core box is "100%."

### `free -h` — memory

Already covered in [06 — Processes](../06-processes/02-ps-top-htop.md). The `available` column is what matters.

### `df -h` — disk

### `vmstat` — system-wide virtual memory and CPU

```bash
$ vmstat 1                       # refresh every 1 second
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 412580  53224 4307040    0    0     7    13   28    8  3  1 96  0  0
```

Key columns:

- `r` — processes waiting to run (CPU pressure if always > #cores)
- `b` — processes in uninterruptible sleep (IO pressure)
- `si`/`so` — swap in/out (any sustained value = bad)
- `bi`/`bo` — block in/out (disk reads/writes per sec)
- `us`/`sy` — % user / kernel CPU
- `id` — idle (low = busy)
- `wa` — % waiting on IO (high = disk bottleneck)
- `st` — % stolen by hypervisor (cloud / VM noisy neighbor)

### `iostat` — per-disk IO

```bash
$ sudo apt install sysstat        # provides iostat, mpstat, sar

$ iostat -xz 1                    # extended, skip-idle, every 1s
```

Look at `%util` (close to 100 = saturated disk), `await` (per-IO latency, high = slow disk), `r/s w/s` (IOPS).

### `mpstat` — per-CPU stats

```bash
$ mpstat -P ALL 1
```

Shows each core's % busy / wait. Useful to identify "one core pegged at 100%" patterns (single-threaded bottleneck).

### `pidstat` — per-process stats over time

```bash
$ pidstat -u 1                    # CPU per process, every second
$ pidstat -d 1                    # IO per process
$ pidstat -r 1                    # memory per process
$ pidstat -p <PID> 1              # focus on one PID
```

Like `top` but in a streaming, scriptable form.

### `sar` — historical metrics

The killer feature: `sysstat` runs a cron job to log system metrics, so `sar` lets you query the past.

```bash
$ sar                             # CPU stats today (10-min buckets)
$ sar -r                          # memory
$ sar -d                          # disk
$ sar -n DEV                      # network interface stats
$ sar -q                          # load average
$ sar -f /var/log/sysstat/sa20    # from a specific day
```

If your server was acting weird at 3am, `sar` is how you reconstruct what happened.

## Network monitoring

```bash
$ iftop                           # interactive per-flow bandwidth (need to install)
$ nethogs                         # per-process bandwidth
$ ss -s                           # socket summary
$ ip -s link                      # per-interface RX/TX bytes & packets
```

## Putting it together — "is the server unhealthy?"

A quick on-server triage:

```bash
$ uptime                          # load
$ free -h                         # memory
$ df -h                            # disk space
$ vmstat 1 5                       # CPU/IO/swap, 5 samples
$ iostat -xz 1 3                  # disk utilization, 3 samples
$ top -bn1 | head -20             # current top consumers
$ ss -s                            # connection counts
$ systemctl --failed              # broken services
$ sudo journalctl -p err --since "1 hour ago" | tail
```

In under a minute you have a clear picture.

## Going beyond shell — proper monitoring stacks

For anything more than a single server, set up a monitoring stack:

### Prometheus + Grafana + Alertmanager

Most popular OSS combo:

- **node_exporter** — agent that exposes metrics on each host.
- **Prometheus** — pulls those metrics, stores time-series, lets you query with PromQL.
- **Grafana** — beautiful dashboards.
- **Alertmanager** — sends alerts to Slack, PagerDuty, email.

### Other popular tools

- **Netdata** — single-binary, instant beautiful dashboards. Great for getting started.
- **Zabbix** — old but very capable.
- **Datadog / New Relic / Dynatrace** — commercial SaaS.

### Logs vs metrics

- **Metrics** = numeric time series (CPU%, RAM, request count). Use Prometheus.
- **Logs** = text events. Use Loki, ELK (Elasticsearch + Logstash + Kibana), or hosted equivalents.
- **Traces** = per-request paths through distributed services. Use Jaeger, Tempo, OpenTelemetry.

A modern observability stack covers all three.

## Alerting basics

Three rules of useful alerts:

1. **Symptom-based** — alert on "the API is slow" not "this CPU is 80%". 80% CPU isn't a problem; 5-second response times are.
2. **Actionable** — every alert should have a runbook ("do X"). Otherwise it's noise.
3. **Sleep-disturbing alerts must be RARE** — pages should never fire for things humans don't need to handle.

## TL;DR

- For on-the-box live triage: `uptime`, `free -h`, `df -h`, `vmstat 1`, `iostat -xz 1`, `top`, `ss -s`.
- For historical (today/yesterday): `sar`.
- For real fleet: Prometheus + Grafana + Alertmanager, plus a log pipeline.
- Alert on user-visible symptoms, not infrastructure noise.

---

## Practice tasks

1. Run `uptime`, `free -h`, `df -h`, `vmstat 1 5` in sequence on your machine. Build a mental health snapshot.
2. Install `sysstat` and look at `sar` output for today.
3. Identify any disks with high `%util` using `iostat -xz 1`.
4. Use `pidstat -u 1` to find which process is using the most CPU right now.
5. Set up `node_exporter` on a test machine and scrape it with a local Prometheus (or skip prometheus and use Netdata for a 5-minute monitor).
6. List three good metrics to alert on for a typical web service.

➡️ Section complete! Next: [14 — Security](../14-security/)
