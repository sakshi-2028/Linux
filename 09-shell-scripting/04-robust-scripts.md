# Robust Scripts — strict mode, traps, idioms

By default, bash is very forgiving. A typo in a variable name returns empty. A failing command continues to the next line. This is the source of many production disasters.

Pro scripts turn on **strict mode** and add a few habits.

## Strict mode — `set -euo pipefail`

Place this near the top of every serious script:

```bash
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'
```

| Flag | Effect |
|---|---|
| `-e` | **exit on error** — script aborts if any command fails (non-zero exit) |
| `-u` | **unset vars are errors** — `$UNDEFINED` is now an error, not empty |
| `-o pipefail` | a pipeline's exit code is the **first failing** command's, not just the last |
| `IFS=$'\n\t'` | safer word-splitting (only newlines and tabs, NOT spaces) |

### Why each matters

```bash
# Without -e:
rm -rf "$VAR/data"      # if $VAR is empty: rm -rf /data (disaster)
some_critical_step       # runs even if rm failed

# With -e:
rm -rf "$VAR/data"      # aborts the whole script if this fails
some_critical_step       # only runs if rm succeeded
```

```bash
# Without -u:
echo "Path: $PAHT"      # typo — prints "Path: " and continues

# With -u:
echo "Path: $PAHT"      # PAHT: unbound variable → exit
```

```bash
# Without pipefail:
some_failing_cmd | tee log.txt
# Exit code = 0 (from tee), failure of some_failing_cmd is HIDDEN

# With pipefail:
# Exit code = first non-zero in the pipe
```

### When you intentionally allow failure

```bash
set +e                  # disable
some_might_fail
status=$?
set -e                  # re-enable

# Or, idiomatic:
some_might_fail || true
some_might_fail || status=$?
if ! some_might_fail; then
    echo "failed gracefully"
fi
```

## `trap` — cleanup on signals & exit

```bash
TMP=$(mktemp)
trap 'rm -f "$TMP"' EXIT

# ... use $TMP freely ...
```

The cleanup runs no matter how the script exits — success, error, SIGINT, SIGTERM. Use this for any tempfile / lock / partial output.

You can trap specific signals:

```bash
trap 'echo "interrupted"; exit 130' INT
trap 'echo "terminated"; exit 143' TERM
trap 'cleanup_partial' ERR        # runs on any error (with -e on)
```

## Lock files — single instance

Prevent concurrent runs:

```bash
LOCKFILE=/var/lock/$(basename "$0").lock
exec 200>"$LOCKFILE"
flock -n 200 || { echo "Already running."; exit 1; }
trap 'rm -f "$LOCKFILE"' EXIT
```

`flock -n` returns immediately if the lock is taken.

## Defensive helpers

```bash
require() {
    command -v "$1" >/dev/null 2>&1 || { echo "Need '$1' but it's not installed." >&2; exit 1; }
}

require rsync
require jq
```

## Logging

```bash
log() {
    printf '[%s] %s\n' "$(date +'%F %T')" "$*" >&2
}

log "starting backup"
log "done"
```

Send logs to stderr so they don't pollute stdout (which scripts often pipe into other tools).

## Idempotency

A good script can be run twice without breaking things. Examples:

```bash
mkdir -p /var/myapp                          # -p = no error if exists
ln -sf source link                            # -f = force replace
sudo systemctl enable --now myapp.service     # enable + start in one step
grep -q "$LINE" /etc/file || echo "$LINE" >> /etc/file
```

Avoid: `mkdir` (errors if exists), unconditional `echo X >> file` (duplicates the line every run).

## Dry-run mode

```bash
DRY_RUN="${DRY_RUN:-0}"

run() {
    if (( DRY_RUN )); then
        echo "[DRY] $*"
    else
        "$@"
    fi
}

run rm -rf /tmp/old
run cp data.txt /backup/
```

Now `DRY_RUN=1 ./script.sh` shows what *would* happen.

## ShellCheck — your bash linter

[`shellcheck`](https://www.shellcheck.net/) catches dozens of bugs you'll otherwise hit in production.

```bash
$ sudo apt install shellcheck
$ shellcheck myscript.sh
```

Run it on every script you write. It will save your career.

## Style tips

- One blank line between logical blocks; no big comment blocks explaining the obvious.
- Use `lowercase_with_underscores` for variables; `UPPERCASE` for constants/env vars.
- Group functions at the top, `main "$@"` at the bottom.
- Validate inputs early; fail fast with a helpful message.
- Use `$(...)` not backticks.
- Use `[[ ]]` not `[ ]`.
- Always quote `"$var"`.
- Add a `usage()` function and call it on `-h` or wrong args.

## Example: a real backup script

```bash
#!/usr/bin/env bash
#
# backup.sh — Snapshot /var/www into /backup with date-stamped folder.
#
set -euo pipefail
IFS=$'\n\t'

readonly SRC="/var/www"
readonly DEST_ROOT="/backup"
readonly DATE="$(date +%F)"
readonly DEST="$DEST_ROOT/$DATE"
readonly LATEST="$DEST_ROOT/latest"

log() { printf '[%s] %s\n' "$(date +'%T')" "$*" >&2; }

main() {
    [[ -d "$SRC"  ]] || { log "Source $SRC missing"; exit 1; }
    mkdir -p "$DEST_ROOT"

    log "Backing up $SRC → $DEST"
    rsync -a --delete --link-dest="$LATEST" "$SRC/" "$DEST/"

    ln -sfn "$DEST" "$LATEST"
    log "Done. Symlink: $LATEST → $DEST"
}

main "$@"
```

This is idempotent, uses `--link-dest` for cheap incremental backups, updates a `latest` symlink, logs progress, and fails fast on error.

## TL;DR

- Top of every script: `set -euo pipefail; IFS=$'\n\t'`.
- Use `trap … EXIT` to clean up tempfiles and locks.
- `flock` for single-instance guarantees.
- Always quote vars. Always test with `shellcheck`.
- Idempotent + dry-run + logs = production-grade.

---

## Practice tasks

1. Add strict mode to an existing script and watch what breaks.
2. Add a `trap … EXIT` to clean up a `mktemp` file.
3. Make a script that fails politely if `jq` isn't installed.
4. Add `--dry-run` to a script you have.
5. Run `shellcheck` on every `.sh` in your `~/scripts` and fix the warnings.
6. Combine all of the above into a small "deploy" script that's idempotent.

➡️ Section complete! Next: [10 — Disk & Storage](../10-disk-storage/)
