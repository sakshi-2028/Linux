# 12 — Cron & Scheduling

Two ways to run things on a schedule:

1. **cron** — the old, simple, universal scheduler.
2. **systemd timers** — modern, more powerful, integrated with journald.

Both are widely used. cron's syntax is ubiquitous and worth memorizing; timers are better for new infrastructure.

## Lessons

1. [cron & crontab](01-cron.md)
2. [systemd timers](02-systemd-timers.md)
3. [`at` — one-shot scheduling](03-at.md)
