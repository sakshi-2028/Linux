# grep — Search Text with Patterns

`grep` = **G**lobally search for **R**egular **E**xpression and **P**rint. Possibly the most-used filter in UNIX.

## Basic usage

```bash
$ grep "pattern" file.txt           # print lines containing pattern
$ grep "pattern" *.txt              # across multiple files
$ grep -i "pattern" file.txt        # case-insensitive
$ grep -n "pattern" file.txt        # show line numbers
$ grep -c "pattern" file.txt        # count matching lines only
$ grep -v "pattern" file.txt        # INVERT — lines NOT matching
$ grep -w "word" file.txt           # match whole word only (not substring)
$ grep -x "exact line" file.txt     # exact full-line match
$ grep -l "pattern" *.txt           # filenames only (which files contain it)
$ grep -L "pattern" *.txt           # filenames that do NOT contain
```

## Recursive grep — search inside directories

```bash
$ grep -r "TODO" .                  # recurse current dir
$ grep -rn "TODO" .                 # + line numbers
$ grep -rIn "DATABASE_URL" /etc/    # -I = skip binaries
$ grep -rni --include="*.py" "import os" src/   # only .py files
$ grep -rni --exclude-dir=node_modules "x" .
```

## Context around matches

```bash
$ grep -A 3 "ERROR" log.txt         # 3 lines AFTER each match
$ grep -B 3 "ERROR" log.txt         # 3 lines BEFORE
$ grep -C 3 "ERROR" log.txt         # 3 lines both sides (context)
```

Lifesaver when reading logs.

## Regular expressions

`grep` supports **BRE** (basic) by default. Use `-E` for **ERE** (extended) — saner syntax. Or use `egrep`.

```bash
$ grep "ab*c" file.txt              # a, then 0+ b's, then c
$ grep -E "ab+c" file.txt           # a, then 1+ b's, then c
$ grep -E "ab?c" file.txt           # a, then 0 or 1 b, then c
$ grep -E "(cat|dog)" file.txt      # cat or dog
$ grep -E "[0-9]+" file.txt         # one or more digits
$ grep -E "^Error" log.txt          # lines starting with "Error"
$ grep -E "done$" file.txt          # lines ending with "done"
$ grep -E "^$" file.txt             # empty lines
$ grep -P "\d{3}-\d{4}" file.txt    # -P = Perl-style (\d, \w available)
```

### Common regex metacharacters

| Symbol | Meaning |
|---|---|
| `.` | any single character |
| `^` | start of line |
| `$` | end of line |
| `*` | 0+ of previous |
| `+` | 1+ of previous (ERE/PCRE) |
| `?` | 0 or 1 of previous (ERE/PCRE) |
| `[abc]` | one of a, b, c |
| `[^abc]` | NOT one of a, b, c |
| `[a-z]` | any lowercase letter |
| `\b` | word boundary (PCRE) |
| `\d \w \s` | digit / word char / whitespace (PCRE) |
| `(x\|y)` | x or y (ERE/PCRE) |
| `{n,m}` | between n and m repeats |

> When in doubt, use `grep -P` for the modern Perl syntax everyone knows. It also lets you use lookaheads `(?=...)`, lookbehinds `(?<=...)`, and non-greedy `*?`.

## `grep -E` (extended) vs `grep -P` (Perl)

```bash
$ grep -E "[0-9]{3}" file.txt           # 3 digits
$ grep -P "\d{3}"   file.txt           # same, Perl-style
$ grep -P "(?<=Bearer )\w+" auth.log    # capture token after "Bearer "
```

PCRE is more powerful but not available on every grep (BSD/macOS grep doesn't have `-P`). On macOS, install `grep` from Homebrew (`brew install grep`) to get GNU grep features.

## Useful flags combinations

```bash
$ grep -rni "password" .            # recursive, line nos, case-insensitive
$ grep -rE "^\s*#" *.conf           # find all commented-out lines
$ grep -vE "^\s*(#|$)" config.conf  # show only "real" lines (skip comments + blanks)
$ grep -o "[0-9]+" file.txt         # print ONLY the matched part (one per line)
$ grep -E "ERROR|WARN" log.txt | grep -v "noisy_pattern"  # chain filters
```

## Quiet mode — `-q`

For scripts that just need a yes/no:

```bash
if grep -q "DEBUG" config.ini; then
    echo "debug enabled"
fi
```

`-q` is silent and sets exit code only.

## Counting matches

`grep -c` counts matching **lines**. To count matching **occurrences** (multiple per line):

```bash
$ grep -o "pattern" file.txt | wc -l
```

## `grep -F` — fixed strings

When your pattern contains regex special chars and you want to search literally:

```bash
$ grep "192.168.1.1" file.txt           # `.` matches any character — wrong!
$ grep -F "192.168.1.1" file.txt        # treat as literal — right
$ fgrep "192.168.1.1" file.txt          # same as -F
```

## Speed and alternatives

For large directories, **`ripgrep`** (`rg`) is dramatically faster and respects `.gitignore`:

```bash
$ rg "TODO"                       # like grep -rn, fast, sane defaults
$ rg -t py "import os"            # only Python files
$ rg --hidden "secret"            # include hidden files
$ rg -F "192.168.1.1"             # fixed string
```

Install: `brew install ripgrep` / `apt install ripgrep`.

## TL;DR

- `grep -rni` is the daily incantation: recursive, line numbers, case-insensitive.
- `-A`, `-B`, `-C` for context when reading logs.
- `-v` to invert, `-l` to list files, `-c` to count.
- `-E` for sane regex, `-P` for Perl regex, `-F` for literal strings.
- Try **ripgrep** — faster and the syntax is more humane.

---

## Practice tasks

1. Find every `.conf` file under `/etc` containing the word "password" (case-insensitive).
2. From `/var/log/syslog`, show the last 50 ERROR lines with 3 lines of context above each.
3. Count how many lines in `/etc/passwd` use `/bin/bash` as the shell.
4. Find files in your home dir that mention "API_KEY" (recursive, ignore binaries).
5. From `ip a` output, extract just IPv4 addresses with `grep -oE`.
6. From a config file, show only the lines that are not blank and not commented-out.

➡️ Next: [sed & awk](04-sed-and-awk.md)
