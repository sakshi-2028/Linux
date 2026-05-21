# Bash Basics

## Your first script

```bash
#!/usr/bin/env bash

echo "Hello, $USER"
echo "Today is $(date)"
```

Save as `hello.sh`, make executable, run:

```bash
$ chmod +x hello.sh
$ ./hello.sh
Hello, sakshi
Today is Wed May 21 14:00:00 IST 2026
```

### Shebang — `#!/usr/bin/env bash`

The first line tells the kernel which interpreter to use. Two forms:

```bash
#!/bin/bash                 # absolute path to bash (always works on Linux)
#!/usr/bin/env bash         # find bash in PATH (more portable, esp. on macOS)
```

Without a shebang, the script runs in whatever shell you happen to be in — non-portable. **Always include it.**

## Variables

```bash
NAME="Sakshi"               # no spaces around =
echo "Hello, $NAME"          # interpolate inside "..."
echo 'Hello, $NAME'          # SINGLE quotes = literal — prints $NAME
echo "Hello, ${NAME}"        # ${ } is the safe form, useful for "${NAME}sville"

COUNT=42
echo "Count: $COUNT"
echo "Doubled: $((COUNT * 2))"          # arithmetic expansion
```

Some rules:

- **No spaces around `=`** when assigning.
- Variables are strings by default. `$((expr))` is arithmetic.
- Reference with `$VAR` or `${VAR}`. The brace form lets you stick text on: `${VAR}abc`.

### Quoting matters

```bash
files="my docs"
ls $files       # tries to ls 'my' and 'docs' — broken!
ls "$files"     # treats as one argument — correct
```

**Always quote variables** unless you have a specific reason not to. Saves hours of debugging.

### Single vs double quotes

| Form | Behavior |
|---|---|
| `"text"` | variables expand, command substitution works, `\$`, `\"`, `\\` are escapes |
| `'text'` | literal — nothing is expanded |
| no quotes | word-split by whitespace, glob-expanded |

```bash
$ echo "user is $USER"      # user is sakshi
$ echo 'user is $USER'      # user is $USER
$ echo $UNSET               # (empty)
$ echo "${UNSET:-default}"  # default value if unset
```

### Useful parameter expansions

```bash
${VAR:-default}              # use VAR or "default" if VAR is unset/empty
${VAR:=default}              # use VAR; ALSO assign default if unset
${VAR:?message}              # error out with message if VAR is unset
${VAR:+other}                # use "other" if VAR is SET (otherwise empty)

${VAR#prefix}                # strip shortest matching prefix
${VAR##prefix}               # strip longest matching prefix
${VAR%suffix}                # strip shortest matching suffix
${VAR%%suffix}               # strip longest matching suffix

${VAR/old/new}               # replace first occurrence
${VAR//old/new}              # replace ALL occurrences

${#VAR}                      # length of VAR
${VAR:offset:length}         # substring
${VAR^^}                     # uppercase
${VAR,,}                     # lowercase
```

Examples:

```bash
PATH=/usr/local/bin:/usr/bin:/bin
echo ${PATH##*:}          # bin             (strip longest prefix ending with :)
file=archive.tar.gz
echo ${file%.gz}          # archive.tar     (strip .gz suffix)
echo ${file%.*}           # archive.tar     (strip last .*)
echo ${file%%.*}          # archive          (strip everything from first .)
```

These look cryptic but become second nature.

## Environment variables

Variables `export`ed are visible to child processes:

```bash
MY_VAR="local"           # shell variable only
export GLOBAL_VAR="seen by children"

# In a subshell or child program:
echo $GLOBAL_VAR         # "seen by children"
echo $MY_VAR             # empty
```

List your env: `env` or `printenv`.

Common env vars:

| Variable | Meaning |
|---|---|
| `$HOME` | home directory |
| `$USER` | username |
| `$PATH` | command search path |
| `$PWD` | current working dir |
| `$SHELL` | the user's login shell |
| `$EDITOR` | preferred text editor |
| `$LANG`, `$LC_*` | locale / language settings |

## Reading user input

```bash
read -p "Your name: " name
echo "Hello, $name"

read -sp "Password: " pw       # -s = silent (don't echo)
echo
echo "OK"
```

## Command substitution

```bash
NOW=$(date +%F)             # 2026-05-21
COUNT=$(ls /etc | wc -l)
echo "Today: $NOW, /etc has $COUNT entries."

# Older syntax with backticks (avoid):
NOW=`date +%F`
```

Prefer `$()` — it nests.

## Arithmetic

```bash
A=5
B=3
echo $((A + B))             # 8
echo $((A * B))             # 15
echo $((A ** 2))            # 25
echo $((A / B))             # 1 (integer division)
echo $((A % B))             # 2

(( A++ ))                    # post-increment
(( C = A * 2 ))             # assignment inside (( ))

# For floating point, use bc:
echo "scale=2; 10/3" | bc   # 3.33
```

## Arrays

```bash
fruits=(apple banana cherry)
echo "${fruits[0]}"          # apple
echo "${fruits[@]}"           # all elements
echo "${#fruits[@]}"          # length

fruits+=(date)                # append
unset 'fruits[1]'             # delete element

# Iterate:
for f in "${fruits[@]}"; do
    echo "$f"
done

# Associative arrays (bash 4+):
declare -A age
age[alice]=30
age[bob]=25
echo "${age[alice]}"          # 30
for k in "${!age[@]}"; do
    echo "$k → ${age[$k]}"
done
```

## Conditionals — `[[ ]]`

Use `[[ ]]` (bash-native, modern) instead of the old `[ ]` (test). It's safer and more powerful.

```bash
if [[ -f file.txt ]]; then
    echo "exists"
fi

[[ "$a" == "$b" ]]            # string equality
[[ "$a" != "$b" ]]
[[ "$a" =~ ^[0-9]+$ ]]         # regex match
[[ -z "$s" ]]                  # string is empty
[[ -n "$s" ]]                  # string is non-empty
[[ $n -eq 0 ]]                 # numeric equal (-ne, -lt, -le, -gt, -ge)
```

File tests:

| Test | True if… |
|---|---|
| `-e f` | exists |
| `-f f` | regular file |
| `-d f` | directory |
| `-L f` | symlink |
| `-r f` | readable |
| `-w f` | writable |
| `-x f` | executable |
| `-s f` | non-empty file |
| `f1 -nt f2` | f1 newer than f2 |
| `f1 -ot f2` | f1 older than f2 |

```bash
if [[ -d /var/log && -w /var/log ]]; then
    echo "I can write to /var/log"
fi
```

## TL;DR

- Start scripts with `#!/usr/bin/env bash`. `chmod +x` to run.
- No spaces around `=`. Quote variables: `"$VAR"`.
- `$()` for command substitution, `$(())` for arithmetic, `[[ ]]` for tests.
- Parameter expansion (`${VAR:-default}`, `${VAR%.ext}`) is your best friend.

---

## Practice tasks

1. Write a script that prints your username, hostname, and current date.
2. Prompt the user for their name and a number, then print the doubled number with a greeting.
3. Given `file=hello.tar.gz`, extract `hello` (strip both extensions) using parameter expansion.
4. Read a list of file names from an array and print each one.
5. Check if `/etc/passwd` exists and is readable; report yes/no.
6. Write a conditional that reports if a given variable is empty.

➡️ Next: [Control Flow](02-control-flow.md)
