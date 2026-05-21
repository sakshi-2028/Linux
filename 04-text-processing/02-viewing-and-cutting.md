# Viewing & Cutting Text

A toolbox of small utilities. Memorize the flags you use daily.

## `cat` — concatenate (and show)

```bash
$ cat file.txt                  # print full file
$ cat a.txt b.txt > all.txt     # concatenate files
$ cat -n file.txt               # number every line
$ cat -A file.txt               # show invisible chars (tabs as ^I, line ends as $)
```

> **Anti-pattern:** `cat file | grep x`. Just write `grep x file`. Useless use of `cat` ("UUOC").

## `head` and `tail` — first / last lines

```bash
$ head file.txt                 # first 10 lines (default)
$ head -n 20 file.txt           # first 20
$ head -n -5 file.txt           # all except last 5

$ tail file.txt                 # last 10 lines
$ tail -n 50 file.txt           # last 50
$ tail -n +20 file.txt          # from line 20 onward

$ tail -f /var/log/syslog       # FOLLOW — watch as new lines arrive
$ tail -F log.txt               # follow + reopen if rotated (better for prod logs)
```

`tail -f` is the most common way to watch live logs.

## `less` — paged viewer

For big files, `less` is friendlier than `cat`:

```bash
$ less /var/log/syslog
$ less +F file        # start in follow mode (like tail -f, but you can scroll)
```

Inside `less`:

| Key | Action |
|---|---|
| `Space` / `f` | next page |
| `b` | previous page |
| `↓ ↑` / `j k` | line by line |
| `g` | top of file |
| `G` | bottom of file |
| `/pattern` | search forward |
| `?pattern` | search backward |
| `n` / `N` | next / prev match |
| `q` | quit |

> `less` is more than `more`. Both exist; prefer `less`.

## `wc` — word/line/char count

```bash
$ wc file.txt
  120  640 4500 file.txt
# lines words bytes filename

$ wc -l *.log                   # line counts of all logs
$ wc -l < file.txt              # lines only, no filename
$ ls | wc -l                    # how many things here?
```

## `cut` — extract columns

Slice fields by delimiter or character position:

```bash
$ cut -d':' -f1 /etc/passwd            # first field (username), : delimited
$ cut -d':' -f1,3 /etc/passwd          # fields 1 and 3
$ cut -d',' -f2-4 data.csv             # fields 2 through 4

$ cut -c1-10 file.txt                  # first 10 characters of each line
$ cut -c5- file.txt                    # from char 5 to end
```

> **Gotcha:** `cut` does not handle quoted CSV. For real CSV use `csvkit` (`csvcut`, `csvgrep`) or `awk`.

## `sort`

```bash
$ sort file.txt                 # alphabetical
$ sort -r file.txt              # reverse
$ sort -n numbers.txt           # numeric (so "10" comes after "2", not before)
$ sort -h sizes.txt             # human-numeric (handles 1K, 5M, 2G)
$ sort -k 2 data.txt            # sort by column 2 (whitespace-separated)
$ sort -k 2,2n -k 1,1 data.txt  # column 2 numeric, then column 1 alphabetically
$ sort -u file.txt              # sort + dedupe in one
$ sort -t: -k3n /etc/passwd     # delimiter ':' , sort by UID
```

## `uniq` — adjacent duplicate filter

`uniq` only collapses **adjacent** duplicates. Almost always pair with `sort` first.

```bash
$ sort file.txt | uniq               # dedupe
$ sort file.txt | uniq -c            # count each unique line
$ sort file.txt | uniq -d            # only show lines that have duplicates
$ sort file.txt | uniq -u            # only unique-once lines
$ sort -k 2 | uniq -f 1              # ignore first field when comparing
```

Famous frequency pattern:

```bash
$ cat access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head
# Top IPs by request count
```

## `tr` — translate or delete characters

`tr` reads stdin, transforms, writes stdout.

```bash
$ echo "hello" | tr 'a-z' 'A-Z'           # uppercase
HELLO

$ echo "Hello" | tr -d ' '                # delete spaces
$ cat file.txt | tr -s ' '                # squeeze repeated spaces into one
$ cat file.txt | tr '\t' ','              # tabs → commas
$ cat file.txt | tr -d '\r'               # remove Windows CRs
```

## `paste` — join lines side-by-side

```bash
$ cat names.txt
Alice
Bob
$ cat ages.txt
30
25
$ paste names.txt ages.txt
Alice   30
Bob     25
$ paste -d',' names.txt ages.txt
Alice,30
Bob,25
```

## `join` — relational join on a key

For two sorted files sharing a column (think SQL JOIN):

```bash
$ cat emp.txt
1 Alice
2 Bob
$ cat sal.txt
1 50000
2 60000
$ join emp.txt sal.txt
1 Alice 50000
2 Bob 60000
```

Less common but powerful when you have two CSV-ish files to combine.

## `split` — split a big file

```bash
$ split -l 1000 big.log small_       # 1000 lines per file: small_aa, small_ab, ...
$ split -b 100M big.iso piece_       # split by byte size
```

## `column` — pretty-print tables

```bash
$ cat data.tsv | column -t          # align tab-separated columns
$ mount | column -t                 # readable mount table
```

## `xxd` / `od` — hex dump

```bash
$ xxd file.bin | head
00000000: 7f45 4c46 0201 0100 0000 0000 0000 0000  .ELF............

$ od -c file.txt | head             # show file as chars/bytes
```

Useful for spotting weird invisible chars (BOM, Windows CRs, NULs).

## TL;DR

- `cat`, `head`, `tail`, `less` to view.
- `wc` to count, `cut` to slice columns, `sort` to order, `uniq` to dedupe, `tr` to translate chars.
- `paste`, `join` to combine files, `split` to break up big ones.
- The frequency pattern `sort | uniq -c | sort -rn` will appear in interviews and in real work.

---

## Practice tasks

1. Show the top 5 longest words in `/usr/share/dict/words`.
2. Print only the username and shell columns from `/etc/passwd`.
3. Tail the last 100 lines of `/var/log/syslog`. Filter for `ERROR`. Get unique error messages with counts.
4. Convert all tabs in `file.tsv` to commas.
5. Count how many unique processes (by name) are running. (`ps -eo comm | sort | uniq | wc -l`)
6. Use `paste` to merge two columns side-by-side into a CSV.

➡️ Next: [grep](03-grep.md)
