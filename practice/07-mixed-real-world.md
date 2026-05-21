# Practice — Mixed Real-World Scenarios

Multi-step problems. These mirror what an interviewer or a real on-call shift will throw at you.

## Scenario 1 — "The disk is full"

A junior comes to you saying "the server is throwing 'No space left on device'." Walk through:

1. Verify the issue: which filesystem is full?
2. Find the top 3 directories eating space on that filesystem.
3. Identify one specific file that's blowing up.
4. Bonus: there's a chance the file is "deleted but still open". How would you detect that, and how do you free the space?

## Scenario 2 — "The service won't start"

A unit named `myapp.service` was working yesterday. It now fails on boot.

1. How do you investigate? Walk through your `systemctl` / `journalctl` flow.
2. List 5 common causes for a service that "won't start."
3. After you find the bad config line, how do you reload the unit file?
4. Bonus: how do you keep the service in `complain` mode while testing?

## Scenario 3 — "Slow website"

Your web app is suddenly slow. Suspected layers: app, DB, OS, network. List the commands you'd run in order on the server, in 60 seconds, to localize the problem.

## Scenario 4 — "Brute force on SSH"

`/var/log/auth.log` is full of failed logins from various IPs.

1. Show: which IP has the most failed attempts in the last 24h?
2. Configure `ufw` + `fail2ban` to throw repeat offenders out.
3. Why is `fail2ban` better than just banning each IP manually?
4. What three changes to `sshd_config` make this attack pointless?

## Scenario 5 — "Deploy a new web app"

You have a fresh Ubuntu 22.04 VM. Walk through the **complete sequence**:

1. Lock down the box (firewall, ssh, fail2ban, auto-updates).
2. Install runtime (your choice).
3. Create a dedicated app user.
4. Write a systemd unit.
5. Set up nginx as a reverse proxy.
6. Get HTTPS via Let's Encrypt.
7. Verify everything is up and reachable.
8. Set up the simplest backup of the data.

Time yourself. First time should take ~30–45 min. By the third time, ~15.

## Scenario 6 — "What changed?"

A production server is now misbehaving. You suspect a recent change.

1. List the packages installed in the last 7 days.
2. Show the last 50 sudo commands run.
3. Show changes to `/etc` in the last 24 hours (hint: `find /etc -mtime -1`).
4. Show recent login activity (`last`, `lastb`).

## Scenario 7 — "Container debugging"

A Docker container keeps crashing.

1. Show the container's recent logs (last 200 lines).
2. Try to shell into it — but it's not running. Workaround?
3. Show what the container would do if you ran it interactively (its `CMD`, env, volumes).
4. Compare what's running inside the container vs the host (`docker exec` vs `ps`).
5. Free disk used by old Docker images and stopped containers.

## Scenario 8 — "Backup & restore"

1. Set up an rsync-based daily backup of `/var/www` to an external disk, with `--link-dest` for snapshots.
2. Add it as a systemd timer (NOT cron).
3. Write a tiny restore script that copies a specific date's snapshot back into `/var/www`.
4. Test the restore. Don't just trust it — actually break a file and restore it.

## Scenario 9 — "Read someone else's script"

Find a real shell script on your system (e.g., something in `/etc/cron.daily/`, `/usr/bin/`, or a popular OSS repo) and:

1. Read through it.
2. Identify three things that follow good practice.
3. Identify three things you'd improve.
4. Run `shellcheck` on it. Are your suggestions matched?

## Scenario 10 — "Audit your own knowledge"

1. Open `man bash`. Pick 5 builtin commands you haven't used. Try each.
2. Open `man systemd.exec`. Find 5 sandboxing directives. Apply one to a real unit.
3. Read `man tcpdump`. Capture a single HTTPS handshake.
4. Set yourself a real Linux side project — a bash script you'll actually use weekly. Build it. Run shellcheck on it. Iterate.
