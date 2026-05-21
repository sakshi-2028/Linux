# Cheatsheet — Files & Filesystem

## Navigation

```bash
pwd                      # where am I
cd ~                     # home
cd -                     # previous dir
cd ..                    # up
ls -la                   # long + hidden
ls -lhS                  # by size desc
ls -ltr                  # by time, oldest first
tree -L 2                # depth 2
```

## Create / copy / move / delete

```bash
touch a.txt b.txt
mkdir -p path/to/dir
mkdir -p project/{src,tests,docs}

cp -r src/ dest/                 # recursive
cp -a src/ dest/                 # archive (preserve everything)
mv old.txt new.txt
mv *.log archive/

rm file.txt
rm -r dir/                       # recursive
rm -rf dir/                      # force recursive (DANGER)
rmdir empty/                     # only empty dirs
```

## Wildcards / brace expansion

```bash
ls *.txt
ls file?.txt
ls [Aa]*
echo {1..10}                     # 1 2 3 ... 10
echo file{1..3}.txt              # file1.txt file2.txt file3.txt
cp file.txt{,.bak}               # → cp file.txt file.txt.bak
```

## Finding files

```bash
find . -name "*.md"
find . -iname "*.md"             # case-insensitive
find . -type f -size +100M
find . -type f -mtime -1          # modified last 24h
find /var/log -name "*.log" -mtime +30 -delete
find . -name "*.tmp" -exec rm {} +

locate filename                   # indexed (fast)
which python3                     # path in PATH
whereis python3                   # binary + man + source
type ls                           # alias / builtin / external

grep -rni "TODO" .                # contents (recursive, line nums, case-i)
rg "TODO"                         # ripgrep (faster grep)
```

## File info

```bash
file image.jpg            # type
stat file.txt             # full metadata + inode
du -sh dir/               # size
df -h                     # filesystem space
df -i                     # inode usage
ls -i file.txt            # inode number
```

## Links

```bash
ln target link            # hard link
ln -s target symlink      # symbolic link
ln -sf newtarget link     # overwrite existing link
readlink -f link          # resolve symlink
```

## Filesystem hierarchy quick map

```
/etc/         configs
/home/        users
/var/log/     logs
/var/www/     web data
/usr/bin/     most binaries
/usr/local/   manually installed
/tmp/         temp (cleared on reboot)
/proc/        running processes
/sys/         hardware/kernel
/dev/         devices
/dev/null     the void
```
