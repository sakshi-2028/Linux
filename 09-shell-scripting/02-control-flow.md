# Control Flow — if, case, loops

## `if / elif / else`

```bash
if [[ condition ]]; then
    # ...
elif [[ other_condition ]]; then
    # ...
else
    # ...
fi
```

Realistic example:

```bash
read -p "How old are you? " age

if (( age < 0 )); then
    echo "Invalid age."
elif (( age < 18 )); then
    echo "You're a minor."
elif (( age < 65 )); then
    echo "Adult."
else
    echo "Senior."
fi
```

`(( … ))` is the **arithmetic context** — write conditions like a normal language.

### Combining conditions

```bash
if [[ -f "$1" && -r "$1" ]]; then ...
if [[ "$x" == "yes" || "$x" == "y" ]]; then ...
if [[ ! -d /backup ]]; then ...

# Use && / || between commands for "and then / or else":
mkdir -p /backup && cp -a data /backup
test -f config.yml || echo "config missing"
```

## `case` — pattern matching

Cleaner than long if/elif chains when matching strings or globs.

```bash
read -p "Continue? (y/n) " ans
case "$ans" in
    y|Y|yes|YES)
        echo "Going on"
        ;;
    n|N|no|NO)
        echo "Stopping"
        exit 0
        ;;
    *)
        echo "Bad input"
        exit 1
        ;;
esac
```

Patterns are **glob-style**, not regex. `;;` ends a branch.

### Useful real-world case

```bash
ENV="${1:-dev}"
case "$ENV" in
    dev|local)        config="config.dev.yml"  ;;
    stage|staging)    config="config.staging.yml" ;;
    prod|production)  config="config.prod.yml" ;;
    *)
        echo "Unknown environment: $ENV" >&2
        exit 1
        ;;
esac
```

## `for` loops

### Over a list of words

```bash
for fruit in apple banana cherry; do
    echo "I like $fruit"
done
```

### Over array elements

```bash
files=(a.txt b.txt c.txt)
for f in "${files[@]}"; do
    echo "Processing $f"
done
```

### Over command output (one item per word) — use carefully

```bash
for f in $(ls *.log); do            # ← word-splits; breaks if names have spaces
    echo "$f"
done
```

> **Safer pattern (always):** use globs directly OR a while-read loop.

```bash
for f in *.log; do
    [[ -e "$f" ]] || continue       # in case glob doesn't match anything
    echo "$f"
done
```

### C-style for

```bash
for ((i=0; i<5; i++)); do
    echo "iter $i"
done

for i in {1..10}; do                # brace expansion sequence
    echo "$i"
done

for i in {1..20..2}; do             # step of 2
    echo "$i"
done
```

## `while` loops

```bash
n=0
while (( n < 5 )); do
    echo "n=$n"
    ((n++))
done
```

### `while read` — read a file line by line (safe pattern)

```bash
while IFS= read -r line; do
    echo "got: $line"
done < /etc/hosts
```

Breakdown:

- `IFS=` prevents whitespace trimming.
- `-r` keeps backslashes literal.
- `< file` provides stdin.

### Reading from a pipe — gotcha

```bash
cat file | while read -r line; do
    sum=$((sum + 1))
done
echo "$sum"          # often 0! the loop ran in a SUBSHELL
```

The pipe puts `while` in a subshell, so `sum` doesn't survive. Use input redirection:

```bash
while read -r line; do
    sum=$((sum + 1))
done < file
echo "$sum"          # correct
```

Or use process substitution: `while ... done < <(command)`.

## `until` — loop while condition is FALSE

```bash
until [[ -f /tmp/ready ]]; do
    echo "waiting..."
    sleep 2
done
```

## `break` and `continue`

```bash
for i in {1..10}; do
    [[ $i -eq 5 ]] && continue        # skip 5
    [[ $i -eq 8 ]] && break           # stop at 8
    echo "$i"
done
```

## `select` — interactive menu

```bash
PS3="Pick one: "
select choice in apple banana cherry quit; do
    case "$choice" in
        apple|banana|cherry)
            echo "You picked $choice"
            ;;
        quit)
            break
            ;;
    esac
done
```

Useful for small interactive scripts.

## TL;DR

- `[[ ]]` for tests, `(( ))` for arithmetic conditions.
- `case` is cleaner for string/glob matching.
- For loops: glob (`*.log`) when possible; arrays (`"${arr[@]}"`); range (`{1..10}`); C-style for numeric.
- `while IFS= read -r line` is the safe file-reading pattern. Watch for pipe-subshell gotcha.

---

## Practice tasks

1. Loop over every `.md` file in the current directory and print its line count.
2. Read `/etc/passwd` line by line and print only usernames whose UID < 1000.
3. Write a script that takes one argument (`dev`/`stage`/`prod`) and prints the matching config file name.
4. Implement a "wait until file appears" with `until`.
5. Loop from 1 to 10; skip 4 and 7; stop after 9.
6. Why does `cat f | while read; do ...; done` lose variable state? Rewrite it safely.

➡️ Next: [Functions, Args & Returns](03-functions-and-args.md)
