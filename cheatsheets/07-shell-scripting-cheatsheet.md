# Cheatsheet — Shell Scripting

## Script header (always)

```bash
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'
```

## Variables

```bash
NAME="alice"
echo "$NAME"               # always quote
echo "${NAME}sville"       # ${} when sticking text on
echo 'literal $NAME'       # single = literal

COUNT=42
echo $((COUNT * 2))        # arithmetic
```

## Parameter expansion

```bash
${VAR:-default}            # if VAR unset → default
${VAR:=default}            # also assign
${VAR:?err msg}            # error out if unset
${VAR:+other}              # if set → other else empty

${VAR#prefix}              # strip shortest prefix
${VAR##prefix}             # strip longest prefix
${VAR%suffix}              # strip shortest suffix
${VAR%%suffix}             # strip longest suffix

${VAR/old/new}             # replace first
${VAR//old/new}            # replace all
${#VAR}                    # length
${VAR^^}; ${VAR,,}         # upper / lower
${VAR:offset:length}       # substring
```

## Script args

```bash
$0          # script name
$1..$9      # positional
${10}       # 10+
$@          # all args (quoted separately)
$#          # arg count
$$          # PID
$?          # last exit code
$!          # PID of last bg

shift       # drop $1, shift others left
```

## Conditionals

```bash
if [[ -f file ]]; then ...
elif [[ -d dir ]]; then ...
else ...
fi

[[ "$a" == "$b" ]]            # string equal
[[ "$a" =~ ^[0-9]+$ ]]         # regex match
[[ -z "$s" ]]                  # empty
[[ -n "$s" ]]                  # non-empty
(( n > 0 ))                    # arithmetic
[[ -f file && -r file ]]       # AND
[[ -f a || -f b ]]             # OR
[[ ! -d dir ]]                 # NOT

# File tests
-e exists, -f file, -d dir, -L symlink
-r readable, -w writable, -x executable
-s non-empty, f1 -nt f2 (newer)
```

## case

```bash
case "$x" in
    y|Y) echo yes ;;
    n|N) echo no ;;
    *)   echo other ;;
esac
```

## Loops

```bash
for f in *.log; do
    [[ -e "$f" ]] || continue
    echo "$f"
done

for i in {1..10}; do echo $i; done
for ((i=0;i<5;i++)); do echo $i; done

while [[ $n -lt 5 ]]; do ...; done
until [[ -f /tmp/ready ]]; do sleep 2; done

while IFS= read -r line; do
    echo "$line"
done < file.txt

# Note: piping into while creates a subshell. Use redirect or proc-sub:
while ...; do ...; done < <(some_cmd)
```

## Functions

```bash
greet() {
    local name="$1"
    local greeting="${2:-Hello}"
    echo "$greeting, $name"
}

greet Alice Hi             # → "Hi, Alice"

result=$(greet Alice)      # capture "return"
```

## getopts (short flags)

```bash
while getopts "vo:h" opt; do
    case $opt in
        v) verbose=1 ;;
        o) output=$OPTARG ;;
        h|*) echo "usage..."; exit 1 ;;
    esac
done
shift $((OPTIND - 1))
```

## Trap + cleanup

```bash
TMP=$(mktemp)
trap 'rm -f "$TMP"' EXIT
trap 'echo aborted; exit 130' INT

# Singleton script — exit if another instance running
LOCK=/tmp/$(basename "$0").lock
exec 200>"$LOCK"
flock -n 200 || { echo "running already"; exit 1; }
```

## Logging helper

```bash
log() { printf '[%s] %s\n' "$(date +'%T')" "$*" >&2; }
log "starting"
```

## Useful

```bash
command -v jq >/dev/null || { echo "need jq"; exit 1; }
shellcheck myscript.sh         # static linter — always run
```
