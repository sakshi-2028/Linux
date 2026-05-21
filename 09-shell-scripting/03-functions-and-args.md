# Functions, Arguments & Return Values

## Script arguments — `$1`, `$2`, …

```bash
#!/usr/bin/env bash
# greet.sh

echo "Script name : $0"
echo "First arg   : $1"
echo "Second arg  : $2"
echo "All args    : $@"
echo "All args (one string): $*"
echo "Number of args: $#"
echo "Process PID : $$"
echo "Last exit code: $?"
```

```bash
$ ./greet.sh alice 30 engineer
Script name : ./greet.sh
First arg   : alice
Second arg  : 30
All args    : alice 30 engineer
Number of args: 3
```

| Variable | Meaning |
|---|---|
| `$0` | the script name |
| `$1 … $9` | positional args |
| `${10}` | for args ≥ 10 |
| `$@` | all args, each quoted separately ("$@" = "$1" "$2" ...) |
| `$*` | all args as one string |
| `$#` | count of args |
| `$$` | PID of script |
| `$?` | exit code of previous command |
| `$!` | PID of last backgrounded |

> **Always use `"$@"`** when forwarding args. `"$*"` collapses to one string; `$@` (unquoted) word-splits.

## Required argument check

```bash
if [[ $# -lt 1 ]]; then
    echo "Usage: $0 <name>" >&2
    exit 1
fi
NAME="$1"
```

Or use parameter expansion:

```bash
NAME="${1:?Usage: $0 <name>}"
```

## Shift

`shift` drops `$1` and moves everything left:

```bash
while [[ $# -gt 0 ]]; do
    echo "arg: $1"
    shift
done
```

## Parsing flags with `getopts`

For real CLI scripts:

```bash
#!/usr/bin/env bash
verbose=0
output=""

while getopts "vo:h" opt; do
    case "$opt" in
        v) verbose=1 ;;
        o) output="$OPTARG" ;;
        h) echo "Usage: $0 [-v] [-o file]"; exit 0 ;;
        *) echo "Bad flag"; exit 1 ;;
    esac
done
shift $((OPTIND - 1))    # remaining args after flags

echo "verbose=$verbose output=$output remaining=$*"
```

`getopts` only supports short single-letter flags. For long options (`--verbose`), use a manual `case` loop or a tool like `getopt` (different command, BSD-incompatible) — most people just do their own loop.

## Functions

```bash
greet() {
    local name="$1"
    local age="${2:-unknown}"
    echo "Hello $name (age $age)"
}

greet Alice 30
greet Bob
```

- **No `function` keyword needed** (though `function greet() { … }` also works).
- **`local`** restricts scope. Without it, variables are global to the script.
- Args inside a function: `$1`, `$2`, `$@`, etc. (shadowing script args).
- The function's "return value" is its **exit code** (0–255). For string returns, **echo** and capture with `$(...)`.

### Returning data

```bash
get_user() {
    echo "sakshi"        # this is the "return value" (captured by $())
    return 0             # exit status (0 = success)
}

user=$(get_user)
echo "user is $user"
```

### Reusing functions across scripts

Put functions in a separate file and source it:

```bash
# lib.sh
greet() { echo "Hi $1"; }

# main.sh
#!/usr/bin/env bash
source ./lib.sh           # or:  . ./lib.sh
greet Sakshi
```

## Exit codes

Every script should set its exit code intentionally:

```bash
exit 0              # success
exit 1              # generic failure
exit 2              # misuse of the script (per convention)
```

Inside functions, `return N` instead of `exit`.

`$?` holds the last command's exit code. Use it explicitly when needed:

```bash
some_command
status=$?
if (( status != 0 )); then
    echo "Failed with $status" >&2
    exit "$status"
fi
```

## Real-world skeleton — copy/paste template

```bash
#!/usr/bin/env bash
#
# my-tool.sh — Short description of what this does.
#
# Usage:
#   ./my-tool.sh [-v] [-o FILE] <arg1> <arg2>
#
set -euo pipefail              # strict mode (next file explains why)
IFS=$'\n\t'

usage() {
    cat <<EOF
Usage: $0 [-v] [-o FILE] <arg1> <arg2>
  -v        verbose
  -o FILE   output to FILE
EOF
    exit 1
}

main() {
    local verbose=0 output=""
    while getopts "vo:h" opt; do
        case "$opt" in
            v) verbose=1 ;;
            o) output="$OPTARG" ;;
            h|*) usage ;;
        esac
    done
    shift $((OPTIND - 1))

    [[ $# -lt 2 ]] && usage
    local a="$1" b="$2"

    (( verbose )) && echo "v on; output=$output"
    echo "Got $a and $b"
}

main "$@"
```

This is a battle-tested pattern. Steal it for every non-trivial script.

## Useful built-in functions and patterns

### `printf` — better than `echo` for formatting

```bash
printf "%-10s %5d\n" "alice" 30
printf "%.2f\n" 3.14159
```

### `local -r` for read-only vars

```bash
const() {
    local -r LIMIT=10
    echo "$LIMIT"
}
```

### Returning success/failure cleanly

```bash
is_file_ok() {
    [[ -f "$1" && -r "$1" ]]
}

if is_file_ok config.yml; then
    echo "ok"
fi
```

The function's last command's exit code IS its return code — no need for `return`.

## TL;DR

- `$1`, `$@`, `$#`, `$?`, `$$`, `$!` — memorize them.
- Always quote: `"$@"`.
- `getopts` for short flags; manual case loop for long ones.
- Functions use `local`, exit via status code, "return" strings via `echo`.
- Use the script skeleton above as a starting point for anything serious.

---

## Practice tasks

1. Write a script that takes `--source PATH --dest PATH` and rsyncs source → dest.
2. Add a `-v` flag that toggles verbose output (use `getopts`).
3. Write a function `require_file()` that exits with an error if its arg doesn't exist.
4. Refactor a script you have into a `main "$@"` style with helper functions.
5. Write a function that returns the number of files in a directory (echo the count, capture with `$(...)`).
6. Why does `myfunc(){ local x=$(cmd); }` mask the exit code of `cmd`?

➡️ Next: [Robust Scripts](04-robust-scripts.md)
