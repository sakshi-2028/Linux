# Cheatsheet — Disk & Storage

## Space usage

```bash
df -h                       # filesystems
df -hT                      # + filesystem type
df -i                       # INODE usage
df -h /var                  # just the FS containing /var

du -sh dir/                 # size of one dir
du -sh /var/*               # one per top-level
du -h --max-depth=2 /var

sudo ncdu /var              # interactive (best)

# Top 10 biggest files on /
sudo find / -xdev -type f -printf "%s\t%p\n" 2>/dev/null \
  | sort -rn | head
```

## Block devices

```bash
lsblk                       # tree
lsblk -f                    # + filesystem type, UUID
lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS,FSTYPE,UUID

sudo blkid                  # UUIDs and labels
sudo fdisk -l               # partition tables
```

## Partition / format / mount

```bash
sudo parted /dev/sdb mklabel gpt
sudo parted -s /dev/sdb mkpart primary ext4 0% 100%
sudo partprobe /dev/sdb

sudo mkfs.ext4 /dev/sdb1
sudo mkfs.xfs  /dev/sdb1
sudo mkfs.ext4 -L data /dev/sdb1     # with label

sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
sudo umount /mnt/data

# Find who's holding a mount busy:
sudo lsof +D /mnt/data
sudo fuser -m /mnt/data
```

## /etc/fstab (persistent mounts)

```
UUID=abc..   /data   ext4   defaults,noatime   0 2
LABEL=swap   none    swap   sw                 0 0
tmpfs        /tmp    tmpfs  defaults,size=1G   0 0
```

```bash
sudo mount -a               # test fstab WITHOUT rebooting!
```

## Resize

```bash
# ext4 (online OK most cases)
sudo resize2fs /dev/sdX1
sudo resize2fs /dev/sdX1 50G

# xfs (grow only, online)
sudo xfs_growfs /mount/point
```

## Swap

```bash
swapon --show
free -h

sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
# persist in fstab:
/swapfile none swap sw 0 0

sysctl vm.swappiness=10
```

## LVM

```bash
# Layers: PV → VG → LV

sudo pvcreate /dev/sdb /dev/sdc
sudo vgcreate mydata /dev/sdb /dev/sdc
sudo lvcreate -L 50G -n data mydata
sudo lvcreate -l 100%FREE -n logs mydata

sudo pvs / sudo vgs / sudo lvs

# Grow online
sudo lvextend -L +10G -r /dev/mydata/data
# Add a disk and extend VG
sudo pvcreate /dev/sdd
sudo vgextend mydata /dev/sdd

# Shrink (ext4 only; xfs cannot shrink)
sudo umount /data
sudo e2fsck -f /dev/mydata/data
sudo resize2fs /dev/mydata/data 30G
sudo lvreduce -L 30G /dev/mydata/data
sudo mount /data

# Snapshot
sudo lvcreate -L 5G -s -n data_snap /dev/mydata/data
sudo lvremove /dev/mydata/data_snap
```

## Find what's eating space

```bash
sudo lsof | grep deleted           # deleted-but-open files (df vs du mismatch)
sudo journalctl --vacuum-size=500M  # journald hogging space
sudo apt clean                      # apt cache
sudo docker system prune -a         # docker overhead
```
