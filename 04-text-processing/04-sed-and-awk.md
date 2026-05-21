# sed & awk

`grep` finds. `sed` edits. `awk` computes. Together they are the holy trinity of text processing.

---

## sed — Stream EDitor

`sed` reads input line by line, applies a script, writes output. It does NOT modify the file unless you ask it to with `-i`.

### Most common form — substitute

```bash
$ sed 's/old/new/' file.txt          # replace first 'old' on each line
$ sed 's/old/new/g' file.txt         # /g = global, replace ALL on each line
$ sed 's/old/new/2' file.txt         # only the 2nd occurrence on each line
$ sed 's/old/new/gi' file.txt        # global + case-insensitive
```

The `s` command syntax: `s/pattern/replacement/flags`.

### In-place editing — `-i`

```bash
$ sed -i 's/foo/bar/g' file.txt          # edit file in place (Linux/GNU)
$ sed -i.bak 's/foo/bar/g' file.txt      # also keep backup as file.txt.bak

# On macOS (BSD sed), the syntax is different:
$ sed -i '' 's/foo/bar/g' file.txt       # empty backup arg required
```

### Delete lines

```bash
$ sed '/pattern/d' file.txt           # delete lines matching pattern
$ sed '/^$/d' file.txt                # delete empty lines
$ sed '/^#/d' file.txt                # delete comment lines
$ sed '5d' file.txt                   # delete line 5
$ sed '2,5d' file.txt                 # delete lines 2 through 5
$ sed '$d' file.txt                   # delete last line
```

### Print specific lines — `-n` + `p`

```bash
$ sed -n '5p' file.txt                # print only line 5
$ sed -n '5,10p' file.txt             # lines 5-10
$ sed -n '/error/p' file.txt          # lines matching pattern (like grep)
$ sed -n '/start/,/end/p' file.txt    # lines between two markers
```

### Insert / append / change

```bash
$ sed '3i\Inserted line' file.txt     # insert before line 3
$ sed '3a\Appended line' file.txt     # append after line 3
$ sed '3c\Replacement' file.txt       # replace line 3
$ sed '$a\End of file' file.txt       # add line at very end
```

### Multiple operations — `-e`

```bash
$ sed -e 's/foo/bar/g' -e '/^#/d' file.txt
$ sed 's/foo/bar/g; /^#/d' file.txt   # ; also works
```

### Capture groups

```bash
$ echo "Alice 30" | sed -E 's/(\w+) (\w+)/\2 \1/'
30 Alice

$ sed -E 's/(.*)\.txt$/\1.bak/' file.txt
```

`\1`, `\2` refer to the parenthesized groups in the pattern.

### Real-world sed patterns

```bash
# Strip trailing whitespace
$ sed -i 's/[[:space:]]*$//' *.py

# Convert Windows line endings (CRLF) to Unix (LF)
$ sed -i 's/\r$//' file.txt

# Comment out a config line
$ sed -i 's/^Port 22$/#Port 22/' /etc/ssh/sshd_config

# Change a config value
$ sed -i 's/^Port .*/Port 2222/' /etc/ssh/sshd_config
```

> **Gotcha:** Use a different delimiter when your pattern contains `/`:
> ```bash
> $ sed 's|/old/path|/new/path|g' file.txt
> ```

---

## awk — pattern → action language

`awk` reads input line by line, splits each line into **fields** by whitespace (configurable), and runs your script. Variables `$1`, `$2`, … are the fields. `$0` is the whole line. `NF` is the number of fields, `NR` is the current line number.

### Simplest awk — print fields

```bash
$ echo "Alice 30 Engineer" | awk '{print $1}'
Alice

$ echo "Alice 30 Engineer" | awk '{print $1, $3}'
Alice Engineer

$ ls -l | awk '{print $9, $5}'      # filename and size
$ cat /etc/passwd | awk -F: '{print $1}'   # -F: change delimiter to ':'
```

### Pattern + action

```bash
awk 'PATTERN { ACTION }'

$ awk '/error/ {print}' log.txt              # like grep
$ awk -F: '$3 < 1000 {print $1}' /etc/passwd # users with UID < 1000
$ awk '$5 > 1000000 {print $9}' files.list   # files bigger than 1M
$ awk 'NR==1' file.txt                       # just the first line
$ awk 'NR%2==0' file.txt                     # every even-numbered line
```

### BEGIN and END

`BEGIN { ... }` runs before any input; `END { ... }` runs after.

```bash
$ awk 'BEGIN { print "Start" } { print } END { print "Lines:", NR }' file.txt
```

### Sum / average / counts

```bash
# Sum column 3
$ awk '{sum += $3} END {print sum}' data.txt

# Average
$ awk '{sum += $3; n++} END {print sum/n}' data.txt

# Top URL by bytes from access log (assuming col 7 = url, col 10 = bytes)
$ awk '{bytes[$7] += $10} END {for (url in bytes) print bytes[url], url}' access.log | sort -rn | head
```

### Real-world awk one-liners

```bash
# Print just the IP from `ip a` output
$ ip -o -4 a | awk '{print $4}'

# CSV: select rows where col 3 > 50
$ awk -F',' '$3 > 50' data.csv

# Show non-comment, non-empty lines (like grep but in awk)
$ awk '!/^[[:space:]]*#/ && NF' config.txt

# Sum sizes of files in `ls -l`
$ ls -l | awk '{sum += $5} END {print sum}'

# Reformat: surname, name → name surname
$ echo "Doe John" | awk '{print $2, $1}'

# Print line N
$ awk 'NR==5' file.txt
```

### `printf` for formatted output

```bash
$ awk '{ printf "%-10s %d\n", $1, $2 }' data.txt
```

### Multiple files & `FILENAME`

```bash
$ awk 'END {print NR, "total lines across", NF, "fields"}' *.log
```

---

## When to use sed vs awk vs Python

- **`sed`** — when you need to change text in place. Find/replace, line deletion, line insertion. Avoid for complex logic.
- **`awk`** — when you need columns, math, conditionals on structured (whitespace/CSV) data. Excels at one-liners.
- **`python` / real script** — when logic gets complex, you need libraries, or you'll re-run it many times.

A loose rule: if your awk has more than ~3 statements, consider Python.

---

## TL;DR

- `sed 's/x/y/g'` for substitute, `-i` to edit in place, `'5d'` to delete line 5.
- `awk '{print $1}'` for column extraction, `-F:` for custom delimiter.
- `awk '/pat/ {sum += $2} END {print sum}'` for ad-hoc analytics.
- Together they cover 80% of what you'd otherwise write a script for.

---

## Practice tasks

1. Use `sed` to replace `localhost` with `127.0.0.1` everywhere in `hosts.txt`.
2. Print only lines 50 to 60 of `/etc/services` using `sed`.
3. From `/etc/passwd`, print username and UID separated by a comma (use `awk`).
4. From `ls -lh`, list each file name and size, sorted by size descending.
5. Sum the file sizes in `/var/log` (use `awk`).
6. Delete all blank lines and comment lines from a config file with `sed`.
7. From `df -h`, print only mount points with usage > 80%.

➡️ Section complete! Next: [05 — Users & Permissions](../05-users-permissions/)
