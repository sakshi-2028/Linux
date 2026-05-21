# Practice — Shell Scripting

## Tiny scripts

1. Write a script that prints your username, hostname, current directory, and uptime — one per line.
2. Write a script that takes a name as `$1` and a number as `$2`, and prints "Hello $name, twice $2 is $((2 * $2))".
3. Write a script that errors out if it's run as root.

## Conditionals & loops

4. Write a function `is_running()` that takes a process name and returns 0 if running, 1 if not.
5. Loop over every `.log` file in `/var/log/`, print its line count and name. Use a safe loop (handle spaces).
6. Read `/etc/passwd` line by line. Print only users whose UID is below 1000.

## Arguments & flags

7. Write a script that takes flags `-v` (verbose), `-o FILE` (output), and one positional argument `<input>`. Use `getopts`.
8. Validate that at least one positional argument was passed; show usage and exit 1 otherwise.

## File processing

9. Write a script that backs up a file by copying it to `<file>.<timestamp>.bak`. Refuse to overwrite an existing backup.
10. Write a script that walks a directory tree and prints every empty file it finds.
11. Write a script that reads URLs from a file (one per line), curls each, and prints `URL  STATUS_CODE`. Skip blank/commented lines.

## Robustness

12. Add `set -euo pipefail; IFS=$'\n\t'` to one of your scripts and watch what breaks. Fix the breakage.
13. Add a `trap` that removes a tempfile when the script exits, errors, or is Ctrl+C'd.
14. Add a `flock`-based lock so two copies of your script can't run simultaneously.
15. Run `shellcheck` on every `.sh` you have. Fix the top warnings.

## Mini real-world

16. Write a script `deploy.sh` that:
    - Pulls the latest git on a remote server (via ssh)
    - Runs `pip install -r requirements.txt`
    - Restarts the systemd service `myapp`
    - Tails the journal logs for 5 seconds to confirm startup
    - Supports `--dry-run` mode that prints what it WOULD do

17. Write a script `cleanup-old-backups.sh` that deletes files in `/backup` older than 30 days, but prints what was deleted to a log file.

18. Write a script `healthcheck.sh` that:
    - Curls `http://localhost:8000/healthz`
    - Returns 0 if HTTP 200, 1 otherwise
    - Logs to syslog via `logger`

19. Write a one-line "system health" script that prints uptime, load, free RAM, root disk %, and number of failed services.

20. Make any of the above idempotent — running it twice should not cause new errors.

➡️ Next: [07-mixed-real-world.md](07-mixed-real-world.md)
