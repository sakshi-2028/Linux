# Redirection & Pipes

Every program in Linux has three default channels:

| Channel | FD | Name | Default |
|---|---|---|---|
| stdin | 0 | standard input | your keyboard |
| stdout | 1 | standard output | your terminal |
| stderr | 2 | standard error | your terminal |

**Redirection** swaps these defaults with files. **Pipes** connect one command's stdout to another command's stdin. That is the whole game.

## Output redirection — `>` and `>>`

```bash
$ echo "hello" > file.txt        # write (overwrite if exists)
$ echo "world" >> file.txt       # append
$ ls /etc > etc-list.txt         # save output to a file
$ date > /tmp/now.txt
```

`>` **truncates** the file before writing. `>>` **appends** to the end. To be safe with overwrites:

```bash
$ set -o noclobber                # prevent > from clobbering existing files
$ echo "x" > exists.txt
bash: exists.txt: cannot overwrite existing file
$ echo "x" >| exists.txt           # >| forces overwrite even with noclobber
```

## Input redirection — `<`

Feed a file's content as a program's stdin:

```bash
$ wc -l < /etc/passwd            # count lines via stdin
49

$ mysql -u root < backup.sql     # run SQL file
```

## stderr — `2>` and `2>&1`

A common mistake: redirecting stdout with `>` does NOT capture errors.

```bash
$ ls /nope > out.txt             # error still prints to terminal
ls: cannot access '/nope': No such file or directory

$ ls /nope 2> err.txt            # capture stderr
$ ls /nope > out.txt 2> err.txt  # capture both, separately

$ ls /nope > all.txt 2>&1        # merge stderr into stdout
$ ls /nope &> all.txt            # shortcut for the above (bash)
$ ls /nope 2>/dev/null           # discard errors silently
```

> **Gotcha:** `2>&1` has to come *after* the stdout redirection. Order matters.

```bash
$ cmd 2>&1 > file        # WRONG: stderr → terminal, stdout → file
$ cmd > file 2>&1        # right: both → file
```

## The void — `/dev/null`

A magical file. Anything written to it disappears. Reading from it gives EOF immediately.

```bash
$ noisy_cmd > /dev/null           # discard stdout
$ noisy_cmd 2> /dev/null          # discard stderr
$ noisy_cmd > /dev/null 2>&1      # discard both
$ noisy_cmd &> /dev/null          # same, bash shortcut
```

Use it constantly in scripts when you don't care about output.

## Pipes — `|`

Connect stdout of one command to stdin of the next:

```bash
$ ls /etc | wc -l                       # how many entries in /etc?
$ ps aux | grep nginx                   # find nginx processes
$ cat /var/log/syslog | grep ERROR | tail -20
$ sort file.txt | uniq -c | sort -rn    # frequency count, top first
```

Pipes are the soul of UNIX. Read this line:

```
cat access.log | grep "404" | awk '{print $7}' | sort | uniq -c | sort -rn | head -10
```

Top 10 most-404'd URLs from an access log — built from 7 small tools. No script. No "real" programming. This is the philosophy.

### Pipes vs files — same idea, different storage

A pipe is just an in-memory FIFO. So these are essentially equivalent:

```bash
$ cmd1 | cmd2
# is like
$ cmd1 > /tmp/x && cmd2 < /tmp/x && rm /tmp/x
# but no disk involved
```

## `tee` — split a stream

Read stdin, write to BOTH stdout and a file. Like a T-junction.

```bash
$ ls | tee files.txt                  # show on screen AND save
$ make | tee build.log                # see compile output and save it
$ ls | tee -a all.log                 # -a = append
$ echo "secret" | sudo tee /etc/foo   # write to root-owned file via sudo
```

> **Famous pattern:** `sudo echo "x" > /etc/foo` does **not** work — the `>` happens in your unprivileged shell, not under sudo. Use `sudo tee` instead.

## Here documents — `<<`

Embed a multi-line string as stdin:

```bash
$ cat <<EOF > welcome.txt
Hello, $USER.
The date is $(date).
EOF

$ wc -l <<EOF
line one
line two
line three
EOF
3
```

Variables and command substitution are evaluated. To suppress (literal text), quote the delimiter:

```bash
$ cat <<'EOF'
$USER will NOT be expanded.
$(date) will NOT run.
EOF
```

## Here strings — `<<<`

Single-string stdin shortcut:

```bash
$ wc -w <<< "one two three four"
4

$ bc <<< "5 * 7"
35

$ grep "main" <<< "$(ps aux)"
```

## Process substitution — `<( … )` and `>( … )`

The shell creates a temporary file (or pipe) from a command's output, and gives the path:

```bash
$ diff <(ls dir1) <(ls dir2)              # compare two listings without temp files
$ diff <(cmd1) <(cmd2)
$ paste <(cut -f1 a.txt) <(cut -f1 b.txt) # join first columns of two files
```

The `<(cmd)` expands to something like `/dev/fd/63` — a file descriptor diff can read from.

## Command substitution — `$( … )` and backticks

Replace a command's output into the surrounding command. The modern form is `$( … )`:

```bash
$ echo "Today is $(date +%A)"
Today is Tuesday

$ files=$(ls *.log)               # store in a variable
$ tar -czf backup-$(date +%F).tar.gz dir/

$ kernel=`uname -r`                # backtick form (older, harder to nest)
```

Prefer `$( … )` — it nests cleanly: `$(echo $(date))`.

## Chaining commands

| Operator | Meaning |
|---|---|
| `;` | run sequentially regardless of result |
| `&&` | run next only if previous succeeded (exit code 0) |
| `\|\|` | run next only if previous FAILED |
| `&` | run in background |

```bash
$ make ; ls                 # always runs ls
$ make && ls                # ls only if make succeeded
$ make || echo "build broke" # only print on failure

$ apt update && apt upgrade -y && reboot
$ test -f file.txt || echo "missing"

$ long_task &              # background; prompt returns immediately
[1] 4521
```

## Exit codes

Every command returns an exit code: `0` = success, anything else = failure.

```bash
$ ls /etc
... output ...
$ echo $?
0

$ ls /nope
ls: cannot access '/nope': ...
$ echo $?
2
```

`$?` is the previous command's exit code. Scripts use this to decide what to do next:

```bash
if grep -q "ERROR" log.txt; then
    echo "found errors"
fi
```

## TL;DR

- `>` write, `>>` append, `<` input, `2>` stderr, `2>&1` merge.
- `|` connects stdout → stdin. Build pipelines from small tools.
- `tee` splits a stream to file + screen.
- `<<` here-doc, `<<<` here-string, `$( )` command sub, `<( )` process sub.
- `&&`, `||`, `;`, `&` chain commands by result / parallelism.

---

## Practice tasks

1. Save `ls -la /etc` to `/tmp/etc-list.txt`. Then count its lines.
2. Run `ls /noway` and capture **only the error** to `err.log`. Stdout should still appear on screen.
3. Find the 5 largest files in `/var/log` (hint: `du -ah | sort -rh | head`).
4. Read a here-doc that prints today's date and your username into `/tmp/greeting.txt`.
5. Why does `sudo echo "127.0.0.1 myhost" > /etc/hosts` fail? Fix it with `tee`.
6. Use process substitution to diff the sorted line counts of two files.

➡️ Next: [Viewing & Cutting](02-viewing-and-cutting.md)
