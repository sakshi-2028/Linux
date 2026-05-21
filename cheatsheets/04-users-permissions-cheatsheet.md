# Cheatsheet — Users & Permissions

## Who am I

```bash
whoami; id; groups; getent passwd $USER
```

## Users

```bash
sudo useradd -m -s /bin/bash raj           # create with home + bash
sudo passwd raj                             # set password
sudo usermod -aG sudo raj                   # ADD to sudo group (ALWAYS use -aG!)
sudo usermod -l newname oldname              # rename
sudo usermod -s /bin/zsh raj                 # change shell
sudo userdel -r raj                          # delete + home

sudo passwd -l raj    # lock
sudo passwd -u raj    # unlock
sudo passwd -e raj    # expire (force change at next login)

chage -l raj          # password aging info
```

## Groups

```bash
sudo groupadd devs
sudo usermod -aG devs raj             # add raj to devs (don't forget -a!)
sudo gpasswd -d raj devs              # remove from group
```

## Permissions — octal table

```
r=4  w=2  x=1   — — — = 0
rwx = 7   rw- = 6   r-x = 5   r-- = 4

644 = rw-r--r--   regular file
755 = rwxr-xr-x   exec / dir
600 = rw-------   private (SSH keys)
700 = rwx------   private dir (~/.ssh)
2775 = rwxrwsr-x  setgid dir (shared team folder)
1777 = rwxrwxrwt  sticky bit (/tmp)
```

## chmod / chown

```bash
chmod 644 file
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod -R 755 dir/
chmod u+x script.sh                  # add x for user
chmod go-w file                       # remove w for group + others
chmod a+r file                        # add r for all

sudo chown user:group file
sudo chown -R www-data:www-data /var/www
chgrp devs file
```

## Default permissions

```bash
umask                                  # current
umask 022                              # default-ish: new files 644, dirs 755
umask 077                              # private: new files 600, dirs 700
```

## Special bits

```bash
chmod u+s file       # setuid     (run as owner)
chmod g+s dir        # setgid     (files inherit dir group)
chmod +t dir         # sticky     (only owner can delete in shared dir)

# Find them:
find / -perm -4000 -type f 2>/dev/null    # setuid binaries
find / -perm -2000 -type f 2>/dev/null    # setgid
find / -perm /o=w -type f 2>/dev/null     # world-writable
```

## sudo

```bash
sudo -l                          # what can I sudo?
sudo -u www-data ls /var/www     # as another user
sudo -i                          # root shell
sudo !!                          # repeat last with sudo

sudo visudo                       # edit /etc/sudoers safely
sudo visudo -f /etc/sudoers.d/devs  # drop-in
```

## Gotchas

```bash
# > runs in your shell, NOT under sudo:
sudo echo "x" > /etc/foo         # FAILS
echo "x" | sudo tee /etc/foo     # WORKS
```
