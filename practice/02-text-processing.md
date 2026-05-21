# Practice — Text Processing

## Pipes & redirection

1. Save the output of `ls -la /etc` to `/tmp/etc-listing.txt`. Then count its lines.
2. Run `ls /nope` and capture **only the error** (not the empty stdout) into `err.log`.
3. Why does `sudo echo "127.0.0.1 my.host" >> /etc/hosts` fail? Fix it with `tee`.
4. From `/etc/passwd`, print just usernames whose shell is `/bin/bash`. Use 2+ different pipelines.

## Viewing & extracting

5. Show the first 5 and last 5 lines of `/etc/services` in one pipeline.
6. Tail `/var/log/syslog` for new lines as they appear, but only show lines containing "error" (any case).
7. Print the 3rd column of `/etc/passwd` (UID). Sort it numerically descending.
8. Find the top 5 most-common shells used by users in `/etc/passwd`.

## grep

9. Find every `.conf` file under `/etc` containing the literal IP `192.168.1.1`. Make sure the dots are treated literally.
10. From `/var/log/syslog`, show lines containing "Failed" along with **2 lines of context** before each match.
11. In a directory of source code, count lines containing `TODO` — but exclude `node_modules`, `.git`, and `dist`.
12. From `journalctl -u ssh -p info`, count how many failed login attempts happened today.

## sed

13. Without editing the actual file, show what `/etc/hosts` would look like if every `localhost` were replaced with `LOCAL`.
14. Delete every comment line (starting with `#`) and every blank line from a file — output to stdout.
15. Replace `Port 22` with `Port 2222` in a copy of `/etc/ssh/sshd_config`. Use a different sed delimiter.
16. Print only lines 50 to 60 of `/etc/services` using `sed`.

## awk

17. From `ls -l`, print only the file name and its size in bytes for regular files.
18. From `/etc/passwd`, find users with UID below 1000 (system users). Print username:UID.
19. Sum up the sizes of all files in `/var/log` (use `find` + `du` or `awk`).
20. From `df -h`, print only mount points where `Use%` is above 70%.

## Mixed power one-liners

21. **Top 10 IPs in an nginx access log:**
    ```
    awk '{print $1}' access.log | sort | uniq -c | sort -rn | head
    ```
    Recreate this from memory without looking.

22. From `ps aux`, list the top 5 processes by memory, but only show their PID, user, and command.

23. From `last`, count how many times each user has logged in. Sort by count.

24. Replace every occurrence of `secret` with `***REDACTED***` in all `.log` files under the current directory tree — but ONLY show what would change (dry run).

➡️ Next: [03-users-permissions.md](03-users-permissions.md)
