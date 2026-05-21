# Cheatsheet — Text Processing

## Redirection

```bash
cmd > file          # write (overwrite)
cmd >> file         # append
cmd < file          # input from file
cmd 2> err          # stderr to file
cmd > out 2>&1      # both to same file (order!)
cmd &> all          # bash shortcut: both
cmd > /dev/null     # discard stdout
cmd 2>/dev/null     # discard stderr
cmd1 | cmd2         # pipe
cmd | tee file      # write to file AND screen
```

## View files

```bash
cat file
head -n 20 file
tail -n 50 file
tail -f /var/log/syslog       # follow
tail -F /var/log/myapp.log    # follow + reopen on rotate
less file                      # paged: /search, n, q
```

## Slice / sort / count

```bash
cut -d':' -f1 /etc/passwd      # first field, : delim
cut -c1-10 file                # first 10 chars per line

sort file                       # alphabetical
sort -n nums.txt                # numeric
sort -h sizes.txt               # human (1K, 5M)
sort -k 2 data.txt              # by column 2
sort -u file                    # sort + dedupe
sort -t: -k3n /etc/passwd       # sort by UID

uniq -c                          # count adjacent duplicates
uniq -d                          # only duplicates
uniq -u                          # only uniques

wc -l file                       # lines
wc -w file                       # words

tr 'a-z' 'A-Z'                   # uppercase
tr -d ' '                        # delete spaces
tr -s ' '                        # squeeze repeated spaces
```

## Frequency pattern

```bash
sort | uniq -c | sort -rn | head
# e.g. top IPs by request count
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head
```

## grep

```bash
grep "pat" file
grep -i "pat" file               # case-insensitive
grep -v "pat" file               # invert
grep -n "pat" file               # line numbers
grep -c "pat" file               # count matches
grep -w "word" file              # whole word
grep -E "ab+c" file              # extended regex
grep -P "\d{3}" file             # Perl regex
grep -F "literal.txt" file       # fixed string
grep -rni "TODO" .               # recursive
grep -rn --include="*.py" "x" .  # only .py
grep -A 3 -B 1 "ERROR" log       # context: 3 after, 1 before
grep -C 3 "ERROR" log            # 3 lines each side
grep -l "x" *.txt                # filenames only
grep -q "x" file                 # quiet (for scripts)
```

## sed

```bash
sed 's/old/new/'        first occurrence per line
sed 's/old/new/g'       all per line
sed -i 's/old/new/g' f  # edit in place (Linux)
sed -i '' 's/...' f     # edit in place (macOS)
sed '/pat/d' file       # delete matching lines
sed '5d' file           # delete line 5
sed '2,5d' file         # delete lines 2-5
sed -n '5,10p' file     # print only lines 5-10
sed '/start/,/end/p'    # print between markers (with -n)
```

## awk

```bash
awk '{print $1}' file               # first field (whitespace sep)
awk -F: '{print $1}' /etc/passwd    # : delim
awk '$3 > 100' file                  # rows where col 3 > 100
awk 'NR==5' file                     # 5th line
awk '/error/' log                    # like grep
awk '{sum+=$3} END {print sum}'      # sum column 3
awk 'BEGIN {print "start"} {print} END {print NR" lines"}'
```

## Here documents / strings

```bash
cat <<EOF > file
Hello, $USER
Date: $(date)
EOF

cat <<'EOF'        # no variable expansion
$USER literal
EOF

wc -w <<< "one two three"  # here-string
```

## Command substitution

```bash
NOW=$(date +%F)
FILES=$(ls)
echo "Today: $(date +%A)"
```
