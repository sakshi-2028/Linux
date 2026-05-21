# Cheatsheet — Basics

## "Where am I?" orientation

```bash
whoami                 # current user
id                     # uid/gid/groups
hostname               # this host
hostname -I            # IP(s)
pwd                    # current dir
uname -a               # kernel + arch
cat /etc/os-release    # distro version
uptime                 # load + how long up
date                   # current date/time
echo $SHELL            # current shell
which bash             # path of bash
```

## Help / docs

```bash
man <cmd>          # full manual
<cmd> --help       # quick help
help <builtin>     # bash builtins (cd, pwd, ...)
tldr <cmd>         # community quick reference (install: apt install tldr)
type <cmd>         # alias / builtin / external?
```

## Bash keyboard shortcuts

| Combo | Action |
|---|---|
| Tab | autocomplete |
| Tab Tab | list possible completions |
| Ctrl+C | cancel command |
| Ctrl+D | EOF / exit shell if empty |
| Ctrl+L | clear screen |
| Ctrl+A / E | cursor start / end |
| Ctrl+U / K | delete to start / end of line |
| Ctrl+W | delete word back |
| Ctrl+R | reverse search history |
| Ctrl+Z | suspend foreground process |
| ↑ ↓ | history |

## History

```bash
history            # recent commands
!!                 # repeat last
!$                 # last argument of previous command
!ls                # last command starting with "ls"
sudo !!            # repeat with sudo
Ctrl+R             # interactive search
```

## Environment

```bash
env                # all env vars
echo $HOME $USER $PATH
export VAR=value   # set + export
unset VAR
```
