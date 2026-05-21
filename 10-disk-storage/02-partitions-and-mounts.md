# Partitions & Mounts

## The chain: disk → partition → filesystem → mount point

```
[ Physical disk /dev/sda ]
        ↓ partitioning (fdisk/parted)
[ Partition /dev/sda1 ]
        ↓ mkfs creates a filesystem (ext4/xfs/...)
[ Filesystem on /dev/sda1 ]
        ↓ mount
[ Mounted at /mnt/data ]
        ↓
You read/write files at /mnt/data/...
```

## `lsblk` — list block devices

```bash
$ lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    0   500G  0 disk
├─sda1        8:1    0   512M  0 part /boot/efi
├─sda2        8:2    0     1G  0 part /boot
└─sda3        8:3    0 498.5G  0 part /
nvme0n1     259:0    0     2T  0 disk
└─nvme0n1p1 259:1    0     2T  0 part /data

$ lsblk -f                       # show filesystem type, UUID, LABEL
$ lsblk -p                       # full /dev paths
$ lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS,FSTYPE,UUID
```

A great first command on a new server.

## Partition tools — `fdisk` and `parted`

### Modern partition table = GPT (replaces MBR)

| Type | Max disk size | Max partitions |
|---|---|---|
| MBR | 2 TB | 4 primary (3 + extended) |
| GPT | 9.7 ZB | 128 |

Use GPT for any modern setup.

### `fdisk` — interactive

```bash
$ sudo fdisk -l                       # list partitions on all disks
$ sudo fdisk /dev/sdb                 # interactive on /dev/sdb
```

Keys inside `fdisk`:

- `g` — create new GPT table
- `n` — new partition
- `d` — delete
- `p` — print
- `t` — type
- `w` — **write changes** (until you press `w`, nothing is saved)
- `q` — quit without saving

### `parted` — non-interactive friendly

```bash
$ sudo parted /dev/sdb
(parted) mklabel gpt
(parted) mkpart primary ext4 0% 100%
(parted) print
(parted) quit
```

Or all in one:

```bash
$ sudo parted -s /dev/sdb mklabel gpt mkpart primary ext4 0% 100%
```

### Inform kernel of partition changes

```bash
$ sudo partprobe /dev/sdb
$ sudo udevadm settle
```

Or simply reboot if you have any doubt.

## Filesystems — making one with `mkfs`

| Filesystem | When to pick |
|---|---|
| **ext4** | Safe default. Mature, fast, ubiquitous. |
| **xfs** | RHEL default. Great for big files, can grow online. |
| **btrfs** | Snapshots, subvolumes, compression. More complex. Suse default. |
| **zfs** | Best-in-class enterprise FS (out-of-tree on Linux). |
| **vfat / exFAT** | Cross-platform USB sticks. |
| **ntfs** | Read/write Windows partitions. |
| **tmpfs** | RAM-backed (`/run`, `/tmp` on some distros). |

```bash
$ sudo mkfs.ext4 /dev/sdb1              # ext4
$ sudo mkfs.xfs  /dev/sdb1              # xfs
$ sudo mkfs.vfat /dev/sdb1 -F32         # FAT32 (USB stick)
$ sudo mkfs.ext4 -L data /dev/sdb1      # with a label
```

> **mkfs WIPES the partition.** Make sure you have the right device. `lsblk` first.

## Mounting

```bash
$ sudo mkdir -p /mnt/data
$ sudo mount /dev/sdb1 /mnt/data
$ mount | grep sdb1                       # confirm
$ df -h /mnt/data

$ sudo umount /mnt/data                   # unmount
```

If `umount` says "target is busy":

```bash
$ sudo lsof +D /mnt/data        # who's using it?
$ sudo fuser -m /mnt/data       # what processes have it open?
```

### Mount options

```bash
$ sudo mount -o ro /dev/sdb1 /mnt/data        # read-only
$ sudo mount -o noatime /dev/sdb1 /mnt/data   # don't update access times (perf)
$ sudo mount -o remount,rw /                  # remount root rw (useful in rescue)
$ sudo mount -o nosuid,nodev,noexec /dev/sdb1 /mnt/data   # security hardening
```

### Mount by UUID or LABEL (recommended)

Disk device names (`/dev/sdb1`) can change between reboots, especially with USBs. UUIDs and labels are stable.

```bash
$ sudo blkid                              # show UUID and LABEL of each device
/dev/sdb1: LABEL="data" UUID="abc-123-..." TYPE="ext4"

$ sudo mount UUID="abc-123-..." /mnt/data
$ sudo mount LABEL="data" /mnt/data
```

## `/etc/fstab` — automatic mounts at boot

Each line:

```
<device>   <mount-point>   <fstype>   <options>          <dump>  <pass>
UUID=abc.. /data           ext4       defaults,noatime   0       2
LABEL=data /backup         ext4       defaults           0       2
tmpfs      /tmp            tmpfs      defaults,size=1G   0       0
```

- `dump` — 0 (don't back up via the obscure `dump` tool — almost always 0)
- `pass` — `fsck` order at boot: 1 = root, 2 = others, 0 = skip

After editing fstab, **test before rebooting**:

```bash
$ sudo mount -a               # mount everything in fstab; should succeed silently
```

If `mount -a` fails, fix it BEFORE rebooting — a bad fstab can prevent the system from booting.

## Resize a filesystem (online when possible)

### ext4

```bash
$ sudo umount /dev/sdb1       # may not be needed if online
$ sudo e2fsck -f /dev/sdb1
$ sudo resize2fs /dev/sdb1    # grow to fill the partition
$ sudo resize2fs /dev/sdb1 50G   # specific size
```

### xfs (grow only, online)

```bash
$ sudo xfs_growfs /mount/point
```

XFS can grow but cannot shrink — keep that in mind.

## Swap

A **swap** area lets the kernel page out unused memory to disk when RAM is low.

```bash
$ swapon --show
$ free -h                                       # check Swap line

# Create a swap file (alternative to a swap partition)
$ sudo fallocate -l 2G /swapfile
$ sudo chmod 600 /swapfile
$ sudo mkswap /swapfile
$ sudo swapon /swapfile

# Persist in fstab:
/swapfile  none  swap  sw  0  0
```

To tune behaviour: `sysctl vm.swappiness=10` (default 60 — lower means use swap less aggressively).

## Mounting an ISO or remote share

```bash
$ sudo mount -o loop /path/file.iso /mnt/iso
$ sudo mount -t nfs server:/export /mnt/nfs
$ sudo mount -t cifs //server/share /mnt/win -o username=USER
```

## TL;DR

- `lsblk -f` to see disks, partitions, filesystems.
- `fdisk` or `parted` to partition. Use GPT. Confirm with `partprobe`.
- `mkfs.ext4 /dev/sdX1` to format. Use ext4 unless you have reasons.
- Mount manually with `mount`, persist via `/etc/fstab` using UUIDs/labels.
- After editing fstab: `sudo mount -a` to test BEFORE reboot.

---

## Practice tasks (use a test VM or USB stick — these are destructive!)

1. List all block devices and their filesystems with `lsblk -f`.
2. On a USB stick, partition it (GPT), create ext4, mount at `/mnt/usb`.
3. Find the UUID of any partition and use it to mount.
4. Add an entry to `/etc/fstab` to auto-mount the USB. Test with `mount -a`.
5. Create a 1 GB swap file and enable it. Verify with `swapon --show`.
6. Why are UUID/LABEL preferred over `/dev/sdX` in fstab?

➡️ Next: [LVM Basics](03-lvm.md)
